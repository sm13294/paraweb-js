# ParaWeb

[![npm](https://img.shields.io/npm/v/paraweb-js.svg)](https://www.npmjs.com/package/paraweb-js)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

ParaWeb is a TypeScript library of ten parallel programming patterns for Node.js Worker Threads, browser Web Workers, and WebGPU compute shaders. Each pattern exposes three implementation variants (Message Passing, SharedArrayBuffer, GPU) under a single calling convention, so switching between them is a single property access.

**Live demos**: [https://paraweb-js.vercel.app](https://paraweb-js.vercel.app) — interactive per-pattern demos, an all-pattern benchmark dashboard, and an image-convolution case study, running entirely in the browser on MP / Shared / GPU.

## Patterns

| Pattern | Description | Default variant |
|---|---|---|
| `map` | Transform each element | Shared |
| `filter` | Keep elements matching a predicate | Shared |
| `reduce` | Aggregate to a single value (associative operator) | MP |
| `scan` | Inclusive prefix scan (associative operator) | MP |
| `scatter` | Redistribute values by an index array | MP |
| `farm` | Distribute variable-cost tasks across workers | Shared |
| `pipeline` | Sequential stages with intra-stage data parallelism | MP |
| `divideAndConquer` | Recursive problem decomposition | MP |
| `stencil` | Neighborhood computation with overlap regions | MP |
| `mapReduce` | Fused map then reduce | Shared |

## Installation

```bash
npm install paraweb-js
```

The Shared variants require `SharedArrayBuffer`. In Node.js this is available by default. In the browser, the page must be served with cross-origin isolation headers (`Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`).

The GPU variants require WebGPU. In modern browsers (Chrome 113+, Edge 113+, Firefox 121+, Safari 18+) this is built in. In Node.js, install the optional `webgpu` peer dependency (Dawn-based).

## Quick start

Switching between the three variants is a single property access. The call site is otherwise identical.

```ts
import paraweb from "paraweb-js";

const f = (x: number) => Math.sin(x) * Math.cos(x * 0.5);
const input = Array.from({ length: 1_000_000 }, (_, i) => i);

const y1 = await paraweb.mp.map(f, input);      // Worker Threads, postMessage
const y2 = await paraweb.shared.map(f, input);  // SharedArrayBuffer, zero-copy
const y3 = await paraweb.gpu.map(               // WebGPU compute shader
  { wgsl: "sin(x) * cos(x * 0.5)" }, input);
```

The bare `paraweb.<pattern>` entry points select the empirically best variant per pattern (see Section 5 of the paper for the full evaluation):

```ts
const y = await paraweb.map(f, input);  // uses Shared internally
```

## Composition

Patterns return `Promise`s and compose with ordinary JavaScript control flow:

```ts
import paraweb from "paraweb-js";

const denoise  = (x: number) => 0.25 * x + 0.5 * x + 0.25 * x;
const features = (x: number) => Math.tanh(x);
const classify = (x: number) => x > 0.5 ? 1 : 0;

const result = await paraweb.pipeline(
  [denoise, features, classify], pixels, /* threads */ 16);
```

## Public API

```ts
// Data-parallel
paraweb.map(fn, input, threads?);
paraweb.filter(pred, input, threads?);
paraweb.reduce(op, input, identity, threads?);
paraweb.scan(op, input, identity, threads?);
paraweb.scatter(input, indices, default?, conflictFn?, threads?);

// Task-parallel
paraweb.farm(fn, input, threads?);
paraweb.pipeline(stages, input, threads?);
paraweb.divideAndConquer(divideFn, conquerFn, baseFn, input, threads?);

// Specialized
paraweb.stencil(fn, input, window, threads?, edgeOption?);
paraweb.mapReduce(mapFn, reduceOp, input, threads?);
```

Each call returns a `Promise`. `threads` defaults to the number of available CPU cores.

## Resident runtime (1.1)

Interactive clients query the same data many times per second, so version 1.1 adds a resident runtime (`paraweb-js/resident`) that keeps data and workers alive between calls: a `ResidentPool` of persistent workers (Web Workers, worker_threads, or inline) with per-worker priority queues, resident `SharedArrayBuffer` columns, kernels compiled once per worker, and resident forms of Map, Filter, Reduce and MapReduce. The resident forms are chosen by argument type, so existing code keeps working:

```ts
import paraweb from "paraweb-js";
import { ResidentPool } from "paraweb-js/resident";

const pool = new ResidentPool(16);
// { pool, key } in place of the thread count: the input is uploaded once and stays in the workers.
const count = await paraweb.mapReduce(x => (x > 15 ? 1 : 0), (a, b) => a + b, data, { pool, key: "delay" });
```

A kernel object in place of the function runs a range kernel over resident columns (MapReduce: `{ map, combine }`; Filter: a predicate with incremental `FilterState`). `ResidentGPU` keeps columns in GPU buffers, with Float64 values as order-preserving 32-bit key pairs so that range predicates are exact. Tests: `npm run test:resident`. The browser forms of the original patterns are available as `paraweb-js/browser/<name>.js`. [ParaVega](https://github.com/sm13294/paravega), a parallel runtime for Vega, is built on this runtime.

## Constraints

- The user-supplied function passed to a worker must be **self-contained**. Functions are reconstructed inside workers via `new Function()`, which does not preserve the caller's lexical scope. References to external helpers or to captured variables from the enclosing scope will throw at execution time. Inline the helper logic inside the function body, or pass additional data as part of the input array.
- The Shared variants restrict input to numeric arrays (`Float64Array`-compatible) because `SharedArrayBuffer` requires typed-array views.
- The GPU variants accept a WGSL expression string or a built-in operation name instead of a JavaScript function, because the body executes on the device.

## Building from source

```bash
npm install
npm run build
npm run test:functional
```

To run the benchmark suite from the paper:

```bash
npm run test:benchmark
```

## Results

The figures below summarise the performance evaluation reported in the paper, and their numbers follow the published article. The full evaluation is reproducible from this repository: run `npm run test:benchmark` for Node.js results and open the [browser benchmark dashboard](https://paraweb-js.vercel.app) for the in-browser numbers.

**Figure 1: Speedup across all ten patterns (Node.js, CPU variants).** Speedup over a plain-JavaScript sequential baseline on the MacBook Pro (Apple M3 Max), log-scale y-axis, across data sizes (Medium, Large, Extremely Large) and 2 to 16 threads. On Extremely Large inputs at 16 threads, Map, Filter, Reduce, Scan, Scatter, Farm and MapReduce reach 10.3x to 12.5x, Pipeline 8.7x and Stencil 6.9x. Divide-and-Conquer (FFT) stays below 4x because each butterfly stage must finish before the next; its MP variant is below 1x and is not plotted.

![Speedup across all ten patterns](docs/images/fig1-cpu-speedups.png)

**Figure 3: Real-time image convolution case study (3840x2160).** Speedup over each machine's own sequential CPU baseline as the kernel radius grows from 1 to 20, on the MacBook Pro (Apple M3 Max, solid lines) and the HP Z840 (NVIDIA TITAN Xp, dashed lines). At radius 20 the non-separable emboss filter reaches **424.3x** on the MacBook Pro GPU (73 ms against 31.2 s sequential) and 188.1x on the HP Z840 GPU, against 11.2x and 6.4x on 16 CPU threads.

![Image convolution case study](docs/images/fig3-casestudy.png)

## Citing

If you use ParaWeb in academic work, please cite the article ([open access](https://doi.org/10.1007/s10766-026-00836-4)):

> Memeti, S.: ParaWeb: Parallel Programming Patterns for Web Development. *International Journal of Parallel Programming* **55**(1), 5 (2026). https://doi.org/10.1007/s10766-026-00836-4

```bibtex
@article{Memeti2026,
  author  = {Memeti, Suejb},
  title   = {{ParaWeb}: Parallel Programming Patterns for Web Development},
  journal = {International Journal of Parallel Programming},
  year    = {2026},
  volume  = {55},
  number  = {1},
  pages   = {5},
  doi     = {10.1007/s10766-026-00836-4},
  url     = {https://doi.org/10.1007/s10766-026-00836-4}
}
```

GitHub's "Cite this repository" button (from [CITATION.cff](CITATION.cff)) gives the same reference in APA and BibTeX.

## License

[MIT](LICENSE) © Suejb Memeti
