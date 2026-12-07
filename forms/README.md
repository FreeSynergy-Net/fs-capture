# fs-capture: forms description of the frontend

A program is a blueprint plus forms descriptions (ADR 0096). These are **descriptions**, never a frontend crate.

| File | Frontend id (named in `scaffold.toml`) | Block | Form |
|---|---|---|---|
| `captures.toml` | `capture-tiles` | `tile-grid` | `tiles` of fs-interfaces |

The module `capture` does not serve this form to the host yet. Pictures made with `--sample-data` show generated test records, never real screenshots.
