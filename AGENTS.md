# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- The docs are user-facing product documentation for the `../cvforge` desktop app
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

- Use "app" for a generated local cvforge tool
- Use "workspace" for the split agent and preview window
- Use "agent" for Claude Code or Codex
- Use "preview" for the running generated app
- Use "app directory" for the shared in-product directory
- Use "options data" or "ConvexValue options data" for the data source
- Use `window.cvApi` for the runtime JavaScript API
- Use `I:SPX`, `I:VIX`, `I:NDX`, and `I:RUT` for index symbols

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise: one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references
- Prefer task-oriented titles and pages
- Explain what happens locally versus what is uploaded
- Avoid promising investment outcomes or trading performance

## Content boundaries

- Document user-facing desktop app workflows
- Document generated app runtime APIs that users and agents need
- Document privacy, credentials, sharing, and troubleshooting behavior
- Do not document internal release, signing, telemetry implementation, or backend operations unless the user explicitly asks
- Do not present generated apps as financial advice or trading recommendations
