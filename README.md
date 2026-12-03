# Akilan J — Portfolio

My personal portfolio: a single hand-written `index.html` with no build step.

## What's on it

- **Live 3D HNSW index** (Three.js): drag to rotate, click to drop a query, and watch a greedy search go down the layers.
- **Raft playground**: crash and restart nodes of a three-node cluster and watch leader election and quorum commits.
- **Working terminal**: try `help`, `projects`, `open kvstore`. Press `/` anywhere to jump to it.
- Project cards with 3D tilt and filters, a custom cursor and scroll-driven reveals.

## Run locally

```bash
python3 -m http.server 4510
```

Then open http://localhost:4510. Three.js and the fonts load from a CDN.
