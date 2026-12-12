# Hapa Prototype Demos

Browse the Dreamer, Harness, Language, Wisdom and Writers’ Room demonstrations from one static index.

## Getting started

Use a browser and Python 3. From the repository root run `python3 -m http.server 8080 --bind 127.0.0.1` and open `http://127.0.0.1:8080/`. Stop the preview with Ctrl+C.

## Check the result

Start at `index.html`. Open each of the five demo directories through the index and check that styles and images resolve with a repository-relative base. Verify keyboard navigation and narrow layouts.

## Scope and ownership

This is a public demonstration collection. Keep examples synthetic or already cleared for public use. Retain attribution and review rights before adding assets. An example screen provides no evidence of a running owner service.

The collection is a static reference. Each featured project retains its own implementation and release process. For changes, read the [agent guide](AGENTS.md) and [project manifest](hapa-node.json).

## Interface coverage

| Capability | UI | API | CLI | Data source | Authorization | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Browse five demos | Static index | No service API | Local static preview only | Files in this repository | Public read access | Follow all five paths from the index | Demonstrations only |
