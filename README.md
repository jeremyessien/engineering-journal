# Engineering Journal

One project a week, built by hand and shipped in public.

I've spent years shipping Flutter apps and products. This journal is about the layer underneath: memory, processes, networks, storage, runtimes, and the systems we now build around LLMs. Each week I build one thing from first principles, in whatever language suits it best, and write down what I learned.

I write every line myself. AI is a teacher here, not a ghostwriter.

## Roadmap

| Block | Weeks | Language | Focus |
|---|---|---|---|
| 1. How a computer runs code | 1–5 | C | Memory, processes, system calls, sockets |
| 2. Backends and concurrency | 6–10 | Go | Concurrency, distributed systems, SQL and Postgres |
| 3. Storage internals | 11–14 | Go | Building a key-value store from a log up |
| 4. AI systems engineering | 15–18 | Python, TypeScript | Agent loops, vector search, evaluations |
| 5. Runtimes | 19–22 | TypeScript and more | Event loop, interpreters |
| 6. One layer under mobile | 23–26 | Swift, Dart | ARC, actors, layout, rendering |

The last week of a block is a design doc week: no code, just a written proposal with trade-offs.

## Progress

| Week | Project | Language | Concept | Status |
|---|---|---|---|---|
| 01 | Memory allocator | C | Heap, `sbrk`/`mmap`, free lists, fragmentation | Up next |
| 02 | Unix shell | C | `fork`, `exec`, pipes, file descriptors | |
| 03 | HTTP server on raw sockets | C | TCP, the socket API, HTTP/1.1 parsing | |
| 04 | Mini Redis | C | Event loop, `poll`, protocol design | |
| 05 | Design doc | — | Trade-offs, written proposals | |
| 06 | Worker pool and rate limiter | Go | Goroutines, channels, backpressure | |
| 07 | Gossip Glomers, part 1 | Go | Distributed-systems basics | |
| 08 | Gossip Glomers, part 2 | Go | Consistency and fault tolerance | |
| 09 | Postgres-backed service | Go, SQL | Indexes, `EXPLAIN`, transactions, isolation | |
| 10 | Design doc | — | | |
| 11 | KV store: append-only log | Go | Durability, `fsync` | |
| 12 | KV store: index | Go | Hash index, B-tree vs LSM | |
| 13 | KV store: crash recovery | Go | Write-ahead log, checksums | |
| 14 | KV store: compaction | Go | Segment merging, trade-offs | |
| 15 | Agent loop, no frameworks | Python | Tool calling, control flow | |
| 16 | Vector search from scratch | Python | Embeddings, cosine similarity, indexing | |
| 17 | Evaluation harness | TypeScript | Measuring non-deterministic systems | |
| 18 | Design doc | — | | |
| 19 | The event loop, for real | TypeScript | Tasks, microtasks, libuv | |
| 20 | Tokenizer and parser | TBD | Lexing, grammars, ASTs | |
| 21 | Tree-walking interpreter | TBD | Evaluation, environments, scope | |
| 22 | Design doc | — | | |
| 23 | Native iOS app | Swift | ARC, value vs reference types | |
| 24 | Swift concurrency | Swift | Actors, async/await, data races | |
| 25 | Tiny layout engine | Dart | Constraints, layout, painting | |
| 26 | How Flutter renders a frame | Dart | The rendering pipeline, Impeller | |

## Layout

```
weeks/NN-project-name/   code and write-up for that week
notes/                   short explainers on single concepts
```

Every week's README answers the same questions: what I built, what I learned, what surprised me, and what I'd do differently.

## How a week runs

1. An issue opens the week, with the goal, the concepts and a definition of done.
2. The work happens on a branch, in small commits.
3. A pull request closes the issue, and its description says what changed and why.
