# Portfolio simulation · results

*Generated on 03.12.2026 with `python scripts/simula_portafoglio.py`. All customer data are synthetic. Threshold fixed at **0.50** (calibrated by Utente 1: `results/calibration_report.md`). The books are the same as the API's `/stats`, so report, demo and deck show the same numbers.*

## 1. Numbers for the deck (Utente 4)

| What to say | Number | v6 | Source in this report |
|---|---|---|---|
| Alerts per protected client per year | **1.1** | ~1.5 | §2 |
| Confirmed by the trusted contact / escalated to the bank | **81% / 19%** | ~80% / ~20% | §2 |
| Cost to serve per client per year | **CHF 5.57** (range CHF 5.6–6.3) | CHF 7 | §2–3 |
| Bank's LTV/CAC, base scenario | **7.8×** | 7.4× | §5 |
| CAC payback, base scenario | **15 months** | 16 months | §5 |
| Fraud episodes stopped / fraud money protected | **87% / 95%** (synthetic data) | — | §2, §4 |

**Conclusion: the v6 numbers hold and the document does not need to change.** The simulated cost to serve (CHF 5.57, range CHF 5.57–6.35) is CHF 1.43 below the CHF 7 used in v6, so CHF 7 is a prudent figure and LTV/CAC can only improve. Say *"about CHF 7 per client per year, a prudent figure: the simulation of the whole process gives CHF 5.6"*.

How to present them:
- **The bank pays for trust, not for the money it saves.** Money protected benefits the client and the family (v6), so it is not the argument for the price.
- **Detection is measured on synthetic data, where frauds are easier to spot than in reality.** Say *"to be confirmed in the pilot"*. Do not present 96% as a promise.
- **The cost to serve is uncertain, but never critical.** In every scenario tested it stays between CHF 4 and 10, against a price of CHF 30 (§3). The assumption to measure first in a pilot is the share of clients with a power of attorney: public sources already suggest it is higher than the 15% used here.

## 2. Base scenario vs the pitch (document v6)

| Indicator | Simulation | v6 assumption |
|---|---|---|
| Alerts per client per year | **1.09** | ~1.5 |
| Confirmed by the trusted contact | **81%** | ~80% |
| Escalated to the bank | **19%** (conflict of interest: 6% of alerts) | ~20% |
| Bank cases per client per year | 0.21 | — |
| Cost to serve per client per year | **CHF 5.57** | CHF 7 |
| Fraud episodes caught | **87%** | — |
| Fraud money protected (stopped from the first pause on) | **95%** | — |

By threat (episodes caught and money protected):

| money protected · abuso_interno | episodes caught · abuso_interno | money protected · bonifico_estero | episodes caught · bonifico_estero | money protected · truffa_esterna | episodes caught · truffa_esterna |
|---|---|---|---|---|---|
| 95% | 96% | 100% | 100% | 93% | 79% |

## 3. Robustness and sensitivity

**Robustness.** The base scenario repeated on two other sets of simulated books (900 + 1,800 customers each):

| scenario | alerts/client/year | to the bank | cost to serve CHF | fraud episodes caught | fraud money protected |
|---|---|---|---|---|---|
| Base (books used by the API) | 1.09 | 19% | 5.57 | 87% | 95% |
| Base, book set 2 | 1.12 | 21% | 5.91 | 91% | 97% |
| Base, book set 3 | 1.22 | 21% | 6.35 | 85% | 95% |

Range: **1.09–1.22 alerts per client per year, 19%–21% to the bank, cost to serve CHF 5.57–6.35.**

**Sensitivity**, with the same threshold and one assumption changed at a time:

| scenario | alerts/client/year | to the bank | cost to serve CHF | fraud episodes caught | fraud money protected |
|---|---|---|---|---|---|
| Base | 1.09 | 19% | 5.57 | 87% | 95% |
| Large legit cash withdrawals: 1/year (base 2) | 0.96 | 20% | 5.22 | 88% | 96% |
| Large legit cash withdrawals: 4/year | 1.38 | 20% | 6.60 | 86% | 94% |
| Legit transfers abroad: 1.5/year (base 0.5) | 2.08 | 22% | 9.82 | — | — |
| Bank antifraud false positives: 1/year (base 0.3) | 1.81 | 22% | 8.67 | — | — |
| Contacts not answering in 30 min: 5% (base 15%) | 1.09 | 11% | 4.32 | — | — |
| Contacts not answering in 30 min: 30% | 1.09 | 33% | 7.72 | — | — |
| Customers with a POA holder: 30% (base 15%) | 1.13 | 26% | 6.90 | — | — |
| Customers with a POA holder: 40% | 1.13 | 31% | 7.64 | — | — |
| Bank review cost per case: CHF 10 (base 15) | 1.09 | 19% | 4.53 | — | — |
| Bank review cost per case: CHF 25 | 1.09 | 19% | 7.66 | — | — |

