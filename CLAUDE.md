# Experiments — Claude Code Instructions

*Last updated: 2026-07-06*

## What this repo is

A micro-app portfolio engine — separate from POWER Kinds. The goal is to find, validate, and ship small B2B/prosumer apps that produce legible traction and modest cashflow while POWER Kinds is still pre-revenue.

Full operating brief: `docs/micro-app-portfolio-brief.md`
Measurement design: `docs/phases-measurement-design.md`

---

## Strategic context (shapes every decision)

- **Build is near-zero cost. Validated problems are the scarce input.** The default weekly unit is a *validation cycle*, not a build.
- **Find demand, don't generate it.** Mine existing complaints and paid-tool churn. Never a cold-start market-education play.
- **POWER Kinds has right-of-way** on deep-focus attention. Micro-app work lives in a shallow, disposable, time-boxed mode.
- **Kill on evidence, pre-committed.** Kill gates are set before emotional investment, not after.
- **Epistemic labelling required.** Research findings must be tagged: `confirmed / inferred / unknown`.

---

## Tech stack

| Layer | Tool |
|-------|------|
| Workers / API | Cloudflare Workers |
| Database / Auth | Supabase (Postgres, Edge Functions, RLS, pg_cron) |
| Email | Resend |
| CMS / newsletter | Ghost, Kit API |
| Frontend / deploy | Vercel |
| Mobile (if needed) | Expo / React Native |
| Environment | Windows / PowerShell |

No test coverage yet. AI coding agents (Claude Code) are the primary build mechanism.

---

## Hard rules

1. **Validate before building.** A build sprint is unlocked by Stage 1 evidence. If there's no demand signal, the idea dies — don't build speculatively.
2. **Apply the hard gates first.** Before any ROI scoring: payer gate, bundle gate, reach gate. Fail any → dead. Don't score dead ideas.
3. **Label epistemic status.** Every research claim gets `confirmed`, `inferred`, or `unknown`. No unlabelled assertions.
4. **The ROI screen ranks, it doesn't value.** Magnitude is meaningless; ordering is the product. Use it to compare a batch, not to justify a single idea.
5. **Protect POWER Kinds.** If a task here would pull more than the budgeted timebox (TBD in brief §7), flag it.
6. **No schema changes without migration files.** If Supabase is used, same migration discipline as POWER Kinds — never use the dashboard for schema changes.

---

## The ROI screen (shared language)

`ROI = Payoff / Effort`

**Payoff (multiplicative):** `Pain × (Payer × WTP) × Reachable-count × Durability`
**Effort (additive):** `Build + Operating-drag + Acquisition`
**Sequencing variable:** `Cost-to-truth` (how cheaply/fast the idea can be disproven before building)

Score 1–5 per factor. The number ranks a batch — it is not a valuation.

---

## Funnel stages

| Stage | What | Timebox | Gate to next |
|-------|------|---------|--------------|
| 0 — Capture | Ambient list of observed problems, tagged by source | Ongoing | — |
| 1 — Validate | Desk research + one real demand probe (fake-door, 5 DMs, review-mining). Run ROI screen. | ½–2 days | Demand signal present |
| 2 — Build | Sellable v0 on existing stack | ~1 week (flexes with WTP) | Stage 1 evidence |
| 3 — Launch + measure | Lightweight launch; hit pre-agreed signal or mothball | 2–4 weeks | Pre-agreed metric hit |

---

## Demand-mining signals (gold signal first)

1. **Negative reviews of existing *paid* tools** — churn with money attached = proven payer who's unhappy. Pre-qualified fundable gap.
2. Repeated complaints about a specific workflow.
3. "I currently use a spreadsheet / three tools duct-taped together."
4. "Does anyone know a tool that does X?" / "I'd pay for something that…"

**Where to mine:** niche subreddits, "what tools do you use" threads, indie/operator communities, G2/Capterra/Trustpilot/app-store reviews.

---

## Conventions

### Branch / git
- Default branch is `master`
- No staging branch yet — commit directly to master for now unless a build is in progress
- Commit message prefixes: `research:`, `feat:`, `fix:`, `docs:`, `chore:`

### Terminal
- PowerShell is primary. Wrap paths with spaces in quotes.
- Bash tool also available for POSIX scripts.

### File layout (emerging)
```
docs/          ← strategy, briefs, measurement design
research/      ← demand-mining outputs, ROI screen runs (one folder per vertical)
apps/          ← individual micro-app source (one folder per app)
scripts/       ← automation (harvester, mining scripts)
```

### Claude's role here
Switch hats as needed: McKinsey-style strategist, startup/product expert, CTO/CPTO. Tasks include:
- Running mining passes and desk research
- Red-teaming candidates against the ROI screen and hard gates
- Drafting validation briefs
- Building automation scripts and app v0s once Stage 1 evidence exists

Always label `confirmed / inferred / unknown`. The ROI screen is the shared language.
