<h1 align="center">Siddhu Kaushik</h1>

<p align="center">
  I build local-first developer and personal-finance tools —<br>
  things that run on your own machine and don't phone home.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white" alt="Salesforce">
</p>

---

These are personal projects and the repos are **private**, so nothing below is
linked. They're all pre-1.0 — I've noted what's solid and what's still on the
list to improve.

---

## What I'm building

### CodeGlance — `codeglance-mcp`
**TypeScript · Model Context Protocol server**

A local MCP server that lets coding agents retrieve code *narrowly* — an outline,
a line range, one symbol's body, a reference list — instead of reading whole
files into the model's context. Ships a symbol + import index, a dependency
graph, git change summaries, and a persistent memory store, all cached on disk.

47 unit tests cover symbol extraction (JS/TS, Python, Go, Rust, Java/C#), block
extraction, import resolution, search pagination, and response budgeting. CI runs
on Ubuntu + Windows across Node 20 and 22. There are no network calls anywhere in
`src/` — nothing leaves the machine.

Measured against a real project: a file skeleton cost **~33× fewer tokens** than
reading the file, a full navigation task **~8× fewer**, and the same task run
end-to-end came in **~29% cheaper** per session. That's one repo and a single A/B
run rather than a proper benchmark — directionally right, not a guarantee.

> **Next up:** the parser is regex heuristics rather than an LSP, so
> `find_references` matches textually and can surface same-named symbols —
> `src/parser.ts` is already the seam for a tree-sitter backend. Also on the list:
> test coverage for the remaining tools, repeated benchmark runs across more
> repos, and an npm release.

### Portfolio Analyzer
**Java · Spring Boot · React**

A portfolio dashboard wired to the **Zerodha** API for live holdings and
positions, layered with market and global news, generating daily P&L and risk
write-ups via an LLM. Notifications by email and Slack. The broker layer is
adapter-shaped, so it extends to any brokerage that exposes an API.

The most structurally complete project here — separate backend and frontend CI
plus an e2e workflow, and Docker Compose for local infra.

> **Worth knowing:** it reads and summarizes, it does not place orders — none of
> its output is financial advice, and LLM-written analysis should be verified
> before you act on it. Built single-user for now; multi-tenancy and broker
> adapters beyond Zerodha are the natural next step.

### FinPulse — `finance-tracker`
**Node.js · SQLite · browser extension**

A local personal-finance command center: accounts, spend, EMIs, dues, cashback
optimization, and savings coaching. Backend, a shared API contract, and a browser
extension in one repo, with data in a local SQLite file via Node's built-in
`node:sqlite`.

> **Next up:** categorization and cashback rules are heuristics and mis-bucket
> some transactions — refining those, plus adding a test suite and CI, is the
> current focus.

### Folio
**Python · JavaScript · Windows launcher**

A local, private workspace for documents, PDFs, and simple sheets, wrapped so it
opens like a desktop app rather than a browser tab. The local server binds to
`127.0.0.1` only — nothing you open or write is uploaded. The launcher picks a
free port and health-checks the server before opening the window.

> **Next up:** PDF editing is the least finished surface, and setup is currently
> Windows-only (PowerShell + `.vbs` launcher). Cross-platform packaging is the
> obvious follow-on.

### Salesforce work — `mystart`, `my-sfdx`
**Apex · LWC · SFDX**

Org configuration, permission-model and sharing setup, Lightning Web Components,
and data-generation tooling — scratch-org and learning work rather than a shipped
product.

---

## Roughly what I reach for

**Languages** TypeScript · Java · JavaScript · Python · Apex
**Backend** Spring Boot · Node.js · SQLite · Docker
**Frontend** React · Lightning Web Components
**Tooling** Vitest · GitHub Actions · Model Context Protocol

---

<p align="center"><sub>
Most of my commits land in private repos, so the contribution graph is a poor
proxy for what I'm working on.
</sub></p>