![What moves the cost to serve](figures/cost_to_serve_drivers.png)

**Reading.** Two things drive the cost to serve:
- **How many cases go to the bank** (CHF 15 each, against CHF 0.50 for a notification to the contact):
  - contacts who do not answer: CHF 7.72 if 30% of them do not answer;
  - clients with a power of attorney: CHF 6.90 at 30% and CHF 7.64 at 40%. Public sources suggest 20%–40% (`calibration_report.md`), so this is the risk most likely to materialise.
- **How often legitimate clients do something unusual:** transfers abroad, or flags from the bank's antifraud. These are the largest single effects, but there are no public data on them. Only a pilot can measure them.

Even in the worst case tested (CHF 9.82) the cost to serve stays far below the price (CHF 30 per client per year).

## 4. Fraud amounts from the sources, and the cash-limit lever

| scenario | alerts/client/year | to the bank | cost to serve CHF | fraud episodes caught | fraud money protected |
|---|---|---|---|---|---|
| Base | 1.09 | 19% | 5.57 | 87% | 95% |
| Fraud amounts from the public sources | 1.09 | 19% | 5.57 | 97% | 99% |
| Agreed cash limit: CHF 2,000 | 1.09 | 19% | 5.56 | 87% | 95% |
| Agreed cash limit: CHF 5,000 | 0.96 | 19% | 5.12 | 80% | 93% |

- **Amounts from the public sources** (shock-call scams with a median of CHF 25,000; larger POA abuse): the engine stops 97% of the episodes instead of 87%. The base case uses smaller amounts on purpose, so the pitch figures are a **lower bound**.
- **Agreed cash limit** (optional lever): at sign-up the client agrees that their own cash withdrawals below a limit never cause a pause. Withdrawals by a POA holder and the bank's antifraud flags stay covered.
  - CHF 2,000: 1.09 alerts and CHF 5.56, with 87% of episodes caught.
  - CHF 5,000: 0.96 alerts and CHF 5.12, with 80% of episodes caught.

  The saving is small: at most CHF 0.45 per client per year. Clients' own cash withdrawals below CHF 2,000 almost never cause a pause anyway, while at CHF 5,000 some small scams get through. **We do not recommend it as the default.** Keep it as an option for clients who withdraw a lot of cash and find the pauses annoying.

## 5. Effect on the unit economics of a typical bank (v6, page 3)

Same adoption, price and CAC as v6; only the cost to serve changes (simulated: CHF 5.57; prudent scenario +CHF 1, as in v6).

| business scenario | contribution/client v6 | contribution/client simulated | LTV/CAC v6 | LTV/CAC simulated | CAC payback months v6 | CAC payback months simulated |
|---|---|---|---|---|---|---|
| prudente | 16.00 | 17.43 | 1.60 | 1.70 | 75.00 | 68.80 |
| base | 23.00 | 24.43 | 7.40 | 7.80 | 16.30 | 15.30 |
| ottimistico | 23.00 | 24.43 | 23.00 | 24.40 | 5.20 | 4.90 |

## 6. How to read these results

- **Scope (revised 03.12.2026).** Sentinel can hold cash withdrawals and transfers to new or foreign accounts. A safe deposit box visit is never held (access is already protected): it only raises the score of a cash withdrawal on the same day. Card payments are left to the bank's card antifraud, so they never raise a Sentinel alert.
- **Where alerts come from.** New payees and transfers abroad, very large cash withdrawals (more likely right after a safe deposit box visit), and the bank's own antifraud flags. Each is an assumption on behaviour that only a pilot with a bank can confirm.
- **What drives the cost to serve.** Cases escalated to the bank: contacts who do not answer in 30 minutes and conflicts of interest (the contact holds a power of attorney).
- **Detection is high on synthetic data.** Small scams (a few thousand francs) are the ones that slip through. With real, subtler fraud the rate will be lower.
- **What only a pilot can measure:** large legitimate counter withdrawals, response time of contacts, real share of POA holders. Sources and the fraud prevalence (1%) are discussed in `results/calibration_report.md`.

## Method

- **Threshold:** fixed at 0.50.
- **Operational load:** 3 books × 300 seniors at an assumed fraud prevalence of 1% (clients with a material fraud episode a year) (seeds 100–102).
- **Fraud stopped:** 6 books × 300 seniors with frauds oversampled to 30% (seeds 0–5).
- **Two years per customer:** year 1 teaches the engine their habits, year 2 is counted.
- **Routing:** every paused operation is routed with `workflow.destinazione_finale`, with 15% of contacts not answering within 30 minutes. When the contact answers, they confirm legitimate operations and stop real frauds; a stop is not a veto, so those cases also go to the bank's review (`workflow.esito_contatto`).
- **Service costs:** CHF 0.50 per notification, CHF 15 per bank review, CHF 2 platform cost per client per year.

These are the same books used by the API's `/stats` and by `notebooks/calibrazione.ipynb`.
