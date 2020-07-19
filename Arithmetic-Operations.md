# Arithmetic Operations

Matrix has all basic arithmetic operators overloaded to perform matrix arithmetic.

```cpp
MatLib::matrix<float, 3, 3> example1 = {{{{0, 1, 2},
                                          {3, 4, 5},
                                          {6, 7, 8}
}}};
MatLib::matrix<float, 3, 3> example2 = {{{{0, 1, 2},
                                          {3, 4, 5},
                                          {6, 7, 8}
}}};
auto result = example * example2;
auto result = example / example2;
auto result = example + example2;
auto result = example - example2;
```

All arithmetic assignment operators (e.g. =+) are implemented also.