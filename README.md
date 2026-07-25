<h1 align="center">Siddhu Kaushik</h1>
<h1>Most of my commits land in private repos. one day will make all the repositaries public once they ready, and Many more ideas are still being built. </h1>

<p align="center">
  I build local-first systems — trading, personal finance, developer tooling —<br>
  that run on your own machine and don't hand your data to anyone else.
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
linked. They're pre-1.0 — for each one I've written what the hard problem was,
how it's built, and what I'd still call unfinished.

---
# Slimdex mcp
Slimdex — slimdex-mcp
TypeScript · Model Context Protocol server · MIT

## The problem

A coding agent asked a narrow question — "what calls this function?" — usually
answers it the expensive way: open the file, read all 800 lines, use one. Do
that four times and most of the context window is spent on code that was
never relevant. Worse, context is re-read every turn, so one wasteful read
keeps charging rent for the rest of the session.

## The approach

Give the agent a way to ask precisely. A file skeleton instead of a file. A
line range instead of a module. One symbol's body instead of its
neighbourhood. A list of `path:line:col` instead of the files containing them.
Nineteen tools, one idea: return the answer, not the haystack. The headline
tool, `get_context`, assembles a symbol's definition, signature, callers and
imports into a single bounded brief — four round-trips collapsed into one
(add `dependents` or `body` when the question actually calls for them).

## How it differs

| Approach | Strength | Cost |
|---|---|---|
| Pack the whole repo into the prompt | Trivial, nothing to build | Spend scales with repo size, not question size |
| Embeddings / semantic search | Finds things by meaning | Heavy deps, an index that drifts, fuzzy answers to exact questions |
| Language servers / tree-sitter | Genuinely precise | A grammar or server per language, real install weight |
| Slimdex | Installs instantly, offline, zero config, no native deps | Regex heuristics — less precise than a real parser |

I took the last row deliberately: starting in a second and running offline is
the value, and per-language grammars would have traded it away. That's a real
trade, not a free win — if you need go-to-definition exactly right every time,
a language server beats this.

## Architecture

Four decisions stacked.

A **persistent index invalidated by mtime**, so refreshing re-parses only
what changed and stays cheap enough to run constantly — an incremental
rebuild over 5,000 files costs milliseconds, not seconds.

A **parser seam rather than a parser commitment** — extraction sits behind a
`Parser` interface, so tree-sitter can drop in later without touching a tool
or the index format; the weakness is quarantined in one file. The same
quarantine pattern extends the graph past what regex extraction alone can
see: for languages with no import statement, a masked-token scan links a file
to the other files whose classes it names by reference, and a second pass
reads the repo's own configuration files (metadata records, bindings) for the
same names — so "what implements this interface" and "what wires this up"
get real answers even where there's no `import` to parse.

**Budgeting on every response**, because an aggregator that returns
everything is just a new way to waste context — sections are opt-in, callers
capped, size bounded, and every cap that trips says so out loud
(`showing 3 of 68`). A tool that silently truncates is worse than one that
over-returns, because the model can't tell.

The **discipline ships with the server** via MCP's `instructions` channel, so
knowing when to skeleton instead of read travels with it instead of sitting in
a README nobody feeds the model.

What got rejected is as telling: symbol-ID dictionaries (MCP has no
client-side expansion, so the model burns a call resolving an opaque token),
token-budget estimators (`chars/4` lies across tokenizers), "see response #5"
caching (after compaction the referent is gone), and a session-budget refusal
tool (an agent hitting a refusal just falls back to reading whole files — the
failure mode it exists to prevent).

## What it's worth

Realistic honest band across which is tested around my repositories whole workflow:

~45% on output-heavy days, ~55–60% on navigation-heavy days. Averaged over real use, call it ~50% — and 55–60% whenever the work leans toward reading and understanding rather than churning out new code. 
use it regularly for the best output across all sessions in an IDE.



> **Next up:** the tree-sitter backend the seam exists for, coverage for tools
> that only have manual exercise, repeated benchmarks, an npm release.

---

# Sydex AI — autonomous trading system and long-horizon portfolio brain

**Java · Spring Boot · React · PostgreSQL · multi-provider LLM**

### What nothing else I've found does

