This wiki describes the model used in the formal verification of the AP-IP protocol described in the article [...]

* I is a set of [intersections](https://github.com/espositomarco/STIP-model-checking/wiki/Intersection-Model), each one identified with an integer number from 0 to i (i >= 1).
* A **road segment** is the part of a road which leads to or leaves an intersection. It is identified by two values:
1. __i__, the identifier of the intersection,
2. __C__, the cardinal point (N, S, E or W).
