# Examples for beman.at_most

<!--
SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
-->

List of usage examples for `beman.at_most`.

## Samples

Check basic `beman.at_most` library usages demonstrating safe bounded algorithms vs standard C++20 algorithms:

* local [./latencies.cpp](./latencies.cpp) or [latencies.cpp@Compiler Explorer](https://godbolt.org/z/T3Pv8r5nb) (`beman::at_most::nth_element_at_most`)
* local [./top_scores.cpp](./top_scores.cpp) or [top_scores.cpp@Compiler Explorer](https://godbolt.org/z/cbKT97Kc7) (`beman::at_most::partial_sort_at_most`)

### Local Build and Run

```shell
# build
$ cmake --workflow --preset gcc-release

# run latencies.cpp
$ ./build/gcc-release/examples/beman.at_most.examples.latencies

Target index: 6
  beman: 20 10 50 30 40 60 70 90 80
  std:   20 10 50 30 40 60 70 90 80

Target index: 0
  beman: 10 20 70 30 90 80 40 60 50

Target index: 999999 (Out of bounds)
  beman: 90 20 70 30 10 80 40 60 50


# run top_scores.cpp
$ ./build/gcc-release/examples/beman.at_most.examples.top_scores

Target count: 6
  beman: 9 8 7 6 5 4 1 2 3
  std:   9 8 7 6 5 4 1 2 3

Target count: 999999 (Out of bounds)
  beman: 9 8 7 6 5 4 3 2 1
```
