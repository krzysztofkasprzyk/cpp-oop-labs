# C++ Labs · Object-Oriented Programming

Short, standalone C++ programs show how the same data model changes as methods and access restrictions are introduced.

**Technology stack** · C++, iostream, cstring, command-line compiler

## How it works

Compare the first and last circle exercises. Initially the caller changes the radius directly. Later it calls a setter, giving the class a single place to manage changes to its internal state.

- [Lab 1](lab-01/) starts with an employee record, including salary, seniority and a method for displaying the data.
- [Lab 2](lab-02/) moves from a [public circle radius](lab-02/2.1.cpp) to [private fields with accessors](lab-02/2.6.cpp).

## Compile one exercise

Each example has its own entry point. From the repository root, try

```bash
g++ -std=c++17 lab-02/2.1.cpp -o circle
./circle
```

The first circle example assigns two radii and exits silently.
