# Demo run: Trial-to-paid decline in invoicing SaaS (v1.5.1)

> The current demo. Run on 7 December 2026 on a clean install, Claude Code, autopilot. The Russian run — [[Demo-Runs]].

**The product lead's request, verbatim:** “A B2B invoicing SaaS for small creative agencies: fewer trial accounts convert to paid plans than a year ago. We need to understand why, decide what to change in the product and pricing, and what to tell prospects.”

| Metric | Value |
|---|---|
| sources | 16 |
| claims, 18 of them facts | 54 |
| six options, including wind down | A–F |
| red-team objections changed the options | 10 |
| choice: billing-cycle trial behind a gate | B |
| quality review, 0 errors | 70/100 |

## 12 steps

1. **Brief** (`pfs step intake`) — [00_brief.md](https://strategyproduct.ru/assets/docs/invoicing/steps/00_brief.md). A vague request became a testable question: has trial-to-paid fallen because of who signs up (mix), what they experience in the trial (activation) or how the price compares (value), and what should change in product, pricing and messaging. **Pause: a person confirms the brief.**
2. **Sources** (`pfs step sources`). 16 open sources: trial conversion benchmarks, competitor price pages and price-change notes, European e-invoicing mandates, agency invoicing guides and reverse-trial case studies. Each got a card, a date and a SHA-256 hash.
3. **Research** (`pfs step research`) — [01_research_plan.md](https://strategyproduct.ru/assets/docs/invoicing/steps/01_research_plan.md). A plan built from the questions that could change the decision. 54 claims with a kind and an evidence grade; guesses are never stored as facts.
4. **Segments** (`pfs step discovery`) — [02_situation.md](https://strategyproduct.ru/assets/docs/invoicing/steps/02_situation.md). Small creative agencies of about 2–25 people are the core segment; solo freelancers are treated as a mix effect; EU agencies under e-invoicing mandates are an emerging segment.
5. **Situation** (`pfs step situation`) — [02_situation.md](https://strategyproduct.ru/assets/docs/invoicing/steps/02_situation.md). Open sources do not support “we became too expensive”: incumbents raised prices in 2025–2026. Free tools now cover basic invoicing, and specialists sell the agency billing job. Six named gaps, with the cost of closing each.
6. **Options and red team** (`pfs step options`) — [03_options.md](https://strategyproduct.ru/assets/docs/invoicing/steps/03_options.md). Six genuinely different options, including keeping things as they are and winding down. The red team raised 10 objections that changed the options: a 14-day trial existed last year too, so a diagnostic gate was added, and success is measured as paid accounts per visitor, not the trial rate.
7. **Choice** (`pfs step choice`) — [03_options.md](https://strategyproduct.ru/assets/docs/invoicing/steps/03_options.md). Option B behind a two-week diagnostic gate that also decides between B and E. The recommendation names the findings that would switch it to E, C or D. **Pause: a person picks the option.**
8. **Strategy** (`pfs step strategy`) — [04_product_strategy.md](https://strategyproduct.ru/assets/docs/invoicing/steps/04_product_strategy.md). Product strategy with a roadmap, economics and conscious trade-offs; communication strategy with one line: “Get paid for every retainer and milestone — without chasing, and without leaving your accounting software.”
9. **Validation plan** (`pfs step validation`) — [06_validation_plan.md](https://strategyproduct.ru/assets/docs/invoicing/steps/06_validation_plan.md). A diagnostic gate and two hypotheses, each with the expected change, baseline, deadline, counter-metrics and a decision rule, plus 10–15 lost-trial interviews.
10. **Quality review** (`pfs step review`) — [07_quality_review.md](https://strategyproduct.ru/assets/docs/invoicing/steps/07_quality_review.md). Automatic checks and an independent evidence auditor: 70 of 100, 0 errors, 15 warnings explained (brief defaults and hypotheses to test).
11. **Decision** (`pfs step decision`). Decision D001 accepted by the CPO: paid agency accounts per 1,000 trial starts from 80 to 91–102 by 1 July 2027, prices for existing customers unchanged, four commitments with owners and dates. **Pause: a person approves the decision.**
12. **Final package** (`pfs finish`). One command, pfs finish, built the Gate 1 six-pager (MD, DOCX, PDF), the full report, Excel models, a roadmap and a deck. Monitoring of commitments runs only on request.

## Weighted option scores

| | Option | Score |
|---|---|---|
| A | Keep as is | 2.8 |
| **B** | Agency billing-cycle trial and positioning | 3.3 |
| C | Reverse trial with a limited free tier | 2.3 |
| D | Card-required (opt-out) trial | 3.1 |
| E | Qualify acquisition (fix the mix) | 3.1 |
| F | Wind down the direction | 1.6 |

## Decision D001 commitments

- **K1** Diagnostic gate: cohort split, paid-invoice funnel, e-invoicing audit, price check — Head of Analytics, 22 Jan 2027
- **K4** 10–15 lost-trial interviews — Product lead, 29 Jan 2027
- **K2** A/B of agency onboarding and billing-cycle trial — Product lead, Activation, 1 Mar 2027
- **K3** Agency landing pages; cut free-invoice keywords — Head of Marketing, 15 Mar 2027

## What the committee got

- [Gate 1 six-pager](https://strategyproduct.ru/assets/docs/invoicing/SIX_PAGER.pdf)
- [Six-pager DOCX](https://strategyproduct.ru/assets/docs/invoicing/SIX_PAGER.docx)
- [Full report](https://strategyproduct.ru/assets/docs/invoicing/REPORT.docx)
- [Unit economics](https://strategyproduct.ru/assets/docs/invoicing/unit_economics.xlsx)
- [Market sizing](https://strategyproduct.ru/assets/docs/invoicing/market_sizing.xlsx)
- [Growth model](https://strategyproduct.ru/assets/docs/invoicing/growth_model.xlsx)
- [Roadmap](https://strategyproduct.ru/assets/docs/invoicing/roadmap.xlsx)
- [Deck](https://strategyproduct.ru/assets/docs/invoicing/deck.html)

The whole project: [projects/trial-to-paid-decline-in-invoicing-saas](https://github.com/Fighter90/product-factory-strategist-agent/tree/main/projects/trial-to-paid-decline-in-invoicing-saas) · walkthrough on the site: https://strategyproduct.ru/en/demo.html
