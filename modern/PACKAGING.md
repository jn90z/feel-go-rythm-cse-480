# Web and desktop packaging

## GitHub Pages

The [Pages workflow](../.github/workflows/pages.yml) runs on pushes to
`master` and can be dispatched manually for that branch. It uses Node.js 22,
runs tests, and builds with the Pages base path so assets resolve under the
repository URL. It publishes `modern/dist` to the [live demo](https://jn90z.github.io/feel-go-rythm-cse-480/).

The repository’s Pages source is **GitHub Actions**, and the
`github-pages` environment must allow deployments from `master`. If a
release fails, check the build and deploy jobs separately. A branch rejected
by the environment rules can pass the build and still fail to publish.

The separate [web CI workflow](../.github/workflows/ci-web.yml) runs the
repository security check, dependency audit, tests, and build on the
branches specified in that workflow. It uploads `feel-go-rythm-web` as a
build artifact.

## Windows desktop

Install Node.js and the [Tauri prerequisites for Windows](https://v2.tauri.app/start/prerequisites/).
Then run from `modern/`:

```bash
npm install
npm run desktop:dev
npm run desktop:build
```

The [Tauri configuration](src-tauri/tauri.conf.json) starts Vite at
`http://localhost:5173` for development and bundles the output of
`npm run build` for production.

The [Windows workflow](../.github/workflows/build-windows.yml) runs on
`v*` tag pushes or manual dispatch. It runs tests and collects the MSI
and NSIS outputs as the `feel-go-rythm-windows` artifact. Download it from
the successful workflow run. See the [icon asset guide](assets/app-icons/README.md)
when updating the app artwork.
