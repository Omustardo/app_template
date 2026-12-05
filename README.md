# egui template

A starting point for writing an application that runs natively on desktop and in the browser using WASM.

I extracted this from a larger project I've been working on since I wanted an
easier starting point when working on smaller projects. I made it a template
rather than a library so it's a starting point to modify, rather than
something to build on top of.

See it live: https://www.omustardo.com/share/app_template/

## What you get

* UI made with http://egui.rs. Support for resizeable and movable panels
* Saving and loading of state, on both desktop and web. Export and import from clipboard is also supported
* Saving and loading of UI layout
* `bazel run` targets for desktop and a static-site tarball for wasm; `cargo build` works too
* Menu bar
* A tick-based update system, intended for making games
* A logging library

The code is meant to be modifiable, so any of these should be straightforward to remove if they aren't needed for your project.

## Build and run

Everything goes through Bazel. Cargo files are kept so crate_universe can
resolve dependency versions, and so `cargo build` and `cargo run` work for
anyone who prefers them.

### Native

```shell
bazel run //:desktop
```

### Web

```shell
bazel build //:web_dist
# A static site: index.html, my_app.js, my_app_bg.wasm, sw.js, manifest.json,
# favicon.ico and assets/. Serve the extracted tarball with any HTTP server:
mkdir -p /tmp/site && tar -xf bazel-bin/web_dist.tar -C /tmp/site
python3 -m http.server --directory /tmp/site 8000
# then open http://localhost:8000/index.html#dev   ("#dev" disables the service worker cache)
```

The WASM build is the same `app_bin` target compiled for `wasm32-unknown-unknown`
behind `rust_wasm_bindgen`, which also emits the JS glue. There is no trunk and
no Node.

### Tests, format, lint

```shell
bazel test //...
```

### Dependencies

Add a crate to `[workspace.dependencies]` in the workspace `Cargo.toml`,
reference it with `workspace = true` from `app/Cargo.toml`, then refresh the
lockfile and Bazel's view of it:

```shell
cargo update -w                       # or `cargo update -p <crate>`
CARGO_BAZEL_REPIN=1 bazel sync --only=crates
```

A crate that needs a patch to build under Bazel gets one applied by a
`crate.annotation` in MODULE.bazel, which names where the patch lives.
`khronos_api` is the first example.
