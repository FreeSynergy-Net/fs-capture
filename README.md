# FreeSynergy Capture – data package

fs-capture is a **data package**: it holds no program code. The module `capture` (repo `fs-module-capture`) shows the screenshots; the separate package `fs-tool-capture` (new repo, binary `fs-tool-capture`) takes them. The program is the description of how to show the screenshots.

- `scaffold.toml` – the blueprint: program `capture`, module `capture` (0.0.1), type `Capture`, one frontend, help texts in English and German.
- `forms/` – the frontend as a forms description: the screenshots as tiles; see `forms/README.md`.
- `catalog/settings.toml` – the program declares no settings.

The package will be one noarch RPM `fs-capture` (`fs-blueprint package rpm`, built by CI on a tag). It requires the host (`fs-starter`), `fs-module-capture` and `freesynergy-filesystem`. The tool `fs-tool-capture` is a separate package; this program does not require it.

## State

0.0.5 is a working version; **no working window with real data yet**. Checked only with sample data (capture.sample from forms v0.10.0) on fs-starter 0.7.0; not yet run against the installed capture module. With `--sample-data` the host can show the description with generated test records. With real data it cannot: the module has no service the host can talk to, so there is nothing to list and no command can be run from the window. The command line of the module works without this package. `fs-module-capture` is released (tag v0.0.5, rpm and msi), so the module can be installed; this package still has no catalog entry (`fs-module-catalog` has none for capture) and is not tagged. `fs-blueprint check` reports `capability-unknown` and `module-unknown` until `capture` is in its block catalog.

## What moved

Version 0.0.2 removed the Rust code. It lives in `fs-module-capture` (imported byte for byte from commit `94edaadc10b228df7a68708eb694c4569d2c5055`, the last state of this repo with code).

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).