I went looking for these in retail tools before building them. If another
product does any of it, I haven't found it.

**1. The backtest and the live engine are held to the same stop rule.**
Everywhere else, the backtester uses a disciplined volatility-based stop and the
live path uses whatever the signal emitted. The moment those diverge, every
backtest number you own describes a strategy that never actually runs — and
nothing tells you, because nothing compares them. Here the live guard enforces
the backtester's own floor (1.5×ATR) and rejects or widens anything tighter.

**2. The AI is never allowed to be the source of a number.**
Required return, CAGR over both 5 and 10 years, drift, drawdown, real-terms
erosion — all computed in Java *before* the model sees them. The model reasons
freely and may argue with the numbers out loud, but where its figures diverge
from the computed ones, the gap is shown rather than silently resolved. There's
a re-verify button that recomputes the whole plan independently. Every other
"AI investing assistant" I've used will happily invent a CAGR.

**3. It tells you the goal is impossible.**
Ask most calculators for ₹10 crores in 15 years and they quietly assume 12% and
hand you a monthly figure. This one solves for the return actually required,
compares it to what your holdings have genuinely delivered, and opens with "not
with this portfolio" when that's the truth — then proposes a different sleeve
for it.

**4. Five goals can't spend the same money.**
Every goal tracker measures each goal against your whole portfolio, so five
goals and one account report five goals comfortably on track — funded by the
same rupees. Here shares are attributed to goals by unit count, over-allocation
is rejected with what's actually free, and whatever is unassigned says so.

**5. It shows the tax bill next to the sell recommendation.**
Not in a footnote, not after you click through. If it says trim or sell, it
states what that crystallises — and points out that redirecting new money
achieves part of the same shift for free.

**6. It remembers being wrong, by market regime.**
End of session, it debriefs itself — what it did, what not to repeat — and those
lessons are injected into the next session's decisions, keyed by regime. It has
caught its own bugs this way: an order-retry loop hammering the same symbol
eight times, and a contradiction between the macro regime label and the
per-stock one.

**7. A swarm that's allowed to disagree.**
Decisions pass specialised agents with veto power — a quantitative screen, a
risk officer, and a news scout that reads *regional-language* Indian press,
translates it and scores urgency. Disagreement is recorded, not averaged into
mush.

---

### The problem it exists for

Two failure modes bracket retail investing software, and almost every product
picks one.

Dashboards are read-only — a beautiful chart, and the actual decision left to
you at 9:20am. Naive bots do the opposite: a signal fires and an order goes out
against a price that may be thirty seconds stale, on a spread nobody checked, at
a size nobody sized. The gap between *deciding* to trade and *placing* that
trade is where retail systems quietly lose money.

The investing side is worse. Goal calculators ask for an expected return you
have no basis to justify, then produce a monthly number disconnected from what
you actually own. Nothing warns you the goal is unreachable. Nothing tells you
which holding is quietly working against it.

### The approach

**It executes, and it explains.** Not a dashboard that suggests — it places
entries, stop-losses, resting/OCO exits and position management on its own
schedule, and every order crosses a guard allowed to say no.

Alongside it, the part most trading systems don't have at all: an investor brain
you talk to in plain sentences. *"I want 10 crores in 15 years."* It works out
what that requires, checks it against the real compounding record of what you
own, and hands back a plan you edit line by line before anything is saved.

**`algo.mode=paper` is the default — simulated fills against live prices.
`algo.mode=live` sends real orders with real money.** One property is the entire
boundary, and it defaults to the safe side.

### The guard, in detail

`ExecutionGuard` sits between every decision and the broker and **fails closed**:
re-quotes from the freshest source (live tick ≤10s, else fresh REST, else a ≤30s
tick — nothing fresher, no trade); aborts above a 0.15% spread; kills the trade
on a volatility burst, or when drift drops risk:reward below 1.8 against the
*original* structural levels; sizes by real rupee risk so drift automatically
shrinks the position at constant risk; and enforces the ATR stop floor above.

Every one of those is a decision to *not* trade — the expensive kind of
discipline to build, and the reason most retail bots skip it.

### Knowledge, not prompt-stuffing

