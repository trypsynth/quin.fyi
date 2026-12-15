---
title: Rewriting Paperback in Rust, mostly by hand
description: Paperback started as a C++ app. After six months of memory bugs and vcpkg ports, I rewrote its core in Rust, mostly by hand, and eleven weeks later the last of the C++ was gone.
published_date: 2026-12-15 16:51:24 -0700
layout: post.liquid
---
[Paperback](https://paperback.dev) is my ebook and document reader. It started on May 19, 2025, as a C++ app, with wxWidgets for the interface and vcpkg for its dependencies. Six months later, I rewrote its core in Rust, and eleven weeks after that, there was no C++ left in it at all.

I rewrote it because I kept shipping memory bugs, and because I like Rust and its tooling a lot more than what C++ has to offer.

## The use-after-free

Here's `main_window::open_document`, from early June 2025:

```cpp
std::unique_ptr<document> doc = par->load(path);
// ...
auto* data = new user_data;
data->textbox = content;
data->par = par;
data->doc = doc.get();
page->SetClientObject(data);
// ...
content->SetValue(doc->text_content);
```

That's three kinds of ownership in ten lines. `doc` is a `unique_ptr`. `data` is a raw `new` that `SetClientObject` hands to wxWidgets, which deletes it when the tab's panel dies. And `data->doc` is a raw pointer borrowed from `doc`, valid only for as long as `doc` is.

`doc` is a local, so the document is freed the moment `open_document` returns, and the tab is left pointing at whatever the allocator puts there next.

The fix was to make the tab own the document, with a `std::unique_ptr<document>` in `user_data` and `data->doc = std::move(doc)`. But a moved-from `unique_ptr` is null, so the `doc->text_content` at the bottom went from a use-after-free to a null dereference, and had to read through `active_document()` instead. All of it compiled fine.

Here's the same mistake in Rust:

```rust
let doc = parser.load(path)?;
page.set_data(TabData { doc: &doc });
// error[E0597]: `doc` does not live long enough

let doc = parser.load(path)?;
page.set_data(TabData { doc });
content.set_value(&doc.text_content);
// error[E0382]: borrow of moved value: `doc`
```

## And the rest

That September, I fixed three more crashes in two days:

- A double free, from the main window's close handler deleting the position save timer by hand.
- A crash on exit, from flushing the config through a null pointer.
- Another crash on exit, this one COM-related.

Then, in October, I fixed a dangling pointer in `convert_to_utf8`. Here it is, before and after:

```cpp
return content.ToUTF8().data();          // before
return std::string(content.ToUTF8());    // after
```

`ToUTF8()` returns a temporary buffer, and `.data()` points into it, so it looks like it dangles, but it doesn't. A temporary lives until the end of the full expression, and the returned `std::string` copies the bytes out before then. The "fix" goes through the buffer's implicit `const char*` conversion and builds the same `std::string` from the same pointer. I fixed a dangling pointer that wasn't dangling by typing it differently. Welcome to C++, where you can't tell whether or not a line is a bug by reading it.

## The tooling

Paperback's C++ dependencies came from vcpkg: chmlib, lexbor, maddy, Mbed TLS, nlohmann-json, PDFium, pugixml, and wxWidgets. That meant a `vcpkg.json` with a pinned baseline. One of my first commits, about two weeks in, is "Hardcode a builtin-baseline in vcpkg.json, because apparently we have to do that now." vcpkg itself was a git submodule, which I moved twice in its first two months, from `external/vcpkg` to `vcpkg` to `vcpkg/bin`.

Three of the dependencies didn't have usable ports, so I maintained my own: chmlib needed two patches, and lexbor and PDFium each needed a hand-written `-config.cmake.in` before `find_package` could find them. On Windows, everything was built with the `x64-windows-static` triplet. That means the static CRT, so every target had to agree on the runtime library, which meant this:

```cmake
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
```

On top of that, clang-tidy ran on every compile if you had it installed, and until October 2025, so did building the release zip and the installer. 59 of my 608 C++-era commits mention CMake, vcpkg, clang, or the compiler. That's about one in ten.

Then there was Poco. EPUBs are zip files, and Paperback read them with Poco's zip library, on top of a `std::ifstream`. Bookshare's EPUBs wouldn't open at all, because somewhere in opening the archive, Poco left the file stream's error bit set, and reading `container.xml` failed. The fix was one line, `fp.clear()`, in a commit titled "Fix reading bookshare epubs by calling fp.clear() (why does this work exactly?)", under a comment that ends:

> This seems like a bug in Poco to me, but I just work here.

The book that finally did it opened fine in 7-Zip and failed in Paperback with "Failed to seek on input stream". I didn't go looking for another magic line. I replaced Poco's zip support with the one built into wxWidgets the next day, in a commit that calls it crappy, and a month later, Poco was gone completely.

In Rust, all of that is Cargo. Dependencies are a line in `Cargo.toml`, and formatting, linting, and tests are `cargo fmt`, `cargo clippy`, and `cargo test`. On the day of the rewrite, I made the binary about 400 KB smaller by turning off features I didn't need and swapping `reqwest` for `ureq`.

My CI ran Clippy for months, printed around 800 warnings every single time, and passed anyway, because I'd never told it to fail. I finally made it fail in August 2026, which meant first fixing the 108 warnings it would now refuse to let through.

## The rewrite

Most of this was done by hand. I didn't have Claude Code yet when I started: my first commit with Claude as a co-author is from December 30, 2025, five weeks after the rewrite began, and even after that, it shows up on a handful of commits. There was still some AI in it. I talked things through with ChatGPT, and that's how I found out about [cxx](https://cxx.rs), the crate that let the C++ half and the Rust half of Paperback call each other while both of them existed.

Before the rewrite, Paperback was about 11,500 lines of C++, in 56 files. The first step was the commit "Rewrote the core of Paperback in Rust as a static library!", on November 23, 2025. It changed 108 files, adding 10,198 lines and removing 6,774. Every parser moved to Rust in that one commit: EPUB, PDF, CHM, DOCX, PPTX, ODT, ODP, FB2, HTML, Markdown, and plain text, along with the update checker and part of the config handling.

The C++ side called into all of it through an 835-line `cxx` bridge, which mostly looks like this:

```rust
#[cxx::bridge]
pub mod ffi {
	extern "Rust" {
		type ConfigManager;
		fn config_manager_new() -> Box<ConfigManager>;
		fn config_manager_get_string(manager: &ConfigManager, key: &str, default_value: &str) -> String;
		fn config_manager_set_string(manager: &mut ConfigManager, key: &str, value: &str);
		// ...
	}
}
```

`cxx` generates the C++ header from that, so a Rust `&str` shows up in C++ as `rust::Str`, `String` as `rust::String`, and `Box<ConfigManager>` as `rust::Box<ConfigManager>`, which C++ can hold onto but can't look inside. None of them are `wxString`, so the C++ side grew helpers like `to_wx_string(const rust::String&)` and `to_wx_array(const rust::Vec<rust::String>&)`, and a lot of `wxString::FromUTF8(...c_str())`.

The parsers were the easy part. A parser takes a file and gives back text, headings, and links, and it doesn't care what's drawing them, so each one could be ported and checked on its own. Rust also has a `zip` crate, which has never once needed me to clear its stream by hand.

The logic in between took about two months, one piece at a time, and the commit log from then is mostly lines like "Move bookmark and link navigation into Rust", "Move note navigation logic into rust", and "Moved search logic for the find dialog into Rust".

## The interface

The part I dreaded was the interface, because there was no clever way to do it. By January 16, 2026, everything left in C++ was interface: 5,231 lines in 25 files. The main window was 1,111 lines, and the dialogs were 1,170 more. Every window, menu, dialog, and keyboard shortcut had to be rebuilt by hand, and every one of them had to work with screen readers exactly the way it did before.

That day's commit is "Got rid of bridge, make tiny wxDragon app". [wxDragon](https://github.com/AllenDang/wxDragon) is Rust bindings for wxWidgets, so Paperback still uses the same native controls as before. Instead of slowly converting the C++ interface, I deleted the bridge and started a new interface from almost nothing, then rebuilt it until it matched the old one.

That took three weeks and 169 commits, and seven of them credit Claude. The last of the C++ went on February 5, 2026:

> Port IPC to Rust, delete the app folder finally! There's still one weird quirk with the window restoration behavior.

That left 44 Rust files and no C++.

## Everywhere else

Once all of Paperback's logic lived in a Rust library, the interface was the only part that cared which platform it was on. Linux came first, in April 2026. Android followed in May, with an app written in Jetpack Compose that calls into the same Rust core through UniFFI, and iOS came twelve days after that, in SwiftUI. Its first commit is titled "Boostrap iOS". macOS builds showed up in June.

## Rust didn't fix everything

The first iOS builds crashed every time you opened a file. Paperback's config manager keeps its data in a `RefCell`, which checks borrows at run time instead of compile time, and four of its methods did roughly this:

```rust
let data = self.data.borrow();
let key = self.get_doc_key(path); // borrow_mut() inside, for paths it hasn't cached yet
```

`get_doc_key` needs a mutable borrow while `data` is still holding a shared one, so `RefCell` panics with `already borrowed: BorrowMutError`.

At least it panicked in the same place every time.

## The C++ is still in there

Paperback has no C++ left, but wxDragon does. It's three layers: the Rust API, a C shim of about 2,180 hand-written C++ functions in `wxdragon-sys`, and wxWidgets itself. Paperback's interface goes through all three, so a bug in that shim is a bug in Paperback, and I spent a good chunk of this year in there. I've sent 77 pull requests to wxDragon so far, adding 10,721 lines and removing 4,037.

The first one went up on February 5, 2026, the same day the last C++ left Paperback. `get_value` and its friends were handing me strings with null bytes in the middle of them. The shim had a hardcoded 1,024-byte buffer for the result and never grew it. A week later, I fixed the rest of the string getters that had the same problem.

Some of them were features Paperback needed. `Sound::from_data` plays a WAV that's already in memory, so Paperback can `include_bytes!` its sounds instead of writing them to a temp folder and loading them from there, which is what it did before. `on_char_hook` gets you keys a focused control would otherwise swallow. Sliders now take Up and Page Up to mean "more" on Windows too. Dialogs too big for the screen scroll now. Windows that draw themselves can describe themselves to screen readers on macOS and GTK. And seven new Cargo features turn off parts of wxWidgets you don't use, like printing, TIFF, JPEG, regex, and asserts, which took the `simple` example from 7.20 MB to 4.51 MB on macOS, or 3.81 MB with another PR on top.

Once I started reading the shim properly, I kind of lost it. I opened 28 pull requests in August, ten of them on August 18 alone, and most of those ten have titles that start with "Fix UB:".

- `Font::get_weight` took the `i32` wxWidgets gave it and `mem::transmute`d it straight into a Rust enum with nine variants. wxWidgets supports any weight from 1 to 1,000. An enum with a discriminant that isn't one of its variants is undefined behavior the moment anything looks at it.
- Five getters got a `strdup`'d string from C++ and freed it with `CString::from_raw`, which frees with Rust's allocator, not the C runtime's. One of those call sites had a comment right above it saying "the C side hands us a strdup'd string".
- Some types had an `unsafe impl Send` and `Sync` that nothing justified. Removing those was a breaking change.

The worst was the event dispatcher. It iterated over a `std::vector` of closures with a range-based `for`, calling into Rust for each one. Rust handlers are allowed to call `unbind()` on the widget that's dispatching them, which `erase`s from that same vector, or `bind()`, which can `push_back` and reallocate it. Unbinding also dropped the `Box` holding the closure right away, while that closure was still running. And all of that is reachable from safe Rust, with the usual way to make a handler that only runs once:

```rust
let cell = Rc::new(Cell::new(EventToken::INVALID_TOKEN));
let (b, c) = (button, cell.clone());
cell.set(button.on_click(move |_| { b.unbind(c.get()); }));
```

The fix dispatches from a copy of the list, skips handlers that got unbound partway through, and holds off on dropping closures until the outermost dispatch has unwound.

This one is from `DataViewListCtrl`:

```cpp
static thread_local wxString g_text_value_buffer;
// ...
g_text_value_buffer = ctrl->GetTextValue(row, col);
return g_text_value_buffer.utf8_str().data();
```

Remember my `convert_to_utf8` that turned out to be fine? This is the same line, and this one isn't fine. On Windows and macOS, `wxString` is wide, so `utf8_str()` converts into a new buffer that it owns. The `thread_local` keeps the UTF-16 string alive, but not the UTF-8 copy, and this time the pointer is the return value, so the buffer is freed at the end of the `return` statement, before the caller ever sees it.

A Rust panic also can't unwind through wxWidgets' C++ frames, so any panic in a callback used to abort the whole app, unsaved work and all. 83 `extern "C"` functions now run their callbacks inside `catch_unwind`, and return a harmless default instead.

And `Window` could do what my old tabs did. One you got from a safe API like `notebook.get_page(0)` could outlive the window it pointed to. Remove the page, destroy it, call `set_label` on your old `Window` after the next idle, and wxWidgets calls `SetLabel` on a deleted object. Now `Window` goes through the same handle registry as the concrete widget types, which gets invalidated on `wxEVT_DESTROY`.

All together, that's 14 pull requests fixing undefined behavior or use of freed memory, and 6 fixing leaks. From November on, I did them with Claude Code, and those PRs say so.

The longer-term fix is to stop writing the shim by hand. I counted the shim's function bodies: 72% of them are the same few lines, cast the handle, check for null, convert the arguments, call one method, convert the result. Those had drifted, too. The first eight files I looked at had three different ideas of what a null parent means, and two of what a null string means. So the mechanical ones now get generated at build time from short spec files, with `winnow` parsing the specs and `minijinja` writing the C++. Eight widgets have been converted so far, and nine more are in review.

## Today

Paperback is 503 Rust files now. The only header in the whole repo is `PaperbackBridgingHeader.h`, and that's for Swift.

I rewrote Paperback in Rust to get away from C++ memory bugs, and it worked: I haven't written a use-after-free in it since. I just spent the rest of the year fixing them in the C++ underneath it instead.
