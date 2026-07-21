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

# CodeGlance — `codeglance-mcp`

**TypeScript · Model Context Protocol server · MIT**

### The problem

A coding agent asked a narrow question — *"what calls this function?"* — will
usually answer it the expensive way: open the file, read all 800 lines, find the
one that mattered. Do that four times in a session and most of the context window
is spent on code that was never relevant. Worse, that context is re-read on every
subsequent turn, so a single wasteful read keeps charging rent for the rest of
the session.

### The approach

CodeGlance gives the agent a way to ask precisely. A file skeleton instead of a
file. A line range instead of a module. One symbol's body instead of its
neighbourhood. A list of `path:line:col` locations instead of the files that
contain them. Twenty tools, all shaped around the same idea: *return the answer,
not the haystack.*

The headline one is `get_context` — a single call that assembles a symbol's
definition, signature, callers, imports, and dependents into one bounded brief,
replacing what would otherwise be five round-trips of the agent groping around.

### How it differs

There are a few honest ways to solve this, and they trade against each other:

| Approach | Strength | Cost |
|---|---|---|
| **Pack the whole repo into the prompt** | Trivial, nothing to build | Spend scales with repo size, not question size |
| **Embeddings / semantic search** | Finds things by meaning | Heavy dependencies, an index that drifts, fuzzy answers to exact questions |
| **Language servers / tree-sitter** | Genuinely precise | A grammar or server per language, real install weight |
| **CodeGlance** | Installs instantly, offline, zero config, no native deps | Regex heuristics — less precise than a real parser |

I picked the last row deliberately. The whole value proposition is that it starts
in a second, runs entirely offline, and needs no configuration — and per-language
grammars would have traded that away. **That's a real trade, not a free win:** if
you need go-to-definition to be exactly right every time, a language server will
beat this. CodeGlance is built for the common case of an agent orienting itself
in a codebase, where "the right line, cheaply" beats "the perfect line, slowly."

### The architecture, briefly

The design is four decisions stacked on each other:

**A persistent index, invalidated by mtime.** Symbols and imports are parsed once
into `.codeglance/index.json`. Refreshing only re-parses files that actually
changed, which makes re-indexing cheap enough to run constantly rather than treat
as setup.

**A parser seam, not a parser commitment.** Extraction sits behind a `Parser`
interface chosen at runtime. Regex is what ships; a tree-sitter backend can drop
in later without touching a single tool or changing the index format. The
limitation is contained to one file by design.

**Budgeting on every response.** An aggregator that returns everything is just a
new way to waste context. So sections are opt-in, callers are capped, and the
whole response is bounded — and **every cap that trips says so out loud**
(`showing 3 of 68`, `truncated at maxChars=…`). A tool that silently drops data
is worse than one that returns too much, because the model can't tell it happened.

**The discipline ships with the server.** Knowing *when* to reach for a skeleton
instead of a read is most of the benefit, so that guidance is served through MCP's
`instructions` channel — every client injects it automatically. It isn't advice
sitting in a README nobody pipes into the model.

Just as telling is what got **rejected**: symbol-ID dictionaries (MCP has no
client-side expansion, so the model burns a call resolving an opaque token),
token-budget estimators (`chars/4` lies across tokenizers, and silently
compressing on a bad estimate drops data the model needed), and "already sent, see
response #5" caching (after context compaction the referent is gone). Each was
plausible and each fails under MCP's actual execution model.

### What it's worth

Measured against a real project: a skeleton cost **~33× fewer tokens** than
reading the file, a full navigation task **~8× fewer**, and the same task
end-to-end came in **~29% cheaper** per session. The gap between 8× and 29% is
the honest part — a session is mostly fixed overhead that CodeGlance never
touches, so it only shaves the file-reading slice. One repo, one A/B run,
self-measured: directionally right, not a benchmark.

47 unit tests cover symbol extraction across six language families, brace- and
indentation-scoped block extraction, import resolution, search pagination and
budgeting. CI runs on Ubuntu and Windows across Node 20 and 22. There are no
network calls anywhere in `src/` — nothing leaves the machine, and that one you
can verify with a single grep.

> **Next up:** the tree-sitter backend the seam was built for, test coverage for
> the tools that only have manual exercise today, repeated benchmarks across more
> repos, and an npm release.

---

## Also building

### Portfolio Analyzer
**Java · Spring Boot · React**

A portfolio dashboard wired to the **Zerodha** API for live holdings and
positions, layered with market and global news, generating daily P&L and risk
write-ups via an LLM, with delivery over email and Slack. The broker layer is
adapter-shaped, so it extends to any brokerage that exposes an API.

Structurally the most complete thing here — separate backend and frontend CI, an
e2e workflow, and Docker Compose for local infra.

> **Worth knowing:** it reads and summarizes, it does not place orders. None of
> its output is financial advice, and LLM-written analysis deserves verification
> before you act on it. Single-user today; multi-tenancy and more broker adapters
> are the natural next step.

### FinPulse — `finance-tracker`
**Node.js · SQLite · browser extension**

A local personal-finance command center: accounts, spend, EMIs, dues, cashback
optimization, savings coaching. Backend, a shared API contract, and a browser
extension in one repo, with everything in a local SQLite file via Node's built-in
`node:sqlite` — no database server, no hosted account, no data leaving the laptop.

> **Next up:** categorization and cashback rules are heuristics and mis-bucket
> some transactions; refining those, plus a test suite and CI, is the current
> focus.

### Folio
**Python · JavaScript · Windows launcher**

A local, private workspace for documents, PDFs, and simple sheets, wrapped so it
opens like a desktop app rather than a browser tab. The server binds to
`127.0.0.1` only. The launcher picks a genuinely free port and health-checks the
server before opening the window — a small detail, but it's the difference
between an app that opens and one that strands you on a bad port.

> **Next up:** PDF editing is the least finished surface, and setup is currently
> Windows-only (PowerShell + `.vbs` launcher). Cross-platform packaging is the
> obvious follow-on.

### Salesforce — `mystart`, `my-sfdx`
**Apex · LWC · SFDX**

Org configuration, permission-model and sharing setup, Lightning Web Components,
and data-generation tooling. Scratch-org and learning work rather than a shipped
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
