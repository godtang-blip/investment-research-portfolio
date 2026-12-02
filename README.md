# AI-Assisted Investment Research Portfolio

**Heesik Shin | Independent research | Work in progress | 2 December 2026**

Finance-led, human-directed research using AI-assisted implementation. This portfolio brings together equity screening and valuation, quantitative strategy validation, and controlled research automation. The objective is to turn investment hypotheses into reviewable evidence—not to claim proven alpha or a fully deployed autonomous investment platform.

## Start here

**[Interactive project portfolio (Korean)](https://godtang-blip.github.io/investment-research-portfolio/)** — Browser-based walkthrough of the asset management research system, operational evidence and financial product prototype. The interactive console replays selected records, not a live service.

[Detailed project evidence and limitations](portfolio/AUTONOMOUS_AI_ASSET_MANAGEMENT.md) · [HTML source](index.html)

| Document | Scope |
| --- | --- |
| [Integrated Investment Research Portfolio (EN, V1.1)](portfolio/AI_Assisted_Investment_Research_Portfolio_v1.1.pdf) | Eight-page overview of the research portfolio, evidence, contribution and limitations. |
| [Autonomous Quant R&D Portfolio (EN, V1.1)](portfolio/Autonomous_Quant_RD_Portfolio_EN_V1.1.pdf) | Detailed research infrastructure design, Phase 2B prototype evidence and governance. |
| [DB HiTek Equity Research Report (KO)](https://github.com/godtang-blip/ai-quant-asia-garp-research/blob/main/case-studies/db-hitek/db-hitek-equity-research-2026-11-20.pdf) | Fundamental research and valuation case; the published report concludes Watch. |

## Equity research: ranking, selection and final judgment

The Asia GARP screen ranks companies for **further investigation**, not for purchase. In the archived 19 November 2026 snapshot replay (vendor financials, `SNAPSHOT_REPLAY_NOT_LIVE`), **439 of 500 usable financial records** received a score out of 100.

| Rank | Company | Ticker | Score | Selection note |
|---:|---|---|---:|---|
| 1 | TSMC | 2330.TW | 80.55 | Highest score. No deep-dive research was performed on it. |
| 2 | DB HiTek | 000990.KS | 77.15 | Selected as the case study: existing watchlist name, 90% score coverage, testable capacity-expansion thesis. |

Only the top two rows are published; the ten-row source shortlist contains vendor data that cannot be redistributed. The score weights growth (25%), profitability (20%), valuation (25%), resilience (20%) and momentum (10%), excludes names below 65% metric coverage, and is **not calibrated to expected returns**.

**DB HiTek — final judgment: Watch, defer initiating a position.** Company disclosures cite Q3 2026 consolidated sales of KRW 403.4bn and operating profit of KRW 90.0bn; the report cites a KRW 68,500 close (20 November 2026). A conditional partial valuation produced KRW 59,458 / 67,254 / 73,851 per share (bear/base/bull), i.e. −13.2% / −1.8% / +7.8% against that close. No margin of safety was established, so no target price was set. Independent WACC and terminal-capex checks, subsidiary, non-controlling-interest and exchangeable-bond values, and primary-filing re-verification remain open. [Full case summary](https://github.com/godtang-blip/ai-quant-asia-garp-research/tree/main/case-studies/db-hitek) · [screening and DCF evidence](https://github.com/godtang-blip/ai-quant-asia-garp-research/blob/main/case-studies/db-hitek/screening_evidence.md)

## Selected research evidence

| Workstream | Evidence and status |
| --- | --- |
| [Asia GARP Research](https://github.com/godtang-blip/ai-quant-asia-garp-research) | Live listing discovery collected 16,629 unique security codes in five markets. A separate snapshot replay produced 439 scores from 500 usable records. Predictive validity and investment returns remain unverified. |
| [DB HiTek case study](https://github.com/godtang-blip/ai-quant-asia-garp-research/tree/main/case-studies/db-hitek) | Investigated utilization, product mix, capex and cash generation. Retained valuation reconciliation gaps and a Watch conclusion in the published report; no target price. |
| [Quantitative Research Portfolio](https://github.com/godtang-blip/quantitative-research-portfolio) | 21 synthetic execution-model tests passed; 24 paired frozen-input checks reproduced in private replay; 40 archived scenarios reconciled. The historical v5.3 reproduction failed tolerance, and independent holdout and full-period corrected results remain unverified. |
| [Autonomous Quant R&D](portfolio/Autonomous_Quant_RD_Portfolio_EN_V1.1.pdf) | Local Phase 2B prototype: 200 regression tests passed, 260 prior evaluation fingerprints preserved, two mock research cycles and four logistic models fitted on synthetic data. Only one of four economic evaluation folds met criteria; no strategy was promoted. |
| Paper-research infrastructure | Paper-only workflows are documented; adaptive BTC/USD prospective execution remains gated by data rights, pilots, reconciliation and explicit approval. No claim of live trading or validated investment performance. |

## Autonomous AI-Assisted Asset Management System — latest operational update

**29 November 2026 | Operational prototype; development ongoing**

The project connects investment research, controlled AI-assisted development, independent validation, paper operations and messaging-based monitoring. A separate financial research terminal explores potential user-facing applications of the research infrastructure. Early access has been offered to a small group, but repeat usage, customer demand and willingness to pay remain unverified.

| Milestone | Evidence and limitation |
| --- | --- |
| Operational monitoring | Latest Windows acceptance recorded 4/4 health and progress responses within three seconds; report access and two atomic replacements were verified. |
| Background development | Existing scheduled worker connected to 3 of 6 project scopes; three approved batches supplied. Reboot recovery is not yet verified. |
| Independent validation | Release report records 81 focused tests and 16/16 Docker reference cases for two BTC-related contracts. These are not evidence of a new native-model candidate or a production defect fix. Prior local-model review evidence is separately retained. |
| Current development bottleneck | All three new tasks require difficulty level 2; both approved local models are level 1. No new execution attempts or development reservations at the runtime check. A subsequent revision is in progress, not deployed. |
| Investment research | One existing historical development evaluation; no confirmed independent out-of-sample pass or newly promoted strategy. Repeated structurally duplicate hypotheses triggered a cooldown. |
| Overall operational acceptance | 4 PASS / 4 PENDING (one unsupported hosted-model check excluded). This is not a project completion percentage or investment performance measure. |

The next milestones are native-model execution and independent verification, continuing task discovery, authorized real-data research, paper-operation reporting integration, and user-activity-aware resource control. Source basis: private operating acceptance and runtime diagnostics dated 29 November 2026, release handoff and selected messaging records. No private source code, account details or credentials are published.

## Research approach

1. Define a financial question and the assumptions to test.
2. Specify data scope, model constraints and acceptance criteria.
3. Use AI-assisted implementation to execute and document experiments.
4. Review reproducibility, execution assumptions, costs and negative evidence.
5. Retain human control of risk and strategy approval; block insufficiently supported candidates.

## My contribution

I define research questions, system requirements, priorities, validation policy and risk limits; select research cases; review outputs; and retain responsibility for investment judgments. ChatGPT and Codex contributed substantially to implementation, analysis, debugging, tests and documentation. This is presented as finance-led research and AI-assisted project delivery, not independent professional software engineering experience.

## Current limitations and next milestones

- Close data-rights, survivorship-bias and independent out-of-sample validation gaps.
- Extend verified local AI integration and private notification delivery to the remaining project scopes; establish productive autonomous development, reboot recovery and prospective paper execution evidence before expanding operating approval.
- Deepen quantitative research and direct understanding of implementation logic.

The Phase 2B R&D metrics describe local synthetic testing; the latest operational metrics describe device-level acceptance and reference tests. Neither represents investment returns or an external audit. Private source code, strategy parameters, restricted data, account details and credentials are not included. This portfolio is independent research, not investment advice or a representation of institutional affiliation.
