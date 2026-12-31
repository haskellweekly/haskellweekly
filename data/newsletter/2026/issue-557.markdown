Welcome to another issue of Haskell Weekly!
[Haskell](https://www.haskell.org) is a safe, purely functional programming language with a fast, concurrent runtime.
This is a weekly summary of what's going on in its community.

## Featured

- [Bracket Abstraction over Combinator Graphs](https://www.krook.dev/posts/graphbracket/post.html) by Robert Krook
  > Having spent the past six months preparing for and defending my PhD thesis, I finally have some time for hacking. My current research involves combinator graph reduction and all the interesting mechanisms that entails. Recently, I needed to implement bracket abstraction, a well-known algorithm for compiling lambda terms to combinators, over a graph. Implementing the algorithm was no problem, but the heap operations obscured the concise rules of the classical version. In this post, I introduce bracket abstraction and graph reduction, then show how I separate the abstraction rules from the operations that inspect and build the graph. The result is a function that feels “beautifully functional”, and something I would be happy to show my advisors!

- [Designing a zero-boilerplate Haskell FFI for Jsonnet with GADTs](https://moleike.github.io/blog/haskell-jsonnet-ffi/) by Alexandre Moreno
  > Six years ago, I started writing haskell-jsonnet, a Jsonnet interpreter in Haskell. Jsonnet is a data-templating language that extends JSON’s data model with first-class functions and object mixins. It is pure and hermetic, so configuration outputs are reproducible, and—like Haskell—it uses call-by-need evaluation. Its core language and evaluation semantics are laid out in a semi-formal specification. Following the official specification, the bulk of `std.jsonnet` is self-hosted in roughly 1,700 lines of pure Jsonnet, backed by a small kernel of built-in primitives for things like reflection, numerics, and hashing functions. Self-hosting makes bootstrapping easy, but searching, sorting, string manipulation, or data-marshaling methods like `std.manifestYamlDoc` would benefit from reusing functions on Hackage. Moving toward a mostly native `std` meant building a proper foreign function interface (FFI) between Haskell and Jsonnet.

- [Haskell Foundation’s 2026 Retrospective](https://haskell.foundation/news/2026-12-26/2026-retrospective.html) by Laurent P. René de Cotret
  > The Haskell Foundation’s Chair of the Board has shared the following letter to all collaborators of the Haskell Foundation.
  
- [How dataframe-sql came to be](https://mchav.github.io/dataframe-sql/) by Michael Chavinda
  > This post doubly serves as an announcement of a library (`dataframe-sql`) I’ve been working on, as well as the a short story of how it came to be. I thought to write this out as a story after reading the hackernews posts Everyone is building something and no one is using anything and my hope is that it motivates people to use more things.
  
- [How HTC builds derivation trees](https://artingh.com/posts/htc-with-deriv-part-I/index.html) by Artin Ghasivand
  > In the previous post, we talked about how the type-inference algorithm implemented in the HTC typechecker directly implements the inference rules of the corresponding paper. Now, we want to take advantage of this fact and generate a derivation tree that corresponds to the program we are typechecking. But how can we do this nicely? We can do this by building the tree of our typechecking functions’ execution order. In fact, the mechanism described here could be utilized to build the execution graph of any function, or program.
  
- [Megaparsec 10](https://markkarpov.com/post/megaparsec-10) by Mark Karpov
  > Megaparsec dates back to pretty much the time when I first started writing Haskell seriously. It has seen many redesigns, but there hasn’t been a new major release since 2020—that’s how old Megaparsec 9 is! Megaparsec 9 wasn’t particularly innovative either, so the most recent big redesign of Megaparsec actually happened in November 2019. To be clear, Megaparsec was never abandoned and saw five new releases in 2026 alone (excluding 10.0.0). The 9.x.x line spanned 6 years and was mostly about little tweaks here and there plus building genuinely new Unicode capabilities. But even though Megaparsec got some things right, it also got a few things wrong—and those things remained unfixed, because fixing them required a significant amount of work and a new major version.
  
- [Over-engineered data structures in Haskell](https://www.tweag.io/blog/2026-12-24-over-engineered-data-structures-in-haskell/) by Mathieu Montin
  > Recently, I’ve been bitten by some sort of over-engineering frenzy when defining new Haskell datatypes. It seems inevitable, yet it keeps pushing me in a questionable direction, where perfect may be becoming the enemy of good. I’m struggling to strike a proper balance between simplicity and type-safety. By putting this frenzy into words, I seek to draw a proper line between these two seemingly conflicting notions. I also hope to help readers who may encounter the same struggle, and to make sense of the creeping indecision that surfaces much too often in my regular Haskell development.

## In brief

- [AmeriHac 2027 Speakers Announcement](https://discourse.haskell.org/t/amerihac-2027-speakers-announcement/15445) by Laurent P. René de Cotret
  > The Haskell Foundation’s upcoming AmeriHac 2027 will have speakers again this year, to share inspiration about Haskell’s use in industry.
  
- [SEC EDGAR for Haskell — find and read company filings](https://discourse.haskell.org/t/ann-sec-edgar-for-haskell-find-and-read-company-filings/15406) by Marek Dudek
  > The SEC is the U.S. Securities and Exchange Commission. EDGAR is its free public filing system. It’s where you can read a company’s annual report (Form 10-K) or look up a significant event, such as a change of CEO (Form 8-K). In Starbucks’ 2025 annual report, a footnote shows that the company recognised $222.4 million in revenue from prepaid card balances it expected customers never to spend.
  
- [zip-writer-0.1.0.0: A library that does one thing: it writes ZIP archives as a single-pass stream](https://discourse.haskell.org/t/ann-zip-writer-0-1-0-0-a-library-that-does-one-thing-it-writes-zip-archives-as-a-single-pass-stream/15412) by Iustin Pop
  > I’ve released another very small, very focused library, as an off-shoot of my existing work. This is zip-writer, a library designed to reliably and correctly stream zip files from a web app, in constant memory, apart from a small record per file (about 120 bytes). No reading, no encryption, no compression (today).

## Show & tell

- [FastHs: A vibe-coded, self-hosting Haskell dialect with checked native stack bounds](https://discourse.haskell.org/t/fasths-a-vibe-coded-self-hosting-haskell-dialect-with-checked-native-stack-bounds/15403) by Longlong Yang
  > I’d like to share FastHs, an experiment in vibe coding a programming language and its compiler with AI coding agents. The idea was to explore how far AI-assisted development could take a strict Haskell dialect designed for high-performance, low-latency systems programming.
  
- [Purely Functional Reactive 3D Engines: Theory and Implementation (17 chapters + 10 live WebGPU demos)](https://discourse.haskell.org/t/online-book-purely-functional-reactive-3d-engines-theory-and-implementation-17-chapters-10-live-webgpu-demos/15434) by Yusuke Kajimoto
  > I have been writing an independent online monograph, Purely Functional Reactive 3D Engines: Theory and Implementation (`pfr3d`), and the 17 main chapters (plus a skippable Chapter 0 toolkit) are now readable online in both English and Japanese. The book attempts to derive a complete, `4×4`-matrix-free 3D engine—from foundations to a working 60fps WebGPU runtime—in a single calculational style (following Dijkstra, Backhouse, Bird & de Moor, and Oliveira).
  
- [SIMD in Haskell without LLVM: twice as fast, and about 80% of the speed of optimised C](https://discourse.haskell.org/t/simd-in-haskell-without-llvm-twice-as-fast-and-about-80-of-the-speed-of-optimised-c/15422) by certumiter
  > GHC can generate SIMD code on x86-64 without LLVM. This has worked since GHC 9.12, released in December 2024, and GHC 9.14 extends it with 128-bit integer operations. I was curious to see the result on a program where performance really matters: llama2.hs, a port of Andrej Karpathy’s llama2.c that runs small Llama 2 models from a single Haskell file.

## Call for participation

- [phino: Rename the normalization rule `norho` to `lone`](https://github.com/objectionary/phino/issues/2800)
