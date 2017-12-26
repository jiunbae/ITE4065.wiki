namespace `util` implementation

## Classes
- [Random](#Random)


### Random

Beautiful random generater with uniform distribution.

**methods**
- `size_t next()`
    return random templated value.
- `auto next<size_t n>()`
    return n random values as tuple, with C++17 easily get values as `auto [i, j, k] = .next<3>();`