---
title: Having entirely too much fun with the Objective-C runtime
description: I wanted to use Apple's Japanese braille translator without VoiceOver and ended up making fake Objective-C objects and executing machine code I wrote by hand.
published_date: 2026-12-28 04:31:09.875718 +0000
layout: post.liquid
is_draft: false
---
I've been poking around in `/System/Library/ScreenReader/BrailleTables` because I wanted to use the Japanese braille translator that ships with VoiceOver without actually running VoiceOver. It's a private bundle with no documentation, so I'd assumed Apple would make it difficult (if not impossible) to load from my own program.

I figured I'd try it with JavaScript for Automation first, since `osascript` has an Objective-C bridge and is already on everybody's Mac:

```js
ObjC.import('Foundation');
var path = '/System/Library/ScreenReader/BrailleTables/AppleBrailleTranslator.brailletable';
var bundle = $.NSBundle.bundleWithPath(path);
bundle.load;
var t = bundle.principalClass.alloc.init;
t.setActiveTable($('ja'));
ObjC.unwrap(t.textForPrintBrailleModeLocations($('⠶⠏⠪⠶'), 0, null));
```

```
（ねこ）
```

That's "neko" (cat) in parentheses. I then wrote essentially the same thing in Objective-C, compiled it, and ran it without explicitly signing it. That worked too.

And, because I'm me, that got me interested in what else I could do with the Objective-C runtime.

## Making a cat without allocating one

Ordinary Objective-C objects start with an `isa` field, which the runtime uses to determine their class. I wanted to see if I could put a class pointer at the beginning of a C struct and convince the runtime that it was an object:

```objc
@interface Cat : NSObject { @public int lives; }
- (void)speak;
@end
@implementation Cat
- (void)speak { printf("meow (%d lives, a %s)\n", lives, object_getClassName(self)); }
@end

int main() {
    struct { void *isa; int lives; } cat = { (__bridge void *)[Cat class], 9 };
    [(__bridge Cat *)&cat speak];
}
```

Instead of allocating a `Cat` with `[Cat new]`, I'm initializing a struct on the stack and casting its address to `Cat *`:

```
meow (9 lives, a Cat)
```

Both the method call and the access to the `lives` ivar worked. I wouldn't expect reference counting to work on this thing, though.

## What happens on arm64e?

Most third-party Apple Silicon binaries are built for `arm64`, whereas a lot of Apple's own code is built for `arm64e`. The latter uses pointer authentication, which stores an authentication code in otherwise unused pointer bits. I compiled the cat again, this time for `arm64e`:

```
clang -arch arm64e cat.m -o cat
```

Running the resulting binary gave me this:

```
EXC_BAD_ACCESS (SIGBUS)
EXC_ARM_PAC_FAIL
```

The crash was in `objc_msgSend`. On `arm64e`, the runtime expects the `isa` to be authenticated, and the pointer I'd stuffed into the struct didn't have the appropriate signature. My original `arm64` binary still worked just fine, since the runtime wasn't expecting an authenticated class pointer in the first place.

## 2 + 2 = 5

Since Objective-C lets you replace method implementations at runtime, I thought it'd be fun to replace `intValue` on the concrete class Foundation uses for `@4`:

```objc
Class cls = object_getClass(@4);
Method m = class_getInstanceMethod(cls, @selector(intValue));
int (*real)(id, SEL) = (void *)method_getImplementation(m);
method_setImplementation(m, imp_implementationWithBlock(^int(id n) {
    int v = real(n, @selector(intValue));
    return v == 4 ? 5 : v;
}));
printf("2 + 2 = %d\n", [@(2 + 2) intValue]);
```

```
2 + 2 = 5
```

I haven't actually broken arithmetic, unfortunately. I've just broken `intValue` on a particular class of `NSNumber` for which it would normally return 4. I'm sure this would be great fun to debug if somebody did it in a sufficiently large application.

## Where is my cat?

Foundation does something rather weird with short strings. Consider the following:

```objc
NSMutableString *name = [@"ca" mutableCopy];
[name appendString:@"t"];
NSString *cat = [name copy];
printf("it is a %s\n", object_getClassName(cat));
printf("and it lives at %p\n", (__bridge void *)cat);
```

```
it is a NSTaggedPointerString
and it lives at 0xb61e997b650b062c
```

There's no string allocation for that pointer to point to. The string is encoded in the pointer itself. Tagged pointers are also obfuscated using a per-process random value, so running the same executable twice more gave me these:

```
0x937db9768c3d0b83
0xaa334899c59fa74b
```

All three are the string "cat".

## NSExpression

I'd used `NSPredicate` before, but somehow I'd never really played with `NSExpression`. Turns out you can call Objective-C methods from a string. So I made myself a little command-line expression evaluator:

```objc
NSExpression *e = [NSExpression expressionWithFormat:argv[1]];
id r = [e expressionValueWithObject:nil context:nil];
```

For example, this gets the operating system version:

```
FUNCTION(FUNCTION(CAST('NSProcessInfo', 'Class'), 'processInfo'), 'operatingSystemVersionString')
```
```
Version 27.2.1 (Build 26B131)
```

Then I tried calling `length` on a string:

```
FUNCTION('meow', 'length')
```
```
Killed: 9
```

The crash report showed a `SIGKILL` originating in a function called `_predicateSecurityAction`.

I tried a bunch of other selectors. `uppercaseString`, `lowercaseString`, `stringByAppendingString:`, `count`, `copy`, `description`, and `valueForKey:` all worked. `length`, `intValue`, `hash`, `superclass`, `init`, `new`, `alloc`, `release`, and `performSelector:` all got the process killed. There appears to be an allowlist, although I haven't gone through it exhaustively.

I was particularly interested in `valueForKey:`, since key-value coding can access instance variables directly. I made a class with a private ivar and no getter and tried evaluating a predicate against it:

```objc
@interface Vault : NSObject { @private NSString *_secret; }
@end
// ... _secret is set to @"tuna" in init ...

NSPredicate *p = [NSPredicate predicateWithFormat:@"secret == 'tuna'"];
printf("the predicate read the private ivar: %d\n", [p evaluateWithObject:v]);
```

```
the predicate read the private ivar: 1
```

This is normal KVC behavior, and `@private` isn't a security boundary. Still, I find it amusing that I can read that ivar from a predicate but can't call `length` on a string using `FUNCTION`.

## Executing some ARM64 instructions

At some point I decided to see if I could execute some machine code I'd written by hand. Here's a function that returns 42:

```c
unsigned int program[] = { 0x52800540, 0xd65f03c0 };   // mov w0, #42 ; ret
void *page = mmap(0, 16384, PROT_READ | PROT_WRITE, MAP_ANON | MAP_PRIVATE, -1, 0);
memcpy(page, program, sizeof program);
mprotect(page, 16384, PROT_READ | PROT_EXEC);
sys_icache_invalidate(page, sizeof program);
printf("my hand-written function returned %d\n", ((int (*)(void))page)());
```

The output was:

```
my hand-written function returned 42
```

I couldn't get `mmap` to give me a page that was both writable and executable, but allocating a writable page and then making it executable with `mprotect` worked. W^X, apparently, doesn't stop me from doing that.

I signed the executable with the hardened runtime enabled and tried it again:

```
SIGKILL (Code Signature Invalid)
CODESIGNING, Invalid Page
```

The process was killed as soon as it tried to execute my function. With the hardened runtime enabled and no relevant entitlement, I can't just write some instructions into an anonymous page and execute them like I did above. My original executable was fine.

Anyway, I did get the Japanese braille translator working. That was what I was supposed to be doing in the first place.
