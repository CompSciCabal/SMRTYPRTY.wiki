Prelude:

Discussed FBP, 2D and higher CA, future logistics, TDD, pair programming, DB optimizations. 

- Minor flow-based example at figure 2.7
    - Dann: What's the downside of this approach?
        - Some minor performance penalties for doing it naively, there doesn't seem to be one.
        - Granted we might be biased in a similar way (functional and/or flow-based programmers all; maybe primarily imperative programmers would see weaknesses we don't?)
- Deep tangent to floating point precision, the IEEE floating point standard and treatment of NaN
- More giant tangents
    - Trees, Tries (and their pronunciation)
        - Thorny because you're always talking about trees when you're talking about tries, so we don't think they should be pronounced the same way. The two accepted pronunciations are "tree" and "try" (we've decided to go with "try" internally to the group) [I thought the conclusion was "try tree", with mandatory finger bunnies].
    - Zippers (not [these](https://en.wikipedia.org/wiki/Zipper), [these](https://en.wikipedia.org/wiki/Zipper_%28data_structure%29))
- Confusion about the [Racket definition of `foldl`](http://stackoverflow.com/questions/8778492/why-is-foldl-defined-in-a-strange-way-in-racket)
    - Different results are found between
          - Haskell `foldl'`
          - Rackets' `foldl`
          - The `foldl` defined in SICP
[I think Haskell and SICP agree, yes? Racket is the only oddball I've seen so far.]