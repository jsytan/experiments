# Micro-App Portfolio — Operating Brief & ROI Engine
*v0.1 — working charter for the repurposed ideas-generation space. Open for weight/gate tuning.*

---

## 1. Purpose

A deliberate, repeatable engine for finding, validating, and shipping a small portfolio of micro-apps — **separate from POWER Kinds** — that together produce three stacked outcomes:

1. **Legible traction.** Numbers to point to (users, revenue) while POWER Kinds is necessarily quiet, illegible, and mid-market-education. Proof-of-execution that doesn't require explaining a sophisticated unshipped product.
2. **Modest cashflow.** ~3–5 apps that each earn something real, collectively supporting the founder's own work. Not unicorn-hunting; not death-by-many-tiny-bets.
3. **Low demand-generation cost.** Fish where the need already exists, so the scarce effort goes to *capturing* demand, not *educating* a market (the thing POWER Kinds forces and this portfolio must not).

**Input advantage:** founder builds production software fast through AI coding agents. Build is near-zero marginal cost. **The scarce, expensive input is a validated problem with a channel to reach its payers.** The whole engine is designed around that scarcity.

---

## 2. Operating principles

- **Problem before build, always.** Building is the founder's strength *and* the trap — it's the one activity that doesn't require the problem to be validated first. The funnel exists to prevent "build because it's fun, justify the problem after."
- **Validate cheap, build rarely.** The default weekly unit is a *validation cycle*, not an app. A build sprint is a reward unlocked by evidence.
- **Find demand, don't generate it.** Mine existing complaints, workarounds, and paid-tool churn. Never a cold-start market-education play.
- **Protect POWER Kinds.** POWER Kinds has right-of-way on deep-focus attention. Micro-apps live in a shallow, disposable, time-boxed mode.
- **Kill on evidence, pre-committed.** Set kill numbers *before* emotional investment.
- **Epistemic labelling.** Research findings tagged **confirmed / inferred / unknown**.

---

## 3. The ROI Screen

**ROI = Payoff / Effort**, decomposed. Payoff terms **multiply** (a single weak factor craters the prize). Effort terms **add** (costs stack). Score survivors 1–5 per factor. **The number ranks a batch and forces the argument — it is not a valuation. Magnitude is meaningless; ordering is the product.**

### Payoff (numerator, multiplicative)
`Pain × (Payer × WTP) × Reachable-count × Durability`

- **Pain** — how acute, how frequent; painkiller vs vitamin. Proven by existing workarounds (spreadsheet / Zapier / duct-taped tools) or repeated complaints.
- **Payer × WTP** — who pays and how much budget. B2B / prosumer-with-money >> consumer.
- **Reachable-count** — how many such payers exist *and can actually be reached* through an owned or borrowable channel. Caps realizable revenue regardless of spend.
- **Durability** — retention × defensibility. Discounted hard by **bundle-risk**: would a dominant platform give this away free to retain users?

### Effort (denominator, additive)
`Build + Operating-drag + Acquisition`

- **Build** — time to a sellable v0 on the existing stack. Lowered by template reuse (the capture-loop pattern). *A weighted cost, not a 1-week binary — build time may flex up when WTP justifies it.*
- **Operating-drag** — recurring support / maintenance / compliance load. Weighted heavily; it compounds across the portfolio and is the primary threat to POWER Kinds' attention.
- **Acquisition** — marginal cost/effort to get each user. ~0 with an owned channel; high for cold B2C.

### Sequencing variable (outside the ratio)
- **Cost-to-truth** — how cheaply/fast the idea can be disproven *before* building. Do the highest-ROI-if-true, cheapest-to-disprove idea first. Protects shot count.

### Hard gates (auto-kill before scoring)
1. **Payer gate** — no monied buyer → dead.
2. **Bundle gate** — obvious platform-owner giveaway → dead.
3. **Reach gate** — no cheap owned/borrowable channel → dead.

---

## 4. The funnel & cadence

