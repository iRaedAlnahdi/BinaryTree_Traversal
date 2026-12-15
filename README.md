# Binary Tree Traversal (C++)

Recursive depth-first traversals of a binary tree, written with templates.

| Traversal | Order |
|---|---|
| Pre-order | root, left, right |
| In-order | left, root, right |
| Post-order | left, right, root |

## Files

- `Node.h`: the `Node<type>` tree node
- `main.cpp`: the three traversals and a demo tree

## Build

Open `Binarytree.sln` in Visual Studio, or:

```bash
g++ -std=c++17 main.cpp -o tree && ./tree
```
