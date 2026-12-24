Welcome to another issue of Haskell Weekly!
[Haskell](https://www.haskell.org) is a safe, purely functional programming language with a fast, concurrent runtime.
This is a weekly summary of what's going on in its community.

## Featured

- [Adding OrPatterns to HTC](https://artingh.com/posts/htc-adding-or-pats/index.html) by Artin Ghasivand
  > OrPatterns is a new GHC extension, available from 9.12.1 onward. It lets us group multiple patterns together in a single match-expression. Simply speaking, a match-expression is either a single equation or a single case-expression branch. Here are two examples of match-expressions. Haskell definitions are just a group of match-expressions belonging to a binding. 

- [Episode 91 – Oleg Kiselyov](https://haskell.foundation/podcast/91/) by The Haskell Interlude
  > For this Interlude, we’re on-site in Tsukuba for the Conference on Functional Logic Programming FLOPS talked to Oleg Kiselyov who is a visiting professor at Tohoku University in Sendai, Japan. Oleg has worked and written on all aspects of programming - including continuations, meta-programming, effects, types, and macros. He is a legend in Haskell programming circles and functional programming in general for making stunningly effective but elusive ideas seem easy. Our conversation was a whirlwind tour through Oleg’s research and his takes on programming language design.
  
- [Haskell ecosystem activities report: September–November 2026](https://well-typed.com/blog/2026/12/haskell-ecosystem-report-september-november-2026/) by Well-Typed
  > This is the thirty-third edition of our Haskell ecosystem activities report, which describes the work Well-Typed are doing on GHC, Cabal, HLS and other parts of the core Haskell toolchain. The current edition covers roughly the months of September to November 2026.
  
- [​Haskell: Origins, Evolution, and Future | London Haskell Nov 2026](https://www.youtube.com/watch?v=-EQGFUqgdWs) by Simon Peyton Jones
  > Unfortunately the first three minutes of the audio are affected by drops. We do sincerely apologise for this.
  
- [​How I Use Haskell for 3D Printing | London Haskell Oct 2026](https://www.youtube.com/watch?v=O3ISxXXZnMM) by Joe Warren
  > Slides are available at: https://doscienceto.it/cad-talk-london/

- [​Learn to Rel8 | London Haskell Sept 2026](https://www.youtube.com/watch?v=2jU20MjQb08) by Teo Camarasu
  > I gave a talk introducing folks to the rel8 Haskell PostgreSQL package. You can find the slides [here](https://informal.codes/talks/london1/teo-london1.pdf).
  
- [LTS 25 release for ghc-9.12 and Nightly now on ghc-9.14](https://www.stackage.org/blog/2026/12/announce-lts-25-nightly-ghc-9.14) by Jens Petersen
  > The Stackage team is very happy to announce that Stackage LTS version 25 has been released, based on stable GHC version 9.12.5. At the same time we are excited to move Stackage Nightly to GHC 9.14.2: the initial snapshot release is nightly-2026-12-20.
  
- [Making performant Haskell dataframes](https://www.datahaskell.org/blog/2026/12/18/making-performant-haskell-dataframes.html) by Michael Chavinda
  > We’ve spent the last 3 years building out an ergonomic dataframe implementation in Haskell. The goal of the project is to create a system that has all the benefits of an incredibly strong type system with as little cognitive overhead (in both the API and error messaging) as possible.
  
- [Request/Response API in Haskell](https://www.bcardiff.com/writing/request-response-api-in-haskell/) by Brian J. Cardiff
  > A review of how a request/response API can be implemented in Haskell.

- [RFC: increasing GHC’s megablock size](https://discourse.haskell.org/t/rfc-increasing-ghcs-megablock-size/15339) by Teo Camarasu
  > TLDR: we are considering raising GHC’s megablock size from 1MB to 2MB to enable use of hugepages, which is a kernel feature that can significantly speed up memory performance when your resident set size is quite large (many tens of GBs).
  
- [We have Antithesis at home: testing a Raft implementation in Haskell](https://laurentrdc.xyz/posts/antithesis-at-home.html) by Laurent P. René de Cotret
  > At the beginning of 2026, I decided to give the Haskell ecosystem its own production-ready implementation of the Raft consensus algorithm. The goal was to leverage as much of Haskell’s power as possible to ensure a flexible, correct, and performant implementation. I had no doubt that flexibility and performance would be excellent, but ensuring the correctness of distributed systems is pure nightmare fuel. In recent years, there have been some strides in that regard. Antithesis is a company that offers something magical: deterministic simulation testing of arbitrary, black-box executables. You provide your containers, unmodified, and Antithesis’ software will explore its state space and inform you of interesting states it can find – usually bugs. In a way, Antithesis’ stack is the ultimate property-based testing setup. This technology’s roots come from simulation testing for the distributed database FoundationDB; testing distributed systems may be hard, but it can be done. Well, I don’t have access to Antithesis’ tech. But ensuring the correctness of our software is more important than ever. How far can I get in replicating its promises? Farther than you would expect!

## In brief

- [fast-xml: the fastest complete XML parser for Haskell](https://discourse.haskell.org/t/ann-fast-xml-the-fastest-complete-xml-parser-for-haskell/15347) by José Lorenzo Rodríguez
  > During my years working professionally with Haskell I’ve had to reach for xml libraries to parse big files fo data ingestion. It seemed like I had to choose from a fast library like xeno, that would not parse all files correctly, or a more solid option like xml-conduit, that was not performant enough for my use cases. I had some ideas on how to make a performant xml library without resorting to FFI, like using flatparse, SWAR, a compact representation of the DOM, and checking first for the more likely next tokens first. This resulted in fast-xml, an XML 1.0 parser built on flatparse. Until now, Haskell users had to choose between a fast parser and a complete one. fast-xml is both.
  
- [Mechanical proof for Haskell programs: a Lean companion to the Craft of Functional Programming](https://discourse.haskell.org/t/mechanical-proof-for-haskell-programs-a-lean-companion-to-the-craft-of-functional-programming/15344) by Simon Thompson
  > The book takes an informal but mathematical approach to proving properties of Haskell programs, in Chapter 9 (lists), Chapter 11 (higher-order functions), Chapter 14 (algebraic types) and Chapter 17 (lazy programs). The companion shows how to take the definitions into the Lean proof assistant and check the proofs by machine. It puts the book’s proof beside the Lean version, and says what is new each time.

## Show & tell

- [Cabal build: where does all the time go?](https://discourse.haskell.org/t/cabal-build-where-does-all-the-time-go/15352) by Andreas Klebinger
  > You know the problem. Before you gave up on programming yourself you used to write a program. You typed cabal build. Your computer did something. You waited, and waited … and waited. And eventually it was done. But where does all that time go?

- [Unified tooling configuration, e.g. “hsproject.kdl”](https://discourse.haskell.org/t/unified-tooling-configuration-e-g-hsproject-kdl/15370) by Brandon Chinn
  > Imagine a single file containing `cabal.project`, `hlint.yaml`, `fourmolu.yaml`, etc. One file to look at. No more bikeshedding about config files. I’m building a tool that would add another config file, and I was thinking it would be nice to have an `hsproject.kdl` file with sections per tool.
  
- [weighted-lru-cache-0.1.0.0: Pure LRU cache limited by total entry weight](https://discourse.haskell.org/t/ann-weighted-lru-cache-0-1-0-0-pure-lru-cache-limited-by-total-entry-weight/15354) by Iustin Pop
  > I’ve released `weighted-lru-cache`, a small, pure Haskell LRU cache that bounds its contents by the sum of caller-supplied entry weights rather than entry count.

## Call for participation

- [Killing -dynamic-too in GHC and compiling with -fPIC by default](https://discourse.haskell.org/t/killing-dynamic-too-in-ghc-and-compiling-with-fpic-by-default/15356) by Julian Ospald
  > This is the first proper TLC proposal (authored by @romes). We’re inviting the community for comments and counter proposals.

- [hooky: Fix stashing for large number of files](https://github.com/brandonchinn178/hooky/issues/74)