Trading knowledge lives in versioned markdown modules under a token budget, and
each decision type loads only what it needs. The premise: the model already
knows the canon from training, so these *activate* the right part rather than
teaching it. Every module ends in **disqualifiers** — when its own playbook must
not be used. Knowing when a play is off is worth more than the play.

**Anything, anywhere.** Equities, ETFs, index and mutual fund schemes,
commodities and global indices resolve through one history pipeline, so the same
analysis runs on a domestic small-cap, on gold, or on a US index.

### In plain terms

Most investing apps show you what happened. This one argues with you about what
to do, and shows its working.

Ask whether a stock is worth owning and it answers from that company's real
ten-year record, not a vibe. Ask for a number it can't reach and it says so
first, instead of flattering you with a spreadsheet.

### Architecture

Spring Boot with a deliberately partitioned scheduler — a slow news or LLM call
must never block the trading cycle, so they run on separate pools. LLM usage
under a hard daily call budget, with model tier chosen per task (cheap and fast
for routine work, the strongest model as an explicit, costed opt-in).
PostgreSQL for trades, decisions, goals and conversation memory. WebAuthn
passkey auth, WebSocket price streaming, React front end, Docker Compose for
local infra, separate backend/frontend/e2e CI.

> **Worth knowing:** in live mode this places real orders with real money, and
> no guard makes that safe — it makes it *less unsafe*. Nothing it produces is
> financial advice. LLM analysis can be confidently wrong, which is exactly why
> the arithmetic is computed in code and independently re-checkable on demand.
> Live trading has had limited real-money exposure so far; treat the engine as
> pre-1.0 and the backtests as evidence about a strategy, not a promise about an
> account. Single-user today, and broker-agnostic by design — the execution
> layer is adapter-shaped, so any brokerage with an API is one adapter away, and
> that's the roadmap.

---


---


---

# FinPulse — `finance-tracker`

**Node.js · SQLite · browser extension · React**

### The problem

Aggregators want your bank credentials handed to a third party. Spreadsheets
avoid that but can't tell a transfer from a purchase — so moving ₹50,000 between
your own accounts shows up as both income and spending, and every total downstream
is wrong. Across 10+ Canadian accounts and cards, that error compounds fast.

### The approach

One local app that ingests from four collectors — a browser extension, an email
alert parser, a statement drop folder, and manual entry — normalizes everything
into a local SQLite file, and computes spend, EMIs, dues, cashback and savings
coaching on top. No hosted service, no vendor holding credentials, data in a file
on the laptop via Node's built-in `node:sqlite`.

### How it differs

Two mechanisms carry most of the value:

**Idempotent ingest.** Every transaction's primary key is
`sha256(account|date|amount|description)`. Re-import the same CSV, or let the
extension read the same page twice, and the duplicate collapses. Ingest becomes
safe to repeat — which matters enormously when the collectors are scrapers.

**The transfer matcher.** After every ingest it looks for opposite-sign,
same-amount transactions across two of your own accounts within a ±4 day window,
cross-checked against description patterns (`INTERAC`, `E-TFR`, credit-card
payments from chequing). Matches are tagged with a shared `transfer_pair_id` and
excluded from both spend and income. Interac to *other people* stays real spend;
received stays income. Genuinely ambiguous ones go to a **review queue** rather
than being guessed — the system declines to be confidently wrong.

Income modelling handles hourly pay (rate × average hours, business-hour aware)
alongside fixed salary, because "what will I actually be paid" is not a constant
for everyone.

### Architecture

Express API over SQLite, with the ingest pipeline, insights engines and dues
scheduler behind it; React + react-three-fiber front end fed live over SSE. The
build is split into ownership lanes — backend, shared and extension on one side,
frontend on the other — with `shared/api-contract.md` as the single interface
between them and a rule that nobody edits outside their lane. It's a
merge-conflict-avoidance strategy for parallel agent work, and it held.

> **Next up:** categorization and cashback rules are heuristics and do mis-bucket
> transactions; refining those, plus a test suite and CI, is the current focus.

---

# Folio

**Python · JavaScript · PDF.js**

### The problem

Editing a PDF usually means a paid membership, and uploading a document — often the sensitive kind, a contract, a statement, an ID — to a stranger's server.
The offline alternative is a heavyweight suite with forty panels when you needed to erase a line and sign.

