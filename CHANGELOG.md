# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0).

## [Unreleased] - ReleaseDate

## [0.4.5] - 23.12.2026

### Bug Fixes

- Fix panic when parsing a standard table header without a key.

## [0.4.4] - 23.11.2026

### Bug Fixes

- Enforce a maximum nesting depth (240) in the parser; deeper documents now yield `TOMLDecodeError` instead of a stack overflow (`SIGSEGV`).
  ([#332][gh-pull-332] by [@chirizxc][gh-chirizxc], reported by [@tomerblum][gh-tomerblum] via email)

## [0.4.3] - 18.10.2026

### Added

- Support the final Python 3.15 release.

### Misc

- Skip CI jobs (`tests`, `lints`, wheels build) via `skip:` PR labels.

## [0.4.2] - 17.09.2026

### Added

- Add an online [playground](https://lava-sh.github.io/toml-rs-online).

### Performance improvements

- Optimize `toml_rs.loads()`.

## [0.4.1] - 23.08.2026

### Bug Fixes

- Raise `TOMLEncodeError` instead of returning an empty string when serializing a non-mapping object.
  ([#274][gh-pull-274] by [@chirizxc][gh-chirizxc], reported in [#270][gh-issue-270] by
  [@dimbleby][gh-dimbleby])

## [0.4.0] - 15.08.2026

### Breaking Changes

- Change default [TOML][site-toml] version from `1.0.0` to `1.1.0`. Functions that do not explicitly specify
  `toml_version` now parse and emit [TOML][site-toml] `1.1.0` by default.

- Drop support for Python 3.10. ([#245][gh-pull-245] by [@chirizxc][gh-chirizxc])

### Bug Fixes

- Fix incorrect benchmark `.svg` link. (by [@chirizxc][gh-chirizxc])

### Misc

- Bump [pyodide][gh-pyodide] (`314.0.2` -> `314.0.4`).
- Bump [pyo3][gh-pyo3] (`=0.29.0` -> `=0.29.2`).
- Bump [memchr][gh-memchr] (`=2.8.2` -> `=2.8.3`).
- Bump [toml-test][gh-toml-test] (`229ce2e7` -> `9eef1b95`).
- Drop [snmalloc-rs][gh-snmalloc-rs].

## [0.3.16] - 07.07.2026

### Bug Fixes

- Fix `macOS` subprocess failures after import by disabling mimalloc's malloc override. ([#231][gh-pull-231]
  by [@chirizxc][gh-chirizxc], reported in [#229][gh-issue-229] by [@mermyly][gh-mermyly])

### Misc

- Bump [pyodide][gh-pyodide] (`314.0.0` -> `314.0.2`).

[gh-issue-229]: https://github.com/lava-sh/toml-rs/issues/229
[gh-issue-270]: https://github.com/lava-sh/toml-rs/issues/270

[gh-pull-231]: https://github.com/lava-sh/toml-rs/pull/231
[gh-pull-245]: https://github.com/lava-sh/toml-rs/pull/245
[gh-pull-274]: https://github.com/lava-sh/toml-rs/pull/274
[gh-pull-332]: https://github.com/lava-sh/toml-rs/pull/332

[gh-chirizxc]: https://github.com/chirizxc
[gh-dimbleby]: https://github.com/dimbleby
[gh-mermyly]: https://github.com/mermyly
[gh-tomerblum]: https://github.com/tomerblum

[gh-pyodide]: https://github.com/pyodide/pyodide
[gh-pyo3]: https://github.com/pyo3/pyo3
[gh-memchr]: https://github.com/BurntSushi/memchr
[gh-snmalloc-rs]: https://github.com/microsoft/snmalloc/tree/main/snmalloc-rs
[gh-toml-test]: https://github.com/toml-lang/toml-test

[site-toml]: https://toml.io/en

[Unreleased]: https://github.com/lava-sh/toml-rs/compare/0.4.5...HEAD

[0.4.5]: https://github.com/lava-sh/toml-rs/compare/0.4.4...0.4.5
[0.4.4]: https://github.com/lava-sh/toml-rs/compare/0.4.3...0.4.4
[0.4.3]: https://github.com/lava-sh/toml-rs/compare/0.4.2...0.4.3
[0.4.2]: https://github.com/lava-sh/toml-rs/compare/0.4.1...0.4.2
[0.4.1]: https://github.com/lava-sh/toml-rs/compare/0.4.0...0.4.1
[0.4.0]: https://github.com/lava-sh/toml-rs/compare/0.3.16...0.4.0
[0.3.16]: https://github.com/lava-sh/toml-rs/compare/0.3.15...0.3.16
