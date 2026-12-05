load("@crates//:defs.bzl", "aliases", "all_crate_deps")
load("@rules_rust//rust:defs.bzl", "rust_binary", "rust_library", "rust_test")
load("@rules_rust_wasm_bindgen//:defs.bzl", "rust_wasm_bindgen")

package(default_visibility = ["//:__subpackages__"])

# The application crate: everything except main.rs.
rust_library(
    name = "app",
    srcs = glob(
        ["src/**/*.rs"],
        exclude = ["src/main.rs"],
    ),
    aliases = aliases(),
    compile_data = glob(["assets/fonts/*.ttf"]) + ["//:LICENSES"],
    crate_root = "src/lib.rs",
    edition = "2024",
    proc_macro_deps = all_crate_deps(proc_macro = True),
    deps = all_crate_deps(normal = True),
)

rust_test(
    name = "app_test",
    size = "small",
    crate = ":app",
)

# One binary target. Built for the host it is the desktop app; behind
# rust_wasm_bindgen's transition it is built for wasm32.
rust_binary(
    name = "app_bin",
    srcs = ["src/main.rs"],
    aliases = aliases(),
    compile_data = ["assets/icon-256.png"],
    edition = "2024",
    proc_macro_deps = all_crate_deps(proc_macro = True),
    deps = [":app"] + all_crate_deps(normal = True),
)

# JS glue plus .wasm for the browser. Output names match sw.js and index.html.
rust_wasm_bindgen(
    name = "wasm",
    out_name = "my_app",
    target = "web",
    wasm_file = ":app_bin",
)

filegroup(
    name = "web_srcs",
    srcs = [
        "assets/favicon.ico",
        "assets/manifest.json",
        "assets/sw.js",
        "index.html",
    ],
)

filegroup(
    name = "web_icons",
    srcs = [
        "assets/icon-1024.png",
        "assets/icon-256.png",
        "assets/icon_ios_touch_192.png",
        "assets/maskable_icon_x512.png",
    ],
)
