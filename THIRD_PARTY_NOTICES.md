# Third-party notices and asset provenance

The historical visualizer ships copies of browser libraries in [`js/vendor/`](js/vendor/).
The entries below record notices and version information visible in the
tracked copies. Preserve upstream notices when updating these files.

| Component | Recorded provenance |
| --- | --- |
| jQuery 2.1.1 | The [script header](js/vendor/jquery-2.1.1.min.js) credits the jQuery Foundation and points to [upstream license information](https://jquery.org/license/). |
| Semantic UI 0.19.3 | The [script header](js/vendor/semantic.min.js) credits the 2014 contributors and identifies the MIT license. |
| jQuery Lined Textarea | The [script header](js/vendor/jquery-linedtextarea.js) credits Alan Williamson and identifies the MIT license. |
| Babylon.js 1.13 and 1.14 | The versions are identified by the [vendored filenames](js/vendor/). The exact upstream release notices should be confirmed before replacing or redistributing those copies. |
| Hand.js 1.3.8 | The version is identified by the [vendored filename](js/vendor/hand.minified-1.3.8.js). Confirm the upstream notice for this copy before redistribution. |

The modern app declares its npm dependencies in [`modern/package.json`](modern/package.json)
and desktop Rust dependencies in [`modern/src-tauri/Cargo.toml`](modern/src-tauri/Cargo.toml).
Refer to the licenses shipped with the resolved dependencies.

The original sources and redistribution terms for the legacy [fonts](fonts/),
[images](images/), and [textures](textures/) are unverified. The [desktop icon
source](modern/assets/app-icons/source.png) came from a supplied icon pack.
Its redistribution terms are also unverified.

A project-wide license has not been recorded in this repository. The
third-party notices above apply to their respective components.
