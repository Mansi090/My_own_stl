# Custom STL containers in C++

`vector`, `map`, `set` and `stack` rebuilt from scratch in C++, to understand how the standard library works inside. `map` and `set` sit on a hand-written Red-Black Tree.

[Project page](https://mansi090.github.io/My_own_stl/)

## What's inside

| File | What it does |
|---|---|
| [`vector.hpp`](./vector.hpp) | Dynamic array that manages its own memory through an allocator |
| [`RB_Tree.hpp`](./RB_Tree.hpp) | Self-balancing Red-Black Tree: insert, delete and rotations |
| [`map.hpp`](./map.hpp) | Sorted key-value container built on the tree |
| [`set.hpp`](./set.hpp) | Sorted unique values built on the tree |
| [`stack.hpp`](./stack.hpp) | Stack adapter that uses the custom `vector` by default |
| [`RB_iterator.hpp`](./RB_iterator.hpp), [`random_access_iterator.hpp`](./random_access_iterator.hpp), [`reverse_iterator.hpp`](./reverse_iterator.hpp) | Iterators for the tree and the vector |
| [`pair.hpp`](./pair.hpp), [`enable_if.hpp`](./enable_if.hpp), [`is_integral.hpp`](./is_integral.hpp), [`iterator_traits.hpp`](./iterator_traits.hpp) | The helper types and traits the containers need |

Everything lives in the `ft` namespace, so it can be used next to `std`.

## Use it

The library is header-only:

```cpp
#include <iostream>
#include "map.hpp"

int main() {
    ft::map<int, char> letters;
    letters.insert(ft::make_pair(2, 'b'));
    letters.insert(ft::make_pair(1, 'a'));

    for (ft::map<int, char>::iterator it = letters.begin(); it != letters.end(); ++it)
        std::cout << it->first << " => " << it->second << "\n";
}
```

## Run the demo

```bash
c++ -std=c++11 *.cpp -o ft_containers
./ft_containers
```

It runs the same operations on `ft::vector`, `ft::map` and `ft::set` and on their `std` versions, then prints both results and timings side by side. You compare the output by eye: the "OK" lines are printed every time and are not automatic checks. The timings cover very small inputs, so they are not a real benchmark. `stack` is not covered by the demo.
