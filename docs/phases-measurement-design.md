# Phases 1 & 2 — Measurement Design & Build Options

*Companion to `micro-app-portfolio-brief.md` and `harvester-v0-ticket.md`.*

**Naming / mapping (keep consistent across docs):**
- **Phase 1 — Market-Scan** = the vertical scan (brief §4a / Stage −1). *Which pond?* Runs rarely, comparative across verticals.
- **Phase 2 — Product Evaluation** = the demand/product scan (brief §5 / Stage 1). *Is there a fundable product in this pond, and what specifically?* Runs per graduated vertical, deeper.

**Architecture note:** the build is the shared **connector layer** (Reddit · reviews · pricing · keyword-CSV). Each phase is a thin profile on top (`market_scan`, `product_eval`). Neither is "built first" — connectors are built once; both profiles are cheap configs. Used in order: Phase 1 → Phase 2.

**Always manual, any approach:** cross-vertical search volume, competitor web traffic (SimilarWeb), funding — all behind paid APIs → pasted as CSV/values. Everything else is automatable on free sources.

---

## Phase 1 — Market-Scan

**Decision it drives:** pick 1–2 verticals to move into Phase 2. Unit = a vertical. Output = one comparison row per vertical.

| Question | Metric(s) | Source | Auto / Manual |
|---|---|---|---|
| Enough monied buyers? | market/business-count stats; do paid tools already sustain here; avg competitor price | industry stats; competitor pricing pages | Manual (stats) · Auto (pricing) |
| Do they actively buy tools? | search vol for "[category] software" + "[competitor] alternative"; # tools in category | keyword tool; category listings | **Manual** (keyword) · Auto (listings) |
| Fragmented & bundle-safe? | # competitors + concentration; does a platform app-store already cover it | category listings; app stores | Auto |
| Reachable cheaply? | does a community exist + its size/activity; keyword CPC | Reddit/FB/Discord; keyword tool | Auto (community) · Manual (CPC) |
| Mine-able at all? | volume of public discussion / reviews present | Reddit/review presence check | Auto |
| Unfair wedge? | domain / channel / asset we hold | judgment | Manual (no tool) |

**Proposed instrument — `market_scan` profile:** free connectors produce community size, category review counts, app-store presence → comparison row; keyword CSV pasted in; a manual founder-access column. Timestamped snapshot per run.

**Alternatives:**

| Approach | Pros | Cons |
|---|---|---|
| Claude ad-hoc + paste | zero build; start today; flexible | sampled / non-reproducible; no dated panel; slow at scale; synthesis not auditable vs raw |
| **Built-light profile** (proposed) | reproducible free-signal pull; reusable connectors; diffable snapshots; cheap on shared plumbing | decisive signal (search vol) still manual; runs rarely → slow payback; minor upkeep |
| Paid SaaS (Ahrefs + SimilarWeb) | best data quality; no build | subscription cost; cross-tool manual assembly; not tailored to our rubric |

**Read:** build-light is reasonable (you want it; it's near-free on shared connectors) — but its edge over pure manual is *marginal*, because the decisive input is pasted regardless. Don't expect the Phase 1 tool to feel transformative.

---

## Phase 2 — Product Evaluation

**Decision it drives:** go / no-go on building a product in this vertical, and *which specific problem*. Unit = a problem/competitor within the vertical.

| Question | Metric(s) | Source | Auto / Manual |
|---|---|---|---|
| What specific problems? | complaint-thread counts on patterns + upvotes/depth; **gold signal = negative dated reviews of paid tools** | Reddit API; review source | Auto |
| Growing or dying? | dated complaint frequency; competitor review-count trend; search-vol trend | Reddit API; review source; keyword | Auto (reddit/reviews) · Manual (keyword trend) |
| Do they pay — how much? (WTP) | competitor pricing; Upwork/Fiverr price for the *manual* version; AppSumo price + sales | pricing fetch; marketplaces | Auto (partial) · Manual |
| Winning or dead? (demand-vs-dead) | competitor traffic trend; review-count trajectory; funding/headcount | SimilarWeb/Crunchbase; review source | Manual (traffic/funding) · Auto (reviews) |
| Bundle-risk? | dominant platform roadmap / app-store coverage | changelogs; app stores | Auto (partial) |
| Reach first buyers cheaply? | community reachable-count; ad CPC | Reddit; keyword | Auto (community) · Manual (CPC) |

**Proposed instrument — `product_eval` (depth) profile:** the `harvester-v0-ticket.md` build. Dated JSON, gold-signal tagging, demand-vs-dead flag per competitor.

**Alternatives:**

| Approach | Pros | Cons |
|---|---|---|
| Claude ad-hoc | zero build; today | **cannot produce trend or denominators — the core deliverable**; non-reproducible; sampled |
| **Built depth profile** (proposed) | dated panels (trend!); denominators; reproducible; auditable raw; repeats cheap on free APIs | build cost + upkeep; source-coverage bias unchanged |
| Paid social-listening (Brandwatch etc.) | broad coverage; polished | expensive; overkill for micro-scope; still needs interpretation; not rubric-tailored |

**Read:** **build.** This is the phase where a tool decisively beats manual — trend and denominators are the whole point, and no manual approach can fake them.

---

## Bottom line

- **Build the connectors once; ride both profiles on top.** Use Phase 1 → Phase 2.
- **Phase 2 build wins big** (trend + denominators are impossible by hand). **Phase 1 build wins little** (decisive input pasted either way) — build it because it's cheap and you want structure, not because it beats manual by much.
- **Manual residue in every scenario:** search volume, competitor traffic, funding → paste.
- Interpretation (demand-vs-dead, source-bias correction, wedge judgment) stays a human + Claude step in both phases. The tools make the measurement reliable; they don't make the judgment.
