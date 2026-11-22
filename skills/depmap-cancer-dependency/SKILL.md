---
name: depmap-cancer-dependency
description: "How to call DepMapAgent's tools to read DepMap dataset listings."
---

# Calling DepMapAgent

This skill says how to call the DepMapAgent extension's tools. For the method itself, use the BAAM skill `crispr-screens`.

**The DepMap portal blocks automated downloads.** It uses a Cloudflare Turnstile check that a script cannot pass. If a call returns an HTML page titled Verification, or any block, do not retry: tell the person the portal blocks automated downloads and ask them to download the file in a browser at https://depmap.org/portal/download/all/.

## Tools

- `depmap_status`: shows which targets are configured, their routes and which settings are present. It never shows a value and makes no network call.
- `depmap_get`: reads from a target. It sends `GET`, or `POST` on routes declared as reads, and is marked read only, so Biorouter's Smart approval runs it without asking.

## Targets

| Target | Base URL | Credential | Reads | Writes |
| --- | --- | --- | --- | --- |
| `depmap` | `https://depmap.org/portal/api` | `DEPMAP_API_KEY` (bearer, optional) | GET `/**` | none |
| `depmap_downloads` | `https://depmap.org/portal/download` | `DEPMAP_API_KEY` (bearer, optional) | GET `/**` | none |

## Rules

- Call `depmap_status` first. It shows which targets are configured and which
  settings are missing, without showing any value.
- Pass `path` relative to the target's base URL, for example `/no-captcha/download/files`. Put
  query values in `query`, not in the path.
- A full URL is accepted only on the target's own host. The extension refuses any
  other host, so do not try to reach other services through it.
- Never put a credential in a tool argument. The extension attaches it.
- This extension is read only: it has no write tool.
