# Generic Stacks in C++

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Data structures](https://img.shields.io/badge/data_structures-stack-4FD1C5?style=flat-square)

Two interchangeable, template-based stack implementations and a classic application of them.

- **`stack_v_t<T>`**: stack backed by a dynamic vector (`vector_t.h`)
- **`stack_l_t<T>`**: stack backed by a doubly linked list (`dll_t.h`)
- **`parenthesis.cc`**: checks whether `()`, `[]` and `{}` are balanced in an expression

## Build & run

```bash
g++ -g main_stack.cc -o main_stack && ./main_stack
g++ -g parenthesis.cc -o parenthesis
./parenthesis "([4 + 3] * (5 - 1) / 2) + 1"   # balanced
./parenthesis "([4 + 3) * 5 - 1) / 2 + 1"     # not balanced
```

## Context

Lab work for *Algoritmos y Estructuras de Datos* (B.Sc. Computer Engineering, Universidad de La Laguna). Part of the code, including the parentheses checker, comes from the course materials.
# PILAS
