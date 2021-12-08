I've been dabbling in rust, especially for embedded stuff, so I thought I'd start a page to keep track of useful Rust resources.

* [Embedded Rust Blog](https://rust-embedded.github.io/blog/)

* [rust error handling](http://blog.burntsushi.net/rust-error-handling/) - a good article on dealing with errors in rust (aka how to use Result).
* [Rust FFI Guide](https://michael-f-bryan.github.io/rust-ffi-guide/) - The Rust FFI Guide - using unsafe for fun and profit
* [STM32F3 Tutorial](https://japaric.github.io/discovery/) - A good tutorial on getting started with Rust using the STM32F3 Discovery board.
* [bobbin-sdk](https://github.com/bobbin-rs/bobbin-sdk) - An interesting collection of repositories for supporting a variety of board types using rust.
* [bobbin](http://www.bobbin.io/) - Pragmatic Embedded Rust
* [Using DMA to transfer data with Embedded Rust](https://flowdsp.io/blog/stm32f3-02-dac-dma/)

A bunch of the following was copy/pasted from [this post](https://users.rust-lang.org/t/rust-for-embedded-development-where-we-are-and-whats-missing/10861)

[TockOS](https://www.tockos.org/) - MIT
* An embedded operating system with a focus on security
* Status: You'll soon be able to write [userland applications](https://github.com/helena-project/libtock-rs) in Rust
* Application space: IoT
* Supported hardware: mainly SAM4L microcontrollers; check their [hardware](https://www.tockos.org/hardware/) page.

[Real Time for the Masses](https://docs.rs/cortex-m-rtfm/0.1.0/cortex_m_rtfm/) - MIT
* Framework for building concurrent applications
* Status: You can build [robots](https://twitter.com/japaricious/status/845697935572656128) with it
* Application space: real time systems, control systems, robotics
* Supported hardware:
  * Any Cortex M3, M4 or M7 microcontroller at a register level; you'll have to do extra work to build higher level abstractions, unless someone else already did the job.
  * Boards with higher level support: [STM32F3DISCOVERY](https://github.com/japaric/f3), [STM32VLDISCOVERY](https://github.com/japaric/vl), [Blue Pill](https://github.com/japaric/blue-pill)

[Photon](https://github.com/japaric/photon-quickstart#photon-quickstart)
* A development board with WiFi functionality
* Status: You can [control an LED over the internet](https://github.com/japaric/photon-quickstart/blob/master/examples/function.rs)
* Application space: IoT
* Supported hardware: [Particle Photon](https://www.particle.io/products/hardware/photon-wifi-dev-kit)

[Teensy](https://github.com/jamesmunns/teensy3-rs)
* Rust API on top of the Teensyduino library
* Status: A [clock](https://github.com/SimonSapin/teensy-clock) has been put in production
* Application space: general purpose
* Supported hardware: [Teensy 3.2](https://www.pjrc.com/store/teensy32.html)

Misc
* [coretex-m-quickstart](http://blog.japaric.io/quickstart/) - Template for building bare metal applications; not tied to any framework. This replaces [Copper](https://japaric.github.io/copper/)
* [A Gentle Introduction to Rust](https://stevedonovan.github.io/rust-gentle-intro/readme.html) - recommended for people learning rust from a C/C++ background

Read: https://users.rust-lang.org/t/how-low-level-is-rust/18034/50 for some good intro material to rust.

* [Rust Entity Component System](https://slide-rs.github.io/specs/)
* [Why Linux users should try Rust](https://www.networkworld.com/article/3308162/linux/why-you-should-try-rust.html)
* [Hegemon - A Modular System Monitor Application Written In Rust](https://www.ostechnix.com/hegemon-a-modular-system-monitor-application-written-in-rust/)
* [Using Rust with Visual Studio Code](https://booyaa.wtf/2017/rust-vscode/index.html)
* [A subset of Python implemented in rust](https://github.com/joncatanio/cannoli)
* [How to Become a Rust Super-developer](https://hashnode.com/post/how-to-become-a-rust-super-developer-cjpv1ee7e000buhs2aqrdw2ym)
* [Interesting blog post on rust](https://dehora.net/journal/2018/12/23/on-rust)
* [Safe and Secure Drivers in High-Level Languages. How to write PCIe drivers in Rust, go, C#, Swift, Haskell, and OCaml](https://media.ccc.de/v/35c3-9670-safe_and_secure_drivers_in_high-level_languages) - [Link to rust repository](https://github.com/ixy-languages/ixy.rs) along with a link to an [example](https://github.com/Velfi/i-ching/tree/master/src/bin)
* [clap](https://github.com/clap-rs/clap) a command line argument parser for rust. See [this discourse thread](https://users.rust-lang.org/t/cli-how-to-return-clap-type-properly/23906) for some comments on using it, 
* [How to get HTTPS for Rust Web App](https://medium.com/@steadylearner/how-to-get-https-for-rust-web-app-9ea3e58a9a22)
* [Learning Rust via Advent of Code](https://www.forrestthewoods.com/blog/learning-rust-via-advent-of-code/)
* [Learn Rust With Entirely Too Many Linked Lists](http://rust-unofficial.github.io/too-many-lists/)
* [Explained: How does async work in Rust?](https://dev.to/gruberb/explained-how-does-async-work-in-rust-46f8)
* YouTube video [The What and How of Futures and async/await in Rust](https://www.youtube.com/watch?v=9_3krAQtD2k&feature=youtu.be) (4 hours, 10 minutes)
* [10 Key Learnings in Rust after 30,000 Lines of Code](https://medium.com/@jondot/my-key-learnings-after-30-000-loc-in-rust-a553e6403c19)
* [6 useful Rust macros that you might not have seen before](https://blog.usejournal.com/6-useful-rust-macros-that-you-might-not-have-seen-before-59d1386f7bc5)
* [A web application completely in Rust](https://medium.com/@saschagrunert/a-web-application-completely-in-rust-6f6bdb6c4471)
* [Lessons learned on writing web applications completely in Rust](https://medium.com/@saschagrunert/lessons-learned-on-writing-web-applications-completely-in-rust-2080d0990287)
* [Rust parallelism for non-C/C++ developers](https://medium.com/nearprotocol/rust-parallelism-for-non-c-c-developers-ec23f48b7e56)
* [Rust at speed — building a fast concurrent database](https://youtu.be/s19G6n0UjsM)
* [Rust: A Language for the Next 40 Years - Carol Nichols](https://youtu.be/A3AdN7U24iU)
* [blabaere/scaproust: Implementation of the nanomsg "Scalability Protocols" in rust.](https://github.com/blabaere/scaproust)
* [cargo eval - create rust scripts](https://github.com/reitermarkus/cargo-eval)
* [Serialport 1.0.0 - Cross-platform serial port library supporting enumeration - announcements](https://users.rust-lang.org/t/serialport-1-0-0-cross-platform-serial-port-library-supporting-enumeration/9452)
* [Discover the world of microcontrollers through Rust!](https://rust-embedded.github.io/discovery/)
* [Implementing a static stack usage analysis tool](https://blog.japaric.io/stack-analysis/) & [cargo-call-stack, part 2: getting call graph information from rustc](https://blog.japaric.io/stack-analysis-2/)
* [ufmt](https://crates.io/crates/ufmt)
* [Real Time For the Masses goes multi-core](https://blog.japaric.io/multicore-rtfm/)
* [Brave new I/O](https://blog.japaric.io/brave-new-io/)
* [A serial port implementation for tokio](https://github.com/berkowski/tokio-serial)
* [How to minimize Rust binary size](https://github.com/johnthagen/min-sized-rust)
* [ripgrep recursively searches directories for a regex pattern](https://github.com/BurntSushi/ripgrep)
* [Asynchronous Rust](https://rust-lang.github.io/async-book/)
* [async-std](https://book.async.rs/)
* [Graphical Debugging with Embedded Rust](https://ferrous-systems.com/blog/graphical-embedded-rust-debugging/)
* [Learn Rust With Entirely Too Many Linked Lists](https://cglab.ca/~abeinges/blah/too-many-lists/book/)
* [Async-await on stable Rust!](https://blog.rust-lang.org/2019/11/07/Async-await-stable.html)
* [Getting Started with Rust](https://matthewjberger.xyz/rust/Getting-Started-With-Rust/)
* [How Swift Achieved Dynamic Linking Where Rust Couldn't](https://gankra.github.io/blah/swift-abi/)
* [A simple TCP client and server application: echo](https://riptutorial.com/rust/example/4404/a-simple-tcp-client-and-server-application--echo)
* [Rust Error Handling Survey](https://blog.yoshuawuyts.com/error-handling-survey/)
* [Neat Rust Tricks: Passing Rust Closures to C](https://blog.seantheprogrammer.com/neat-rust-tricks-passing-rust-closures-to-c)
* [Building and Deploying a Rust library on iOS](https://mozilla.github.io/firefox-browser-architecture/experiments/2017-09-06-rust-on-ios.html)
* [How to Build and Run the Compiler](https://rust-lang.github.io/rustc-guide/building/how-to-build-and-run.html)
* [Rust on mobile](https://github.com/mtak-/rust-on-mobile/blob/master/examples/ios/example01.md)
* [A History of HTML Parsing at Cloudflare: Part 2](https://blog.cloudflare.com/html-parsing-2/) - a really interesting article. Also links to other interesting rust articles at the bottom.
* [readrust](https://readrust.net/)
* [rustup component availability by date](https://rust-lang.github.io/rustup-components-history/x86_64-unknown-linux-gnu.html)
* [Rust Database Connectivity (RDBC)](https://andygrove.io/2020/01/rust-database-connectivity-rdbc/)
* [From Zero to main(): Bare metal Rust](https://interrupt.memfault.com/blog/zero-to-main-rust-1)
* [The ITM and the quest for faster logging](http://blog.japaric.io/itm/)
* [A zen garden sandbox. Will take a gcode drawing and sketch it in the sand.](https://github.com/etrombly/sandbox)
* [The design and implementation of a lock-free ring-buffer with contiguous reservations](https://ferrous-systems.com/blog/lock-free-ring-buffer/)
* [Memory safe DMA transfers](https://blog.japaric.io/safe-dma/)
* [clang - the Clang C, C++, and Objective-C compiler — Clang 11 documentation](https://clang.llvm.org/docs/CommandGuide/clang.html#code-generation-options)
* [Robots, embedded Rust, $2,350 keyboards, and Iranian P/E ratios](https://tinyletter.com/kevinlynagh/letters/robots-embedded-rust-2-350-keyboards-and-iranian-p-e-ratios)
* [Expanding rust macros](https://github.com/dtolnay/cargo-expand)
* [Cross Compiling Rust for the Raspberry Pi](https://chacin.dev/blog/cross-compiling-rust-for-the-raspberry-pi/)
* [A look into ways to implement and share data with interrupt handlers in Rust](https://therealprof.github.io/blog/interrupt-comparison/)
* [async/await on embedded Rust](https://ferrous-systems.com/blog/async-on-embedded/)
* [Crate publishing guidelines and tips](https://blog.wnut.pw/2020/03/12/crate-publishing-guidelines-and-tips/)

* Dealing with rust errors now that Description is gone:
```rust
#[derive(Debug)]
pub enum ApiClientError {
    HTTPRequestError(reqwest::Error),
}

impl Error for ApiClientError {}

impl From<reqwest::Error> for ApiClientError {
    fn from(err: reqwest::Error) -> APIClientError {
        APIClientError::HTTPRequestError(err)
    }
}

impl fmt::Display for ApiClientError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match *self {
            APIClientError::HTTPRequestError(ref err) => err.fmt(f),
        }
    }
}
```
from: [this discourse post](https://users.rust-lang.org/t/how-to-handle-custom-errors-after-description-deprecation/39828/2)
* Rust Option/Result conversions:
![Rust Option/Result conversions](https://github.com/dhylands/wiki/blob/master/Pictures/Rust-Option-Result.jpg)
* [libc written in rust](https://gitlab.redox-os.org/redox-os/relibc)
* [Minimizing Rust Binary Size](https://github.com/johnthagen/min-sized-rust#optimize-libstd-with-xargo)
* Interesting blog post on [running python from within rust](https://blog.m-ou.se/writing-python-inside-rust-1/) using proc macros.
* [Rust Tips & Tricks](https://mudit.blog/rust-tips-and-tricks/)
* [Rust on a ATSAMD51](http://blakesmith.me/2020/05/20/rust-on-a-atsamd51.html)
* [stm32-dma-benchmark](https://github.com/yjh0502/stm32-dma-benchmark) - Looks like using DMA is faster than memcpy for transfers >= 32 bytes.
* [Create Your Own Programming Language with Rust](https://createlang.rs/)
* [Rust Zurich Meetup - Slide Decks](https://github.com/rust-zurichsee/meetups/)
* [Tour of Rust](https://tourofrust.com/)
* [Rewritten in Rust: Modern Alternatives of Command-Line Tools](https://zaiste.net/posts/shell-commands-rust/)
* [Single Page Applications using Rust](http://www.sheshbabu.com/posts/rust-wasm-yew-single-page-application/)
* [gdbstub 0.2: An ergonomic, allocation-free implementation of the GDB Remote Serial Protocol in Rust](https://www.reddit.com/r/rust/comments/hpys1x/gdbstub_02_an_ergonomic_allocationfree/)
* [Cargo [features] explained with examples](https://dev.to/rimutaka/cargo-features-explained-with-examples-194g)
* [Run Rust on your embedded device from VSCode in one click](https://ferrous-systems.com/blog/run-rust-on-your-embedded-device-from-vscode/)
* [Linkme: safe cross-platform linker shenanigans](https://github.com/dtolnay/linkme)
* [Rust Embedded Working Group](https://rust-embedded.github.io/blog/newsletter-24/)
* [Learning Rust: The Compiler is your Friend](https://ferrous-systems.com/blog/the-compiler-is-your-friend/)
* [probe-run, run embedded Rust apps like native apps](https://ferrous-systems.com/blog/probe-run/)
* [As above, so below: Bare metal Rust generics 1/2](https://www.ecorax.net/as-above-so-below-1/)
* [My terminal became more Rusty](https://mahmoudashraf.dev/blog/my-terminal-became-more-rusty)
* [defmt, a highly efficient Rust logging framework for embedded devices](https://ferrous-systems.com/blog/defmt/)
* [Optional parameters in Rust](https://vidify.org/blog/rust-parameters/)
* [Learning Rust: OMG WTF RS – resources to help you get started with Rust](https://ferrous-systems.com/blog/omg-wtf-rs-resources-to-help-you-get-started-with-rust/)
* [Introduction - The Rust Performance Book](https://nnethercote.github.io/perf-book/)

When invoking rustc, you can use `-Z print-link-args` to print out the arguments sent to the linker.

* [Drogue Device is a new async-based actor framework for embedded rust](https://blog.drogue.io/introducing-drogue-device/)
* [startup: Run Rust code "before main"](https://github.com/thomcc/startup)
* [Rust is for Robotics](http://robotics.rs/)
* [k: Kinematics library for rust-lang](https://github.com/openrr/k)
* [An introduction to programming in rust](https://medium.com/better-programming/an-introduction-to-programming-in-rust-76181db9665c)
* [Rust Language Cheat Sheet](https://cheats.rs/)
* [Rust error management: lessons learned](https://dev.to/somedood/generic-impl-blocks-are-kinda-like-macros-1aa0)
* [Flott - Motion Control in Rust](https://flott-motion.org/)
* [Last Month in Flott - March 2021 - Flott](https://flott-motion.org/news/last-month-in-flott-march-2021/)
* [Rust and TUI: Building a command-line interface in Rust](https://blog.logrocket.com/rust-and-tui-building-a-command-line-interface-in-rust/)
* [Using std in embedded Rust](https://timmmm.github.io/std-embedded-rust/index.html)
* [The GPIO war: macro bunkers for typestate explosions (2) - cuervo](https://www.ecorax.net/macro-bunker-2/)
* [Why Rust for Robots?](https://www.tangramvision.com/blog/why-rust-for-robots)
* [Sylvain Kerkour - How to create small Docker images for Rust](https://kerkour.com/blog/rust-small-docker-image/)
* [Pin and suffering - fasterthanli.me](https://fasterthanli.me/articles/pin-and-suffering)
* [Rust map files](http://ramblingfoo.blogspot.com/2019/06/how-to-generate-usable-map-file-for.html?m=1)

Free Resources for Beginners
* [Ferrous Teching Material](https://ferrous-systems.github.io/teaching-material/)
* [Tour of Rust](https://tourofrust.com/index.html)
* [Rustlings](https://github.com/rust-lang/rustlings)
* [rust-unofficial/patterrns](https://github.com/rust-unofficial/patterns) - A catalogie of Rust design patterns, anti-patterns, and idioms.
* [Rust Nibbles - Gazebo:Dupe](https://developers.facebook.com/blog/post/2021/07/06/rust-nibbles-gazebo-dupe/)
* [FxHasher - A brutally effective hash function in Rust](https://nnethercote.github.io/2021/12/08/a-brutally-effective-hash-function-in-rust.html)
* [Byte Slab](https://docs.rs/byte-slab/latest/byte_slab/) is a crate that provides a pool or slab of bytes, which can be granted in fixed-size chunks