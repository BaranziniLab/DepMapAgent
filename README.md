# DepMapAgent

BioRouter BRXT extension for DepMap cancer dependency workflows.

## What it provides
- MCP tools for status, target discovery, guarded API calls, guarded local command planning/execution, and JSON resource summarization.
- Read-first behavior: mutation-capable HTTP methods require `allow_mutation=true`.
- Local command execution is allowlisted and requires `allow_execute=true`.
- Bundled BioRouter skill: `depmap-cancer-dependency`.

## Install
Download `depmapagent.brxt` from the release page and install it through BioRouter Extensions.

## License
Apache-2.0.
