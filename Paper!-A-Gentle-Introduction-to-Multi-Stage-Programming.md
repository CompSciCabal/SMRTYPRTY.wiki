http://www.cs.rice.edu/~taha/publications/journal/dspg04a.pdf

This is a practical paper, and it will help to follow along in MetaOCaml.  You will need to first install OCaml and its package manager, `opam` (see instructions below).  You can then run `metaocaml` and the examples in the paper should work as shown.

```
$ metaocaml
BER MetaOCaml toplevel, version N 101
        OCaml version 4.01.0

# let a = 1+2;;
val a : int = 3
# let a = .<1+2>.;;
val a : int code = .<1 + 2>.
```

## Installing MetaOCaml on Debian/Ubuntu

See [OCaml installation instructions here](https://ocaml.org/docs/install.html#Debian) and [MetaOCaml installation instructions here](http://okmij.org/ftp/ML/MetaOCaml.html) or just:

```sh
apt-get install ocaml
opam switch 4.01.0+BER
opam init  # yes, you do want to update files
eval `opam config env`
opam switch 4.01.0+BER  # this will take 78.3 times the age of the universe
eval `opam config env`  # dann had to do this again after opam switch
```

## Installing MetaOCaml on Mac with Homebrew

See [OCaml installation instructions here](https://ocaml.org/docs/install.html#MacOSX) and [MetaOCaml installation instructions here](http://okmij.org/ftp/ML/MetaOCaml.html) or just:

```sh
brew install ocaml
brew install opam
opam init  # yes, you do want to update files
eval `opam config env`
opam switch 4.01.0+BER  # this will take 78.3 times the age of the universe
eval `opam config env`  # i had to do this again after opam switch
```

## Installing MetaOCaml on gNewSense in a Faraday cage with a 60ft air gap and only a 5V battery in place of a keyboard

Haha, you're on your own.