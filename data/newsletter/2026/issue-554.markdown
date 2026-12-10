Welcome to another issue of Haskell Weekly!
[Haskell](https://www.haskell.org) is a safe, purely functional programming language with a fast, concurrent runtime.
This is a weekly summary of what's going on in its community.

## Featured

- [A visual step-through of the N-queens backtracking algorithm](https://sabela.datahaskell.com/s/25c20e883b7f4c034f888797ee59942766818019196d0411) by Michael Chavinda
  > In this notebook we'll explore backtracking: a simple algorithm that can be used to solve a number of games like Sudoku or (in our case) the N-queens problem.

- [Haskell Foundation DevOps Monthly Log, November 2026](https://discourse.haskell.org/t/haskell-foundation-devops-monthly-log-november-2026/15279) by Bryan Richter
  > During November, I worked on email spam, system access, and service adoption.

- [Haskell Foundation November 2026 Update](https://haskell.foundation/news/2026-12-07/haskell-foundation-update-november-2026.html) by the Haskell Foundation
  > The Haskell Foundation is continuing with its resurrected monthly updates.
  
- [Recursive Algebraic Data Types are Interesting](https://blog.wybxc.cc/blog/adt/) by Jiayi Zhuang
  > One of my favorite things about algebraic data types is how seriously we can take the word algebraic. We are accustomed to interpreting a type with two alternative constructors as a sum, and a constructor with multiple arguments as a product. But if these operations really deserve their algebraic names, perhaps we can do something more interesting than merely translating type declarations into algebraic expressions. Can we actually solve equations involving types?
  
- [Tristan Mc Leay - Mutation Testing With Sydtest](https://www.youtube.com/watch?v=vX7wFW2mHJY) by Melbourne Compose Group
  > Mutation testing is a way of checking our test quality as well as our test coverage: instead of just asking whether a line ran during testing, it asks whether changes to that line would have caused the tests to fail. In the case of a typed functional language, that might be swapping an operator, dropping a case, hard-coding a boolean instead of an if or a guard. If the tests continue to pass with a change in place, then the test suite is usually insufficiently sensitive to changes.

- [Using 4016017 threads and asynchronous exceptions to solve AoC1.1](https://alt-romes.github.io/posts/2026-12-03-using-4016017-threads-and-asynchronous-exceptions.html) by Rodrigo Mesquita
  > A cursed solution to Advent of Code 1.1 which yielded surprisingly good insights about Haskell asynchronous exceptions and (uninterruptible) masking.
  
- [When an interruptible call isn't interruptible](https://well-typed.com/blog/2026/12/interruptible-ffi/) by Zubin Duggal, Edsko de Vries
  > Asynchronous exceptions are fundamental to Haskell’s concurrency model, allowing us to cancel expensive operations and interrupt long-running computations by throwing an exception at the thread running them. They form the basis for common and powerful abstractions used in concurrent Haskell programs, like `timeout` and async’s `race`. This power is significantly limited once a thread crosses the FFI boundary. A blocking foreign call sits outside the runtime’s reach by default. In 2010, the `InterruptibleFFI` extension was introduced to cover this gap and allow the runtime to interrupt foreign calls marked `interruptible` when an async exception arrives. Unfortunately, it turns out the implementation of `InterruptibleFFI` has two nasty race conditions, which mean that foreign calls that are meant to be interruptible aren’t always. In this blog post, we will first give a brief introduction to how `InterruptibleFFI` is meant to be used, before giving an overview of the current implementation and its problems. We will describe some workarounds, and propose how the implementation can be corrected.

## In brief

- [Dreamstop - a language for disambiguating text (built with Haskell)](https://dreamstop.openfp.net/) by Daniel Firth
  > dreamstop is a language for disambiguating text. It checks that a piece of writing very likely means only one thing. A sentence is clear when there is only one way to read it. It is ambiguous when there is more than one way to read it, and it is nonsense when there is no way to read it.

- [From Hugs to Cupid: a little love for an old Haskell interpreter](https://discourse.haskell.org/t/ann-from-hugs-to-cupid-a-little-love-for-an-old-haskell-interpreter/15278) by Andrea Bedini
  > Over the past few months I’ve been working on Cupid, a small Haskell interpreter written in C, based on the September 2006 release of Hugs 98. Hugs was first released on Valentine’s Day in 1995, so Cupid seemed a fitting name for its descendant.

- [GHCup 0.2.7.0](https://discourse.haskell.org/t/ann-ghcup-0-2-7-0/15266) by Julian Ospald
  > A minor release with a few bugfixes and improvements. And the first release of GHCup after the move to codeberg and woodpecker.

- [Tweag beat me to a PubGrub implementation with AI sweat_smile](https://discourse.haskell.org/t/tweag-beat-me-to-a-pubgrub-implementation-with-ai/15253) by Brandon Chinn
  > I started working on a Haskell implementation of PubGrub last month: [brandonchinn178/pubgrub-hs](https://github.com/brandonchinn178/pubgrub-hs). I just found out Tweag was working on an implementation since Sept and published to Hackage right after I started working on this: https://github.com/tweag/pubgrub-hs. It admittedly looks pretty good, sadly. Good work @andreabedini - the docs look well-fleshed out and the API is tight.

## Show & tell

- [Mischief Game Engine 0.2 Release - Meshes and Materials](https://discourse.haskell.org/t/mischief-game-engine-0-2-release-meshes-and-materials/15273) by Vlad-Daniel Popescu
  > Mischief is a free, open-source, ECS-based, game engine written in Haskell. This release was mainly focused on reworking the material system and adding meshes. Meshes are collections of vertices with optional attributes (such as position or uv) which can be requested by a material when it renders.

- [Teaser: pluggable cabal backends and a Nix backend](https://discourse.haskell.org/t/teaser-pluggable-cabal-backends-and-a-nix-backend/15261) by Adriaan Leijnse
  > As is the trend, @Ericson2314 and I have been doing some LLM-assisted prototyping of Haskell devX improvements. We changed Cabal (`cabal-install`) into a frontend for build systems, making the original behavior just one of many backend options. If all goes well, Cabal’s commands will just keep working as normal with any backend. @simonmar’s Buck2 build system could become one of these (instead of an external command), and we’ve been implementing a Nix-backend as well. Incremental Nix builds for GHC had already been implemented in sandstone, so it was relatively easy to create this backend.

## Call for participation

- [swarm: Long-running REPL computations give no indication that they are doing anything](https://github.com/swarm-game/swarm/issues/2834)
