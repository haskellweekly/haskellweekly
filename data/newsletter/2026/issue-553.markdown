Welcome to another issue of Haskell Weekly!
[Haskell](https://www.haskell.org) is a safe, purely functional programming language with a fast, concurrent runtime.
This is a weekly summary of what's going on in its community.

## Featured

- [cabal-buck2: buck2 build support for general Haskell packages](https://www.michaelpj.com/blog/2026/11/29/cabal-buck2.html) by Michael Peyton Jones
  > By replacing `cabal`’s built-in build system, we’re able to get very substantial speed improvements. On the CircuitHub codebase, we see approximately 2x speedups on clean builds, and 10x+ improvements on incremental builds (depending on what you’re doing). In some cases incremental rebuilds can even beat `:reload` in `ghci`! Later I’ll show some more extensive results from some open-source projects.

- [Classic Shift Ciphers with `lens` and `finite-typelits`](https://jackkelly.name/blog/archives/2026/11/26/classic_shift_ciphers_with_lens_and_finite-typelits/) by Jack Kelly
  > A good friend has been trolling me recently with a CTF-style treasure hunt, and some of the clues have been obscured behind classic shift ciphers. This has given me a chance to play with some of my favourite combinators from lens, as well as mess around with finite-typelits, which I’ve wanted to do for some time. The implementation of the ciphers turned out to be quite elegant, so I thought I’d write them up.

- [Episode 90 – David Luposchainsky](https://haskell.foundation/podcast/90/) by The Haskell Interlude
  > In this Interlude, we sat down with David Luposchainsky. David is senior consultant at TNG and one of the founders of MuniHac, and has a long history with Haskell. We had a far-ranging conversation from compiler construction to shaping the evolution of the language to generative art: David built his own CNC machine and programmed it with Haskell. We also talked about the arc from a Physics degree to programming, and reflected on the perils of language evolution and language popularity. Enjoy!

- [Exception Best Practices](https://www.well-typed.com/blog/2026/11/exception-best-practices/) by Edsko de Vries
  > Good exception handling is difficult in any language, but all the more so in Haskell, where asynchronous exceptions mean that code can be interrupted at almost any point. In this blog post we will discuss a series of recommendations, focusing on three goals.

- [Experimental Dependent Types in Haskell Fork](https://discourse.haskell.org/t/ann-experimental-dependent-types-in-haskell-fork/15214) by Matthías Páll Gissurarson
  > Today I’m releasing my fork of GHC that has `-XDependentTypes`. To showcase what the fork could do, I had Gemini 4 Neon port Programming Language Foundations in Agda to using dependent Haskell instead, and thanks to the excellent GHC WASM backend, you can play around with it in the browser directly. It even includes an Agda mode based on my valid hole-fits (and a hole-fit plugin), so you can get help with writing your proofs.
  
- [GHC 9.12.5-rc5 is now available](https://discourse.haskell.org/t/ghc-9-12-5-rc5-is-now-available/15199) by MangoIV
  > The GHC developers are pleased to announce the availability of the fifth release candidate for GHC 9.12.5, ghc-9.12.5-rc5.
  
- [GHC 9.14.2 is finally available!](https://discourse.haskell.org/t/ghc-9-14-2-is-finally-available/15236) by Zubin
  > The GHC developers are very pleased to finally announce the release of GHC 9.14.2.
  
- [Not Slop: Haskell in the Age of AI](https://www.well-typed.com/blog/2026/12/haskell-vs-ai/) by Edsko de Vries
  > In the 18 months before the Riemann hypothesis was solved by AI, Grant Sanderson of the excellent educational mathematics YouTube channel 3Blue1Brown had been interviewing mathematicians, asking them “How would you feel if AI produced a Lean-verified proof of the Riemann hypothesis, incomprehensible to humans?” The answer was almost universally some variant of “such a proof would have some value, but ultimately the real value is in advancing our understanding of mathematics, not merely in having the proof”. As software engineers, we struggle with a similar question. “How would you feel if you could press a button, and out comes an enormous piece of code, incomprehensible to humans, that solves the problem?” Many of us at Well-Typed are recovering academics, occasionally falling off the wagon and writing the odd research paper, and we value understanding for understanding’s sake. We might therefore have a reaction similar to that of our mathematician colleagues to the proof of the Riemann hypothesis. Yet, we must acknowledge that in industry there is real value in the object itself, even if we don’t necessarily understand it.
  
- [Tilia: the little tree that grew](https://markkarpov.com/post/tilia-the-little-tree-that-grew) by Mark Karpov
  > A couple of months ago I announced a new formatter for Haskell—Tilia. The announcement post discussed the high-level design decisions I made, and while some readers appreciated it, many more remained puzzled as to what this new formatter brings to the table—I think this was the top Reddit comment, for example. Shortly after the announcement someone opened an issue on Tilia’s issue tracker asking for a comparison with other formatters. I also received a few questions by email asking about Tilia and the future of formatting Haskell in general. All this convinced me that a follow-up post was in order, this time a much more practical one, ideally with examples. I held off on writing it, though, because I was not yet completely happy with Tilia and wanted to do more work before writing about it again. That work has largely been done now and I have a few exciting updates to share.
  
- [Type-level Haskell from Zero to Advent](https://www.youtube.com/watch?v=7je2fS2Y8NI) by Mitchell Vitez
  > In this workshop, we’ll treat Haskell’s type system as its own language, learning:

  > * How to declare type-level data structures
  > * How to define type-level functions
  > * How to do type-level parsing

  > Finally, we’ll tackle some real Advent of Code problems using only types!

## In brief

- [cabal-buck2 0.6.0.0: now with per-module compilation](https://discourse.haskell.org/t/ann-cabal-buck2-0-6-0-0-now-with-per-module-compilation/15219) by Simon Marlow
  > We’ve just made a new release of `cabal-buck2`, the Cabal extension that lets you use Buck2 as the build system for a Cabal project. There are some fairly major improvements in this release.
  
- [Kalesvolgh 0.4 – structural-textual editor for haskell (like paredit)](https://discourse.haskell.org/t/ann-kalesvolgh-0-4-structural-textual-editor-for-haskell-like-paredit/15193) by Execute
  
- [Layoutz 1.0: Simple, zero-dep Haskell TUIs feather (5x faster than Go’s BubbleTea w/ a smaller mem-footprint) now w/ Adaptive Components & Mouse Handling](https://discourse.haskell.org/t/layoutz-1-0-simple-zero-dep-haskell-tuis-5x-faster-than-gos-bubbletea-w-a-smaller-mem-footprint-now-w-adaptive-components-mouse-handling/15243) by Matthieu Court

- [More progress on the book - Patterns in Functional Programming](https://patternsinfp.wordpress.com/2026/11/29/more-progress-on-the-book/) by Jeremy Gibbons
  > I have now sent (what I hope to be the final version of) the book off to the publishers. I still have to finish off the solutions to the exercises, which I will put online separately from the published book. It now looks like it will appear in February 2027. 

- [pgfmt Format your hasql-th blocks (or any other SQL file)](https://discourse.haskell.org/t/ann-pgfmt-format-your-hasql-th-blocks-or-any-other-sql-file/15194) by José Lorenzo Rodríguez
  > We have been using this SQL formatter at work that we built in house. With the help of an LLM we managed to extract it from our code base and make it a proper tool for general use.

## Show & tell

- [A two-way merge in Haskell on Algo.pw](https://algo.pw/) by Algo.pw
  > We made a step-through example of merging two sorted arrays for Algo.pw. The inputs are `[1,4,4,9]` and `[2,4,8]`. When both heads are `4`, you can pause, predict which one the guard picks, and see the corresponding input index advance. The result is built with `Data.Sequence.(|>)`. Run and edit the example in the [Haskell Playground](play.haskell.org/saved/Bea9Nhd3). Follow the same input [one step at a time](algo.pw/merge-sorted?ui=en#lang=haskell&numbers=1,4,4,9&second=2,4,8&mode=run&step=1).

- [Distributed consensus library and ecosystem with built-in DST](https://discourse.haskell.org/t/ann-distributed-consensus-library-and-ecosystem-with-built-in-dst/15204) by Laurent P. René de Cotret
  > Over the past year, I have been working on an implementation of the Raft consensus algorithm in Haskell, which allows for distributed consensus. In particular, using Raft, one can create a distributed, fault-tolerant state machine. The library has been released on Hackage under the name `raft-consensus`. Bring your own networking and persistence layer!
  
- [GRIN Compiler status update: memory layout control, two level type theory based staging, dependent types, Idris2, MicroHs](https://discourse.haskell.org/t/grin-compiler-status-update-memory-layout-control-two-level-type-theory-based-staging-dependent-types-idris2-microhs/15224) by Csaba Hruska
  > I’ve elaborated the following topics in my recent blog post.
  
- [Improving GHC diagnostics and their decorations](https://discourse.haskell.org/t/improving-ghc-diagnostics-and-their-decorations/15242) by Enrico Maria De Angelis
  > In this post I’m outlining what are the consequences of, and the open questions about, the change to the diagnostics and diagnostics’ decorations I’m proposing in MR !16887. Thanks in advance to whoever will stop by to have a thorough read and to give some feedback for the purpose of reaching consensus.
  
- [Package-health-check // Ecosystem Health Improvement](https://discourse.haskell.org/t/package-health-check-ecosystem-health-improvement/15198) by Benjamin Weber
  > Problem assessment: Ecosystem users don’t use current GHC because packages are not updated with tested-with and base upper bound. Or they try to use it and are frustrated of compilation errors. There is the full spectrum, including “core” libraries (those under “haskell” on GitHub, for example), which aren’t up to date for quite some time with the “tested-with” tag or carry an incorrect base upper bound that lets them fail at compilation just because of that.
  
- [Yet another Haskell 9p2000 file server protocol implementation](https://discourse.haskell.org/t/yet-another-haskell-9p2000-file-server-protocol-implementation/15211) by stevechy
  > I made a repo to experiment with protocol parsing using the 9p2000 file server protocol in Haskell. I wrote up a report about the experience so far.

## Call for participation

- [BOB Conference 2027 (Berlin, Feb 26) - Call for Participation](https://discourse.haskell.org/t/bob-conference-2027-berlin-feb-26-call-for-participation/15235) by Mike Sperber
  > BOB conference is a place for developers, architects, and decision-makers to explore technologies beyond the mainstream in software development and to find the best tools available to software developers today. Our goal is for all participants of BOB to return home with new insights that enable them to improve their own software development experience.

- [GSoC 2027 Call for Ideas](https://discourse.haskell.org/t/gsoc-2027-call-for-ideas/15234) by Aaron Allen
  > On the heels of a successful Google Summer of Code 2026 ( [Google Summer of Code 2026 Wrap-up | The Haskell Programming Language's blog](https://blog.haskell.org/gsoc-2026/) ), we’re hoping to see Haskell take part in the upcoming 2027 edition! To make a strong application, we need a good list of project ideas, and that’s where you come in.

- [cardano-ledger: Remove `hardforkConwayDisallowUnelectedCommitteeFromVoting` from MEMPOOL](https://github.com/IntersectMBO/cardano-ledger/issues/6317)

- [swarm: Deduplicate `mergify.yml` or add CI check for consistency](https://github.com/swarm-game/swarm/issues/2832)
