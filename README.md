# DepMap

A Biorouter extension for the DepMap cancer dependency portal.

Read DepMap portal metadata and downloadable dataset listings for cancer dependency evidence review. **The DepMap portal blocks automated downloads.** It protects its pages and files with a Cloudflare Turnstile check that a script cannot pass, so this extension often cannot fetch DepMap data. When that happens, download the file in a browser at <https://depmap.org/portal/download/all/> instead. This extension is being retired; 0.2.0 is its last release.

Current version: **0.2.0**

This is a Biorouter extension (a `.brxt` bundle) built on the BRXT adapter kit
1.0.1. Install it from BAAM in Biorouter, or from a file:

```bash
biorouter extension install dist/depmapagent.brxt
```

## Tools

- `depmap_status`: shows which targets are configured, their routes and which settings are present. It never shows a value and makes no network call.
- `depmap_get`: reads from a target. It sends `GET`, or `POST` on routes declared as reads, and is marked read only, so Biorouter's Smart approval runs it without asking.

## Targets

| Target | Base URL | Credential | Reads | Writes |
| --- | --- | --- | --- | --- |
| `depmap` | `https://depmap.org/portal/api` | `DEPMAP_API_KEY` (bearer, optional) | GET `/**` | none |
| `depmap_downloads` | `https://depmap.org/portal/download` | `DEPMAP_API_KEY` (bearer, optional) | GET `/**` | none |

## Settings

| Variable | Required | Secret | Purpose |
| --- | --- | --- | --- |
| `DEPMAP_API_KEY` | no | yes | Optional DepMap key, sent only to depmap.org |
| `DEPMAP_LOG_LEVEL` | no | no | Logging level |

## How it protects your credentials

- Each credential is attached only to requests for its own target's host. A full URL
  that names another host, a path starting with `//`, plain `http` and a redirect to
  another host are all refused, so a prompt that names a URL cannot move a key off
  the service it belongs to.
- Reads use `GET`, or `POST` on the routes declared as reads. Writes go through a
  separate tool that Biorouter asks you to approve every time, and only to declared
  routes.
- The extension never runs a local command. Use Biorouter's Developer shell for that.
- Credential values never appear in tool results, error messages or logs.

## Develop and release

```bash
uv sync
uv run python -m unittest discover -s tests -v   # contract tests and leak suite
uv run python scripts/build_brxt.py               # writes dist/depmapagent.brxt and SHA256SUMS
uv run python scripts/version.py X.Y.Z            # moves every version string together
```

Push a tag `vX.Y.Z` equal to the manifest version to publish a release. The release
workflow refuses any other tag. Do not edit `src/depmapagent/_kit/` or `tests/kit_testing/`:
they are vendored from the kit in the Biorouter repository
(`scripts/brxt-adapter-kit/`, documented in `docs/extensions/brxt-adapter-kit.md`).

## Provenance and credits

Made by the Baranzini Lab (Wanjun Gu, UCSF).

Original work of the Baranzini Lab.

The marketplace withdrew `depmapagent` after version 0.2.0.

The extension and the Biorouter BRXT adapter kit 1.0.1 used for this release are licensed under Apache-2.0.

### Data and services

The catalog credits the following services for version 0.1.0.

- **DepMap portal API** was provided by Broad Institute (DepMap). The catalog records that DepMap data generally carried CC BY 4.0 and that hosted projects could have separate terms. A July 28, 2026 staff update described free research use and separate commercial licensing for newly generated data. The data usage terms for each file govern its reuse. [DepMap license guidance](https://forum.depmap.org/t/license-for-data-found-in-the-depmap-portal/130)

### Earlier versions

Version 0.1.0 drew its choice of service from Scientific Agent Skills by K-Dense Inc.

Timothy Kassis, Vinayak Agarwal, Yuhuan He, Darshil Patel and Aubrey M. Brueckner. Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents. arXiv:2609.00065 (2026). doi:10.48550/arXiv.2609.00065

### Contributors

- Wanjun Gu, Baranzini Lab, UCSF: author

This extension's copyright line and licence are in `LICENSE` and `NOTICE`.

Curated and organized by Wanjun Gu, Baranzini Lab, UCSF.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
