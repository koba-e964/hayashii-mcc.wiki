# Hayashii MinCaml Compiler (hmcc)

## Overview

Hayashii MinCaml Compiler (hmcc) is a compiler of [MinCaml](http://esumii.github.io/min-caml/) written in Haskell. The name *Hayashii* is named after a co-worker of mine in [Department of Information Science, School of Science](http://www.is.s.u-tokyo.ac.jp/english/).

## Internal Representation
Hmcc uses SSA form as internal representation. This is defined in `SSA.hs`.

## How to run
```
cabal install --only-dependencies
cabal build
cabal run
```
