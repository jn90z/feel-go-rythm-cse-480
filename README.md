# Big Brain Interactive Computer Science Lab

[Open the live Big Brain demo](https://jn90z.github.io/feel-go-rythm-cse-480/)

Big Brain is an interactive computer-science learning environment built around visual, step-by-step demonstrations. The goal is not only to show the final answer, but to let students watch state change over time, compare strategies on identical inputs, and understand *why* an algorithm or system behaves the way it does.

The modern application lives in [`modern/`](modern/). See the [maintainer guide](modern/README.md) for its architecture and the [packaging guide](modern/PACKAGING.md) for publishing and desktop builds.

## What you can explore

The current learning lab includes interactive modules across several domains:

- **Algorithms** — sorting, searching, weighted pathfinding, graph-oriented demonstrations
- **Data structures** — stacks, queues, hashing, trees, BST vs AVL behavior
- **Operating systems** — CPU scheduling, virtual-memory page replacement, concurrency, race conditions and deadlocks
- **Networking** — reliable transport, packet loss, retransmission and sliding-window behavior
- **Programming & compilers** — recursion/call-stack exploration and a Compiler Explorer-style assembly lab

Many newer modules support stepping forward and backward, live metrics, comparisons, curated demonstrations, and explanations tied directly to the visualization.

## Run the web app

Requirements:

- Node.js 22.12 or newer on the Node 22 line, which matches CI. Vite also supports Node 20.19 or later on the Node 20 line.
- npm

```bash
cd modern
npm install
npm run dev
```

Vite will print the local development URL.

On Windows PowerShell, if script execution policy blocks `npm.ps1`, use:

```powershell
npm.cmd run dev
```

## Quality checks

From `modern/`:

```bash
npm test
npm run security:check
npm run build
npm audit --audit-level=high
```

The [web CI workflow](.github/workflows/ci-web.yml) runs all four checks on its configured branches. The [GitHub Pages workflow](.github/workflows/pages.yml) runs tests and the production build on pushes to `master`. It publishes the build to the live demo.

## Desktop build

The project also contains Tauri tooling:

```bash
cd modern
npm install
npm run desktop:dev
```

Install the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) before running desktop commands. The [packaging guide](modern/PACKAGING.md#windows-desktop) covers building and finding Windows installers.

## Project structure

```text
modern/
  src/lab/        Interactive labs, models, tests and module registry
  scripts/        Repository security checks
  src-tauri/      Desktop wrapper
  index.html      Web entry point and browser security policy
```

The preferred architecture for new labs is:

1. Put deterministic simulation/algorithm behavior in a testable model file.
2. Add focused Vitest coverage for the model.
3. Build the visualization as a registered lab module.
4. Render untrusted or editable values through DOM APIs such as `textContent` rather than HTML interpolation.
5. Return cleanup callbacks for timers or global listeners.
6. Keep inputs bounded so a teaching demo cannot accidentally create runaway work.

## Learning-design direction

Big Brain is moving toward a consistent laboratory experience:

- useful default examples before random data
- **Previous / Play / Next** style trace navigation
- explicit visual cues for active, changed and finalized state
- side-by-side comparisons using the same input
- measured results kept separate from general Big-O theory
- concise explanations near the visualization
- challenge/prediction activities after worked examples
- progressive controls so first-time users are not overwhelmed

The long-term goal is a practical interactive CS laboratory that works directly in the browser with no student setup beyond opening the site.

## Security

The browser application intentionally avoids executing arbitrary user code locally. The Compiler Explorer lab sends source to the public Compiler Explorer service for compilation only and does not request execution. Client-visible Vite configuration must never contain secrets.

The project includes a repository security check and a restrictive Content Security Policy. Production hosting should additionally send equivalent or stronger security headers at the HTTP layer.


## Historical graph visualizer

The original CSE-480 visualizer is preserved at the repository root. Serve
the root over local HTTP to open its [entry point](index.html). For example,
run `python3 -m http.server 8000` and visit
`http://localhost:8000/` in a WebGL-capable browser. The entry point loads
vendored browser libraries from [`js/vendor/`](js/vendor/) and app scripts
from [`js/app/`](js/app/) in script order.

[`tests/GraphTestHTML.html`](tests/GraphTestHTML.html) is a historical manual
fixture. Its external scripts use plain HTTP and may be unavailable or
blocked by the browser. The current automated suite runs from `modern/`
with `npm test`.

See [Third-party notices](THIRD_PARTY_NOTICES.md) for provenance and licensing
information recorded in the repository.