This does more than either. It runs locally — your documents are processed on your own machine, not parked on someone else's server — and it's free, no membership wall between you and the edit you need.
And it isn't just PDFs: the same tool handles [Word docs / images / scans — fill in the actual formats] without switching apps for each file type.

### The approach

A local workspace for documents, PDFs and simple sheets that opens like a desktop
app rather than a browser tab. Nothing you open or write leaves the machine. The PDF editor is deliberately five tools —
Edit text, Add text, Erase, Redact, Sign — with everything rarer behind a **More**
menu, and only the active tool's controls on screen.

### How it differs

**Redaction that actually redacts.** Drawing a black rectangle over text is the
common implementation and it's security theatre — the text sits underneath, still
extractable by anyone who selects it. Folio's Redact *flattens the affected page*
so the covered content is genuinely gone, and it's a separate tool from Erase
(a sampling brush for cosmetic cleanup) precisely because conflating the two is
how people leak documents.

**Honest font reporting.** When replacing text it tells you which case you're in —
exact installed font, exact embedded glyph, closest metric match, or fallback —
instead of silently substituting and letting you discover the mismatch after
saving. It waits for PDF.js font metadata rather than falling back early.

**A launcher that doesn't strand you.** It picks a genuinely free port instead of
guessing a fixed one, then health-checks that the server responds *before* opening
a window — the difference between an app that opens and one that hangs on a port
some other process took.

### Architecture

Python standard library only — `http.server` with a quiet handler, no framework,
no pip install — plus a vanilla-JS front end with a PWA manifest so it can be
installed to the taskbar. The dependency count is close to zero by design: this
is software meant to still run in five years without a package audit.

> **Next up:** PDF editing is the least finished surface and carries its own
> written audit of the gaps. Setup is Windows-only today (PowerShell +
> `.vbs` launcher); cross-platform packaging is the obvious follow-on.

---

# Apex Capital Hub — `mystart`

**Salesforce · Apex · LWC · Experience Cloud**
<h1>Note: This is my training repository to learn things not actual implementation</h1>

### The problem

Private-capital fund administration is a visibility problem before it's a data
problem. A General Partner sees everything; an analyst sees fund performance but
not investor identities; a Limited Partner must see **their own** commitments,
capital calls and distributions and absolutely nobody else's. Get that wrong and
you've shown one investor another's position.

### The approach

A fund-administration app across nine custom objects — Fund, Investor,
Commitment, Capital Call (and lines), Distribution (and lines), Investment,
Valuation — with an LP portal on Experience Cloud, an LP dashboard and capital-
raise components in LWC, and batch tooling to generate realistic test data.

### How it differs

Access is modelled as four graduated permission sets — GP, Investor Relations,
Analyst, LP — rather than one admin profile and hope. The Analyst set is the
telling one: full CRUD on Fund, Investment and Valuation, read-only on the
investor-facing objects. On top of that sits an Apex sharing handler that grants
LP record access programmatically, because declarative sharing alone doesn't
express "this partner, these commitments, nothing adjacent."

### Architecture

Built on **fflib Apex Enterprise Patterns** — a full separation into Application
factory, Domain, Selector, Service and Unit of Work layers, rather than business
logic accumulating inside triggers. Each object gets a thin trigger handler
delegating into domain classes; queries are confined to selectors; writes go
through a unit of work. It's more ceremony than a small org needs, and it's the
right call the moment sharing rules and financial records are involved.

> **Worth knowing:** seven Apex test classes cover the service and sharing layers;
> coverage isn't uniform across the object model yet, and broadening it is the
> next task.

---

## Roughly what I reach for

**Languages** TypeScript · Java · JavaScript · Python · Apex
**Backend** Spring Boot · Node.js · Express · SQLite · Docker
**Frontend** React · react-three-fiber · Lightning Web Components
**Practices** fflib enterprise patterns · fail-closed execution guards ·
idempotent ingest · contract-first module boundaries
**Tooling** Vitest · JUnit · GitHub Actions · Model Context Protocol

---

<p align="center"><sub>
Most of my commits land in private repos, so the contribution graph is a poor
proxy for what I'm working on.
</sub></p>