| Stage | What happens | Default timebox | Exit |
|---|---|---|---|
| **0 — Capture** | Ambient list of observed problems, tagged by source | Ongoing | — |
| **1 — Validate** | Desk research + one real demand probe (fake-door page, 5 DMs, forum ask, review-mining). Run the ROI screen. | ½–2 days | Most die here (working as intended) |
| **2 — Build** | Sellable v0 on existing stack, template reuse | ~1 week *(flexes with WTP)* | Gated on Stage-1 evidence |
| **3 — Launch + measure** | Lightweight launch checklist; hit a pre-agreed signal in the window or mothball | 2–4 weeks | Keep / mothball |

**Cadence target:** ~1 validation cycle per week, ~1 build per month. Build is the rare event, not the default.

---

## 5. Demand-mining engine (the capital equipment)

Lowers cost-to-truth across every bet; run weekly.

**Signals to hunt:**
- Repeated complaints about a specific workflow.
- "I currently use a spreadsheet / Zapier / three tools duct-taped together."
- "Does anyone know a tool that does X?" / "I'd pay for something that…"
- **Gold signal — negative reviews of *existing paid tools*.** Churn with money attached = a proven-to-pay buyer who's unhappy. Pre-qualified fundable gap.

**Where to mine:** niche subreddits & "what tools do you use" threads; indie/operator communities; **competitor review pages (G2, Capterra, Trustpilot, app-store reviews)** for adjacent paid tools.

**Process:** surface problems → apply hard gates → score survivors on the ROI screen → graduate anything clearing the gates + ranking well into a Stage-1 validation cycle.

---

## 6. Roles & working style

- **Founder** — CPTO: owns architecture, product, delivery; ships via AI coding agents (Claude Code, VS Code, GitHub); writes what/why tickets, not implementation. Stack: Cloudflare Workers, Supabase (Postgres/PostgREST, Edge Functions, RLS, pg_cron), Kit API, Ghost, Resend, Vercel, Expo/RN. Windows/PowerShell. No test coverage yet. **B2B strength (built for Thermondo).**
- **Claude** — switches hats as needed: McKinsey-style strategist, startup/product expert, CTO/CPTO. Runs mining passes and desk research, red-teams candidates, drafts briefs. Labels **confirmed/inferred/unknown**. The ROI screen is the shared language.

---

## 7. Kill-gates & metrics *(to finalise)*

- Stage 1: no demand signal by end of validation cycle → dies.
- Stage 3: no `[pre-agreed metric — e.g. N paying / N signups / N% activation]` within `[window]` → mothball.
- Portfolio guardrail: weekly micro-app timebox `[TBD hrs]`; POWER Kinds always has right-of-way.

*(Numbers to be set before the first build, not after.)*

---

## Appendix A — Runnable demand-mining prompt

> **Role:** Act as a demand-mining analyst + commercial strategist for a solo B2B/prosumer micro-app builder.
>
> **Target vertical:** `[NAME THE VERTICAL — e.g. "freelance bookkeepers", "Shopify agencies", "paid-newsletter operators"]`
>
> **Task:** Mine public sources (niche subreddits and "what tools do you use" threads; operator/indie communities; and G2/Capterra/Trustpilot/app-store reviews of tools these people already pay for) for fundable problems. Prioritise the **gold signal**: negative reviews of existing *paid* tools.
>
> **For each candidate problem, output:**
> 1. One-line problem statement + who feels it.
> 2. Evidence (paraphrased, with source type), labelled **confirmed / inferred / unknown**.
> 3. Existing workaround or tool being complained about.
> 4. **Hard gates:** payer? bundle-risk? reachable channel? (pass/fail each — fail any → mark DEAD).
> 5. **ROI screen (1–5 each):** Pain · Payer×WTP · Reachable-count · Durability // Build · Operating-drag · Acquisition · + Cost-to-truth note.
> 6. Computed ratio (for ranking only).
>
> **Then:** rank survivors, recommend the single best Stage-1 validation cycle and the exact cheapest probe to disprove it fastest.
