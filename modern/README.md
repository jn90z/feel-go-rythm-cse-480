# Feel-go-Rythm 2.0

Big Brain is the TypeScript/Vite learning lab and Babylon.js graph workspace
published on GitHub Pages. See the [project README](../README.md#run-the-web-app)
for Node.js requirements and local setup, and the [packaging guide](PACKAGING.md)
for releases.

## Architecture

| Path | Responsibility |
| --- | --- |
| [`index.html`](index.html) | Catalog and graph shells, module entry points, and browser content security policy |
| [`src/lab/learningLab.ts`](src/lab/learningLab.ts) | Catalog navigation, original lab renderers, and lazy graph initialization |
| [`src/lab/moduleRegistry.ts`](src/lab/moduleRegistry.ts) and [`moduleRegistryBridge.ts`](src/lab/moduleRegistryBridge.ts) | Module registration, searchable cards, rendering, and cleanup |
| [`src/lab/`](src/lab/) | Module renderers, deterministic models, and model tests |
| [`src/graph/`](src/graph/) and [`src/algorithms/`](src/algorithms/) | Undirected weighted graph and algorithm playback traces |
| [`src/main.ts`](src/main.ts) and [`src/visualization/GraphScene.ts`](src/visualization/GraphScene.ts) | Graph editor controls and the Babylon.js scene |
| [`src/mobile.ts`](src/mobile.ts) and [`src/styles.css`](src/styles.css) | Touch controls and responsive layout |
| [`tests/`](tests/) | Graph and algorithm unit tests |
| [`src-tauri/`](src-tauri/) | Desktop wrapper and frontend build configuration |

The graph model is independent of Babylon.js. Algorithms produce playback
frames from graph data. The editor applies those frames to the 3D scene.
The graph workspace includes BFS, DFS, Dijkstra, A*, Bellman–Ford, Prim, and
Kruskal. Graph A* uses scene distance as its heuristic. Its shortest-path
guarantee depends on that heuristic matching the edge-cost model. With
arbitrary non-negative edge weights, use Dijkstra as a reference.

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
