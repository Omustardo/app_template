load("@rules_pkg//pkg:mappings.bzl", "pkg_files", "strip_prefix")
load("@rules_pkg//pkg:tar.bzl", "pkg_tar")

# Templates are copied, never depended on.
package(default_visibility = ["//visibility:private"])

exports_files(["LICENSES"])

# Desktop binary: bazel run //:desktop
alias(
    name = "desktop",
    actual = "//app:app_bin",
)

# Everything a static web server needs, at the layout index.html expects.
pkg_files(
    name = "web_root_files",
    srcs = [
        "//app:wasm",
        "//app:web_srcs",
    ],
    strip_prefix = strip_prefix.files_only(),
)

pkg_files(
    name = "web_icon_files",
    srcs = ["//app:web_icons"],
    prefix = "assets",
    strip_prefix = strip_prefix.files_only(),
)

pkg_tar(
    name = "web_dist",
    srcs = [
        ":web_icon_files",
        ":web_root_files",
    ],
    mode = "0644",
)
