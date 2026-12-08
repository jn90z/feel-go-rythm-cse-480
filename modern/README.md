# Feel-go-Rythm 2.0

Modern rewrite of the original 2014 CSE-480 graph algorithm visualizer.

The legacy application remains untouched at the repository root. This folder is the new TypeScript/Babylon.js implementation.

## Current milestone

- Vite + TypeScript project
- Babylon.js 3D scene
- Stable UUID-based graph model
- Interactive vertex/edge selection
- Drag-to-move vertices with live edge geometry
- Visible vertex labels in the 3D scene
- Weighted edges with visible weight labels
- Editable edge weights
- Safe vertex/edge deletion
- BFS playback
- DFS playback
- Dijkstra playback
- Play / pause / previous / next controls
- Adjustable playback speed
- Live queue, stack, or open-set display
- Dijkstra tentative-distance display
- Vertex states: default, frontier, active, visited
- Synchronized pseudocode highlighting
- Responsive editor shell

## Run locally

```bash
cd modern
npm install
npm run dev
```

For a production build:

```bash
npm run build
```

## Architecture

```text
src/
├── algorithms/
│   ├── AlgorithmStep.ts
│   ├── bfs.ts
│   ├── dfs.ts
│   └── dijkstra.ts
├── graph/
│   └── Graph.ts
├── visualization/
│   └── GraphScene.ts
├── main.ts
└── styles.css
```

The graph model has no Babylon.js dependencies. Algorithms operate only against graph data and emit playback frames. The renderer consumes those frames to update the 3D scene.

## Recommended next milestone

- Graph save/load and JSON import/export
- Automated tests for graph operations and algorithms
- Better edge-creation UX with persistent two-vertex highlighting
- Directed graph mode and arrowheads
- Destination selection and shortest-path highlighting for Dijkstra
- Optional A* pathfinding

## Maintain the learning lab

Register new modules through `src/lab/moduleRegistry.ts` so they participate in
catalog search, topic filtering, navigation, and error handling. A renderer
that starts playback or attaches a listener outside its host should return a
cleanup function. The catalog invokes it when the user leaves the module.
Document the lifecycle and algorithm assumptions that a reader cannot infer
from the code.

The catalog is the initial view. The graph workspace initializes when a user
opens Graphs or selects Back to Graph. Keep the shared styles available to
both views. Preserve the logical shape of interactive grids at narrow widths,
and put intrinsically wide content, such as a metrics table, in its own
scroll container.

Before publishing, run `npm run security:check`, `npm test`, and
`npm run build`. At a narrow viewport, check the catalog, open the changed
modules, and return to the catalog. Check that playback stops when leaving a
lab and that the page does not scroll sideways. The Pages workflow deploys
the production build from `master`.
