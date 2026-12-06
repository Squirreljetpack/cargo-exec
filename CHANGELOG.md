## [0.3.3] - 2026-12-06

### 🐛 Bug Fixes

- Fix `--` separator matching `"---"` instead of `"--"`
- Clarify in `-h` help that options must be combined into one argument (e.g. `-rs=sh`)

## [0.3.2] - 2026-12-06

### 🚀 Features

- Clarify single option parsing
- Document working directory semantics, drop SHELL= interception
- Link README in help

## [0.3.0] - 2026-05-25

### 🚀 Features

- Add -R to execute in workspace root

### 🐛 Bug Fixes

- Customizable shell

## [0.2.3] - 2025-10-03
- Remove unnecessary function wrapping
- add ci

## [0.2.2] - 2025-10-03
- Update README for cargo

## [0.2.0] - 2025-08-31
- Rerelease 0.1.4

## [0.1.4] - 2025-08-29
-  Initial positional arguments are now passed to right_args
-  Initial env var declarations are now substituted
-  -w flag added, which splits single strings.
-  -h for help

## [0.1.3] - 2025-08-04

- Directly parse OsStr arguments for windows compatibility
- various bugfix and refactor

## [0.1.2] - 2025-08-04

- Only change directory with the `-r` flag
- Refactor cli parsing

## [0.1.1] - 2025-08-04

- When using the `-s` flag, if `PWD` is not provided, the working directory is automatically set to `CARGO_PREFIX`.
- If only one argument follows `-s`, it now defaults to `$SHELL`

## [0.1.0] - 2025-07-15

- Initial release
