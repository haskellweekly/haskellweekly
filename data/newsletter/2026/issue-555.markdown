Welcome to another issue of Haskell Weekly!
[Haskell](https://www.haskell.org) is a safe, purely functional programming language with a fast, concurrent runtime.
This is a weekly summary of what's going on in its community.

## Featured

- [Faster Hackage Search and a GHC Playground](https://serokell.io/blog/hackage-search-ghc-playground) by Vladislav Zavialov
  > Serokell maintains a few websites for people who use and develop GHC. This month, three of them got a major update.

- [GHC 9.12.5 has finally been released](https://discourse.haskell.org/t/ghc-9-12-5-has-finally-been-released/15308) by MangoIV
  > The GHC developers are very pleased to announce that GHC 9.12.5 has been finally released. After 5 release candidates and almost half a year of delay due to a never-ending influx of new critical bugs that we needed to backport, we are optimistic that this is a good improvement over 9.12.4.
  
- [GHC 10.0.1-rc1 is now available!](https://discourse.haskell.org/t/ghc-10-0-1-rc1-is-now-available/15317) by Zubin
  > The GHC developers are very pleased to announce the availability of the first release candidate of GHC 10.0.1.
  
- [Introducing HTC, The Haskell Typechecker](https://artingh.com/posts/introducing-htc/index.html) by Artin Ghasivand
  > Enter The Haskell Compiler (HTC). HTC is a new Haskell typechecker, based on a formalism (developed by me, Simon Peyton Jones, and Richard Eisenberg). It’s written for readability and a one-to-one correspondence with the formalism paper. Every judgement has a corresponding function and every equation of that function has a one-to-one correspondance with the rule. Aside from a few implementation-specific details, every line corresponds to a premise.
  
- [Lightweight Profiling with GHC Stack Profiler](https://www.well-typed.com/blog/2026/12/lightweight-profiling-with-ghc-stack-profiler/) by Hannes Siebenhandl, Wen Kokke
  > Well-Typed are happy to announce GHC Stack Profiler, a new lightweight profiler that can be used with any Haskell application built with GHC 9.10 or newer. GHC Stack Profiler works by sampling the run-time system’s call-stack and writing these samples to the eventlog. From there, the samples can be exported to speedscope or analysed in real-time using Eventlog Live. GHC has built-in support for cost-centre profiling, so why develop GHC Stack Profiler? Instrumenting code for cost-centre profiling has an incredibly high overhead even while profiling is not running. On the other hand, GHC Stack Profiler has very little overhead while it’s running and no overhead when it’s not.

- [MicroHs v0.18.0.1](https://discourse.haskell.org/t/microhs-v0-18-0-1/15318) by Lennart Augustsson
  > MicroHs 0.18.0.1 is a major release featuring native assembly evaluators and a JIT compiler for ARM64 and x86-64, OS-threaded safe FFI with callbacks, concurrent independent runtime engines, a much more complete JavaScript/WASM FFI, a language server with a VS Code extension, and prebuilt binary releases.
  
- [Shift-Register Tape Scans: Tying the Knot on Advent of Code (Interactive)](https://blog.jle.im/entry/shift-register-tape-scans.html) by Justin Le
  > I have turned many of my solutions into many blog posts in the past, and I also publish my raw solutions in an Advent of Code Megarepo and write short bite-sized reflections every day, if you’d like to follow along. This year, Day 4’s (shortest repeating partial prefix) solution admitted a neat solution via knot-tying to zip a list with its own future self to build a chain that references itself. Knot-tying is maybe one of the more “mystical” (or “wat”-inducing) techniques you encounter when learning Haskell, but it is a actually a pretty common technique used to implement So, I’ll explain a solution here, and also present some interactive visualizations and animations to try to help explain it all in an intuitive way.

## In brief

- [Amazonka 2.1 is out](https://discourse.haskell.org/t/amazonka-2-1-is-out/15316) by jackdk
  > The Amazonka team would like to announce the `2.1` release, now available on Hackage. This release collects bug fixes and AWS service updates since `2.0`.

- [aihc 1.0.0 - AI Haskell Compiler](https://discourse.haskell.org/t/ann-aihc-1-0-0-ai-haskell-compiler/15315) by David Himmelstrup
  > AIHC is a Haskell compiler written by AIs. This is the first release that doesn’t use GHC; the compiler bootstraps via a Haskell interpreter (written in C) and then self-hosts.
  
- [microecta: A lightweight library for enumerative program synthesis](https://www.linkedin.com/posts/tritlo_haskell-programsynthesis-functionalprogramming-share-7470176258899841025-FBz1/) by Matthías Páll Gissurarson
  > If you're working on program synthesis, term search, type-directed code completion, or anything where you need to search a huge structured space without enumerating it, give it a look.
  
- [mistnet 0.1.0.0: a front end for hdb, made for agents](https://discourse.haskell.org/t/ann-mistnet-0-1-0-0-a-front-end-for-hdb-made-for-agents/15300) by Jozef Koval
  > mistnet lets an agent (or a script) look at the values of a Haskell program while it runs. It uses hdb, the step-through debugger for GHC.
  
- [pure-borrow 0.2.0.0](https://discourse.haskell.org/t/ann-pure-borrow-0-2-0-0/15310) by Hiromi Ishii
  > This is the third major release of Pure Borrow, a Linear Haskell realisation of Rust-style borrowing.

- [What's New in inline-python 0.3.0.0](https://sabela.datahaskell.com/s/6423fa29ccd85ad945a2da96614eba3f51d1afcfcf1c9240) by Michael Chavinda
  > `inline-python` 0.3.0.0 (released 2026-10-15) brings major upgrades for calling Python's scientific, ML, and plotting ecosystem from Haskell. This interactive notebook showcases new features from the 0.3.0.0 changelog.

## Show & tell

- [simdy 0.1.0.0 – A library for SIMD programming](https://discourse.haskell.org/t/ann-simdy-0-1-0-0-a-library-for-simd-programming/15305) by Arata Mizuki
  > `simdy` is a modern SIMD wrapper that targets recent versions of GHC. It aims for an easy-to-use interface by making use of modern GHC extensions such as `TypeFamilies`, `QuantifiedConstraints` and `RequiredTypeArguments`.

## Call for participation

- [free-alacarte: Add a runnable Teletype example to the test suite](https://github.com/jjba23/free-alacarte/issues/3)
- [swarm: Pretty-printing does not preserve integer base notation](https://github.com/swarm-game/swarm/issues/2836)
