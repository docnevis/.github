<p align="center">
  <img src="logo.svg" alt="DocNevis" width="120">
</p>

<h1 align="center">DocNevis</h1>

<p align="center"><b>Docs that follow the code.</b><br>
AI keeps your documentation in sync with every pull request, and a person always merges.</p>

---

*DocNevis* means "doc writer": *nevis* is Persian for "writer".

When code changes, docs quietly go out of date: a new route is never added to the API page, a
renamed flag still appears in the README. DocNevis reads the code and the docs on every pull
request, says what the change made outdated, and opens a docs pull request with the fixes.

- **It checks every pull request** and comments on what the change left out of the docs.
- **It fixes the docs in a pull request:** tables and lists rebuilt from the code, outdated
  sentences fixed and new sections written by AI, each with a source in the code.
- **It keeps AI honest:** every fact it reads quotes the code and is checked, names it writes
  must exist in the code, and search rules it learns replace AI where they can.
- **It writes docs for coding agents too:** `AGENTS.md`, `llms.txt` and a short card per module.
- **It works with Claude or local models**, Markdown, reStructuredText or AsciiDoc, and docs in
  the same repository or a separate one.

## Try it

```bash
curl -LsSf https://docnevis.dev/install.sh | sh     # Linux and macOS, nothing else to install
docnevis init path/to/repo
```

Windows, `pipx` and `uv`, and the GitHub Action: see
[Getting started](https://github.com/docnevis/docnevis/blob/main/docs/getting-started.md).

## Repositories

| Repository | What it is |
|---|---|
| [docnevis](https://github.com/docnevis/docnevis) | The tool: a command line program and a GitHub Action |
| [sample-c](https://github.com/docnevis/sample-c) | kvstore, a key-value store in C, with AsciiDoc docs |
| [sample-js](https://github.com/docnevis/sample-js) | taskflow, a task-list CLI in JavaScript |
| [sample-python](https://github.com/docnevis/sample-python) | ledger, a command line ledger in Python, with reStructuredText docs |
| [sample-go](https://github.com/docnevis/sample-go) | notes, an HTTP service in Go, with its docs in [sample-go-docs](https://github.com/docnevis/sample-go-docs) |
| [sample-ts](https://github.com/docnevis/sample-ts) | shelf, a lending-library REST API in TypeScript |
| [sample-rust](https://github.com/docnevis/sample-rust) | logq, a log search CLI in Rust |
| [sample-mono](https://github.com/docnevis/sample-mono) | pinboard, a kanban board as an npm workspace monorepo |
| [sample-pipx](https://github.com/docnevis/sample-pipx) | a copy of pipx with its existing hand-written Sphinx docs |

Each sample runs the DocNevis Action: pull requests are checked, and every push to `main`
proposes a docs pull request when something needs updating. Their pull requests show it at
work.
