This page for documentation Project1: Signal::multi

# Review

There's three versions of my implementation.
- [master](https://github.com/MaybeS/ITE4065) version; [wiki](Project1)
- [multi](https://github.com/MaybeS/ITE4065/tree/multi) thread version; [wiki](project1-multi-)
- [single](https://github.com/MaybeS/ITE4065/tree/single) thread version; [wiki](project1-single-)


## Features 

## How it works?

First of all, main idea is [aho-corasick algorithm](https://en.wikipedia.org/wiki/Aho%E2%80%93Corasick_algorithm). But my implementation is little bit different. Check from below. And process using multi thread with new thread pool.

### Aho-corasick Algorithm

**It's duplicated in [Project1::master Wiki](Project1)**

This for find matching patterns in various patterns from query. There is [KMP Algorithm](https://en.wikipedia.org/wiki/Knuth%E2%80%93Morris%E2%80%93Pratt_algorithm) for find matching single pattern from query. But it takes `O(m + zn)` in set of patterns (`m` as total length of patterns, `z` as count of patterns and `n` as size of query). Aho-corasick can solve this problem in `O(m + n + k)` (`k` as number of patterns in query).

There is three major parts in Aho-corasick Algorithm.

- Construct [Trie](https://en.wikipedia.org/wiki/Trie) for patterns.
    - Trace trie nodes and create node if there are no matches.
- Make `Failure Link` and `Output Link`
    - `Failure Link` for prevent looking back from the beginning.
    - `Output Link`  ensure that works correctly even when sub string exists.
- Find matching
    - Follow the trie nodes, find the pattern if there is an output link.

### My Implementation

Redesign for performance.

**Design Principles**: Reusable, readability and meaningful code, using high level features. (e.g. `auto`, `lambda`)

- [x] Redesign well organized structure
      - [x] [Aho-corasick automata](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L55)
      - [x] Define `Final`, `Normal` and `Init` [states](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L26)
      - [x] [Tracer](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L63) for trace requested query from map (*It's like a awesome* `iterator`)
      - [x] Change `Trie` structure to 2d array (`maximum state size` × `char size(a-z)`)
      - [x] [Operator](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L330) for solve assignment
- [x] Design efficient add / deletion algorithm
      - [x] [O(n) addition](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L294)
      - [x] [O(n) (or similar) deletion](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L148)
- [x] Multi thread Implementation
      - [x] new [Thread pool](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/pool.h#L70)
      - [x] High compatibility with lambda with support C++14 standard
      - [x] Resolve race condition
      - [x] Minimize shared memory
      - [x] Implement thread safe [queue](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/pool.h#L18)

**Process**

1. Make 2d array for Aho-corasick accept automata.
   1. `0` is `Init State`, under `0` is `Final State`, over `0` is `Normal State` (access like [this](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L195))
   2. From `Init State`, trace char of pattern and make node (see [Map::_insert](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L294))
2. Process add / deletion.
   1. There is `O(n)` [addition](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L294) / [deletion](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L271). (*much faster than `master` implementation*)
   2. Processing addition / deletion causes automata instability.
   3. In addition, [next](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L244) return free state for new node and does not affect anything else, so stable.
   4. In deletion, [pop](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L271) erase state only dependent on specific pattern.
3. Thread pool separate tasks to thread
   1. Divide as the number of worker in pool
   2. Each worker find match for input query(each work has [different query](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L366))
   3. Worker return found match to [own queue](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L362)
   4. [Merge](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L376) all of queues after pool is empty
4. Find match.
   1. [Map::begin](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L121) return new [Tracer](https://github.com/MaybeS/ITE4065/blob/multi/project1/include/ahocorasick.h#L63) accept input query.
   2. Find the `Final State` by increasing the Tracer until `Out State`


### Classes

#### Map as Aho-corasick Automata



#### Map::Tracer as iterator for automata



#### Operator as problem solver



#### Thread::Pool



#### Thread::Safe::queue


## Waiting contributes!
​you can comments and make merge requests to fix my codes. :smile: 
