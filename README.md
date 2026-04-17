# delta-patch

Automated diff generation agent for SWE evaluation tasks.
Produces positional-aligned patches scored against hidden reference diffs.

## Build

```bash
cd agent && npm install && npm run build
```

## Design

Phase-based execution: discover target files, read each fully for style,
apply minimal edits breadth-first across all acceptance criteria. Built on
pi-mono with gemini-2.5-flash via OpenRouter proxy.
