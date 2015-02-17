Chris takes us through part 4 of the Uniprocessor Garbage Collection paper.

### Random notes from Leo

- The [D language garbage collector](http://dlang.org/garbage.html) sounds ... odd.
- Unfortunately, can't find the source for the original ML collector (closest mention I found is in [this paper](http://www.smlnj.org/compiler-notes/93-tr-reppy.ps) which discusses a replacement and briefly mentions the original in sections 2.3 and 2.4)

### Resources for building your own Garbage Collector

- Slides from [Papers we Love](https://speakerdeck.com/csaunders/teaching-garbage-collection)
- [`plai/collector` documentation](http://docs.racket-lang.org/plai/collector.html)
- [A good `plai/collector` implementation](https://github.com/plt/racket/blob/84de4fd8e3a60254a7653fa90c80e9c4ec2bdca8/pkgs/plai/tests/gc/good-collectors/good-collector.rkt)
- [Simple Mark and Sweep collector](https://github.com/csaunders/rkt_collectors/blob/f55f54640c17cf7e16a47a43095811f58ef13fab/my_simple_collector.rkt) implemented by Chris ([tests](https://github.com/csaunders/rkt_collectors/blob/f55f54640c17cf7e16a47a43095811f58ef13fab/my_simple_collector_tests.rkt)).
- [Blog post explaining](http://learningtolearn.sndrs.ca/blog/2015-02-11-garbage-collector-notes-plus-pwl-content/) the various functions in the aforementioned Mark and Sweep Collector