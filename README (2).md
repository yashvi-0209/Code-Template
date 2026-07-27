# Competitive Programming Java Toolkit

A single-file (`Main.java`) library of ready-to-use utility classes for competitive programming: fast I/O, math, data structures, graphs, and generators. Every method logs its inputs/outputs via `DBG` when `DEBUG = true`, so you get free tracing during local testing — flip `DEBUG` to `false` before submitting to avoid TLE from stderr writes.

## Setup

Toggle debug logging at the top of the file:

```java
public static final boolean DEBUG = true;  // set false for submission
```

All classes are static nested classes inside `Main`, so call them as `ClassName.method(...)` (or `new ClassName(...)` for stateful ones) directly from `main`.

---

## `IO` — Fast Input Reader

Buffered, tokenized stdin reader.

| Method | Description |
|---|---|
| `IO.next()` | Read next whitespace-separated token |
| `IO.i()` / `IO.l()` | Read next `int` / `long` |
| `IO.line()` | Read a full raw line |
| `IO.iArr(n)` / `IO.lArr(n)` / `IO.sArr(n)` | Read `n` ints / longs / strings |

```java
int n = IO.i();
int[] arr = IO.iArr(n);
```

## `Mod` — Modular Arithmetic

Fixed at `MOD = 1_000_000_007L`.

| Method | Description |
|---|---|
| `Mod.add/sub/mul(a, b)` | Modular +, −, × |
| `Mod.inv(a)` | Modular inverse (Fermat's little theorem) |
| `Mod.div(a, b)` | Modular division |

## `Mth` — Number Theory

| Method | Description |
|---|---|
| `Mth.gcd(a, b)` / `Mth.lcm(a, b)` | GCD / LCM |
| `Mth.pow(base, exp, mod)` | Fast modular exponentiation |
| `Mth.prime(n)` | O(√n) primality test |
| `Mth.sieve(n)` | Sieve of Eratosthenes → `boolean[]` up to `n` |

## `Arr` — Binary Search & Prefix/Suffix

| Method | Description |
|---|---|
| `Arr.lb(a, x)` / `Arr.ub(a, x)` | Lower / upper bound index |
| `Arr.pSum(a)` / `Arr.sSum(a)` | Prefix / suffix sums |
| `Arr.pMin/sMin/pMax/sMax(a)` | Prefix / suffix min & max |
| `Arr.pGcd(a)` / `Arr.sGcd(a)` | Prefix / suffix GCD |

## `Bit` — Bitmask Utilities

| Method | Description |
|---|---|
| `Bit.cnt(m)` | Popcount |
| `Bit.has/set/clear/toggle(m, k)` | Bit k operations |
| `Bit.low(m)` | Isolate lowest set bit |
| `Bit.dropLow(m)` | Remove lowest set bit |
| `Bit.isPow2(m)` | Power-of-two check |
| `Bit.submasks(m)` | All submasks of `m` (includes `m` and `0`) |
| `Bit.combos(k, n)` | All `k`-bit masks within `n` bits (Gosper's Hack) |
| `Bit.str(m, width)` | Zero-padded binary string |

```java
long mask = 0b1011;
for (long sub : Bit.submasks(mask)) { /* process submask */ }
for (long combo : Bit.combos(3, 10)) { /* all 3-of-10 bit masks */ }
```

## `Stk` — Monotonic Stack

| Method | Description |
|---|---|
| `Stk.nge(a)` | Next Greater Element — values |
| `Stk.ngei(a)` | Next Greater Element — indices |

## `Grd` — Grid Traversal

4-directional traversal over a `char[][]` grid where `'#'` is a blocked cell.

| Method | Description |
|---|---|
| `Grd.ok(r, c, R, C)` | Bounds check |
| `Grd.dfs(r, c, grid, visited)` | Recursive DFS |
| `Grd.bfs(r, c, grid, visited)` | Iterative BFS |

## `DSU` — Disjoint Set Union

Union by size with path compression.

```java
DSU dsu = new DSU(n);
dsu.union(a, b);
boolean connected = dsu.same(a, b);
```

## `ST` — Segment Tree (Range Sum)

Point update, range sum query.

```java
ST st = new ST(longArray);
st.upd(idx, newVal);
long sum = st.q(l, r);
```

## `Fen` — Fenwick Tree / BIT (Range Sum)

Lighter alternative to `ST` when you only need prefix/range sums. **1-indexed.**

```java
Fen fen = new Fen(n);
fen.add(idx, delta);       // point update
long s = fen.range(l, r);  // inclusive range sum
```

## `Graph` — Adjacency-List Graph

Weighted, directed or undirected. Edge weight defaults to `1` if omitted.

| Method | Description |
|---|---|
| `new Graph(n, directed)` | Construct with `n` nodes |
| `g.edge(u, v[, w])` | Add an edge |
| `g.bfs(src)` | Hop-distances from `src` (unweighted) |
| `g.dfs(src)` | DFS visit order from `src` |
| `g.dijkstra(src)` | Shortest weighted distances (non-negative weights) |
| `g.topoSort()` | Kahn's algorithm; empty list if a cycle exists |
| `g.hasCycle()` | Cycle detection (directed) |
| `g.components()` | Connected component count (undirected) |

```java
Graph g = new Graph(n, false);
g.edge(0, 1, 5);
long[] dist = g.dijkstra(0);
```

## `Tree` — Binary-Lifting LCA

O(log n) LCA and distance queries after an O(n log n) build.

```java
List<List<Integer>> adj = ...; // tree adjacency list
Tree tree = new Tree(n, /*root=*/0, adj);
int ancestor = tree.lca(u, v);
int distance = tree.dist(u, v);
```

## `Trie` — Prefix Tree

| Method | Description |
|---|---|
| `t.insert(word)` | Insert a word |
| `t.search(word)` | Exact match check |
| `t.startsWith(prefix)` | Prefix existence check |
| `t.countPrefix(prefix)` | Count of inserted words sharing a prefix |

## `Gen` — Test Case Generator

For local stress-testing.

| Method | Description |
|---|---|
| `Gen.i(min, max)` / `Gen.l(min, max)` | Random int / long in range |
| `Gen.iArr(size, min, max)` | Random int array |
| `Gen.edgeArr(size)` | Array of edge-case values (`0, 1, -1, MAX, MIN`) |
| `Gen.str(len)` | Random lowercase string |

## `DBG` — Debug Logging

Writes to stderr, gated by `DEBUG`. Auto-formats arrays.

| Method | Description |
|---|---|
| `DBG.log(label, val)` | Log a labeled value |
| `DBG.grid(label, grid)` | Pretty-print a `char[][]` grid |
| `DBG.msg(info)` | Log a milestone message |

---

## Notes

- All structures are 0-indexed unless stated otherwise (`Fen` is 1-indexed).
- `Graph.dijkstra` assumes non-negative edge weights; use Bellman-Ford separately if negatives are possible.
- `Tree` expects a connected, acyclic adjacency list (a tree) — passing a graph with cycles will produce undefined behavior.
- Remember to set `DEBUG = false` before submitting to a judge; stderr logging on every operation will slow you down.
