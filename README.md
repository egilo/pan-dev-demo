# pan-dev-demo

Source for a GitBook demo of [pan.dev](https://pan.dev), Palo Alto Networks' developer portal, covering three sections:

| Directory | GitBook space | Source |
| --- | --- | --- |
| `home/` | Home (landing page) | https://pan.dev/ |
| `prisma-airs/` | Prisma AIRS | https://pan.dev/airs/ |
| `sase/` | SASE Configuration | https://pan.dev/scm/api/config/sase/ |
| `mim/` | Machine Identity Management | https://mim.pan.dev/ |

Each top-level directory is a separate GitBook space with its own `README.md` and `SUMMARY.md`.
API references are rendered from OpenAPI specs registered in the GitBook organization
(`builtin:openapi` entries in each `SUMMARY.md`); the specs themselves are pulled from
the public [pan.dev repository](https://github.com/PaloAltoNetworks/pan.dev/tree/master/openapi-specs)
and from `mim.pan.dev/downloads/openapi/`.

## Patched OpenAPI specs

`openapi/` holds copies of seven specs with search fixes (exact `x-page-title` on tags GitBook was splitting, and
search-friendly tag descriptions). GitBook reads these copies from this repo; the other specs still load straight from
pan.dev and mim.pan.dev. Re-run `patch_specs.py` against a fresh download to pick up upstream changes.
