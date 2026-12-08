# From “Declined” to “Approved”

**Improving first-purchase activation for new Buy Now, Pay Later (BNPL) users in the UAE**

An end-to-end product management case study: problem framing, user research, competitive analysis, data analysis, prioritization, a PRD with designed screens, and an A/B test plan.

> Independent concept project. Not affiliated with any company mentioned. Analysis uses survey responses and simulated data.

![The five designed screens: checkout, recovery screen, explanation sheet, order complete, risk-check decline](images/screens_overview.png)

---

## The problem

New BNPL users in the UAE are often declined at their first checkout. A survey of UAE BNPL users found that **7 of 9 declined users completed the purchase with another payment method**; only 1 gave up. The customer isn’t lost, but the BNPL provider loses the sale, and the user learns the app can’t be relied on when it matters.

## Key findings

| Finding | Evidence |
| --- | --- |
| A decline loses the sale, not the shopper | 7 of 9 declined users paid another way |
| Declines come from reasons users can’t see | 6 of 9 users who knew their limit were still declined |
| A larger upfront payment saves the sale but costs trust | 6 of 9 offered it accepted; 2 weren’t sure why it was asked |
| New residents are hit hardest | 65% decline rate vs 39% for established residents (simulated) |

## The solution: a decline recovery screen

When an order is above what can be approved, the app shows the approved amount and offers to complete the order by paying the difference upfront, with a one-line explanation. Risk-check declines get clear next steps without revealing the reason.

- Shows what can be approved, never the risk factors behind it
- Offers the upfront payment only when it is 60% of the cart or less
- Keeps “Remove an item” and “Pay another way” as visible as the main option
- The user never owes more than the approved amount, so credit risk stays the same by design

## Results (simulated)

| Metric | Baseline | With the recovery screen |
| --- | --- | --- |
| 7-day first-purchase activation (primary) | 45.2% | 54.7% |
| Decline recovery on BNPL (secondary) | 29.2% | 57.4% |
| Late first instalment (guardrail) | 2.9% | 2.8% |
| Decline-related support contacts per 1,000 users (guardrail) | 15.2 | 8.8 |

Target: **+5 points** in activation. Across 12 combinations of the uncertain assumptions, the lift ranged from +3.1 to +14.6 points.

---

## What’s in this repository

```
├── README.md
├── docs/
│   ├── 01_Project_Brief.pdf
│   ├── 02_Research_Synthesis.pdf
│   ├── 03_Competitive_Analysis.pdf
│   ├── 04_Mixpanel_Baseline_Funnels.pdf
│   ├── 05_Ideation_and_Prioritization.pdf
│   ├── 06_PRD_Decline_Recovery_Screen.pdf
│   ├── 07_Designed_Screens.pdf
│   ├── 08_Experiment_Plan.pdf
│   └── Case_Study_Deck.pdf
├── analysis/
│   ├── bnpl_data_analysis.ipynb
│   ├── bnpl_users.csv
│   ├── bnpl_events.csv
│   └── import_to_mixpanel.py
└── images/
    ├── screens_overview.png
    └── recovery_screen.png
```

| Document | What it covers |
| --- | --- |
| [Project Brief](docs/01_Project_Brief.pdf) | Context, problem statement, target users, hypotheses, primary metric, guardrails, scope, and how the brief changed after research |
| [Research Synthesis](docs/02_Research_Synthesis.pdf) | Survey findings, 3 key insights, 2 personas, journey maps and “How might we” questions |
| [Competitive Analysis](docs/03_Competitive_Analysis.pdf) | How Tabby and Tamara handle spending limits, declines and upfront payments, from public sources |
| [Mixpanel Baseline Funnels](docs/04_Mixpanel_Baseline_Funnels.pdf) | Activation and checkout funnels rebuilt in Mixpanel from the simulated events |
| [Ideation and Prioritization](docs/05_Ideation_and_Prioritization.pdf) | 8 solution ideas scored with RICE, the chosen solution, and why the others were not chosen |
| [PRD](docs/06_PRD_Decline_Recovery_Screen.pdf) | Goals, success metrics, 5 user stories with Given/When/Then acceptance criteria, requirements, edge cases, analytics events, dependencies, user flow and release plan |
| [Designed Screens](docs/07_Designed_Screens.pdf) | 5 mockups: checkout, recovery screen, “Why more today?” sheet, order complete and risk-check decline, with the reasoning behind each |
| [Experiment Plan](docs/08_Experiment_Plan.pdf) | A/B test design, sample size and duration, decision rules, risks and a simulated readout |
| [Case Study Deck](docs/Case_Study_Deck.pdf) | The full story in 14 slides |
| [Data Analysis Notebook](analysis/bnpl_data_analysis.ipynb) | Simulation, baseline metrics, funnel, opportunity sizing, sensitivity check, sample size and simulated A/B readout |

---

## Method

1. **Problem framing:** a project brief with hypotheses and success metrics.
2. **User research:** a 5-question survey of 17 people in the UAE (14 BNPL users after removing non-users).
3. **Synthesis:** insights, personas and journey maps. Two hypotheses were reframed and one was not supported, which changed the problem statement.
4. **Competitive analysis:** public help pages, terms and partner case studies of the two leading UAE BNPL apps.
5. **Data analysis:** 10,000 new users simulated in Python, with every assumption tied to the survey or public information, then loaded into Mixpanel.
6. **Prioritization:** RICE scoring of 8 ideas, with reach from the simulated data.
7. **Definition:** a PRD, user flow and designed screens.
8. **Validation plan:** an A/B test with a pre-registered sample size, guardrails and decision rules.

## Running the notebook

```bash
pip install pandas numpy matplotlib
jupyter notebook analysis/bnpl_data_analysis.ipynb
```

The notebook regenerates the dataset (fixed random seed), recalculates every metric in the documents, and writes `bnpl_users.csv` and `bnpl_events.csv`.

`import_to_mixpanel.py` loads the events into a Mixpanel project through its Import API. It asks for credentials at run time; never commit them to the repository.

## Tools

Python (pandas, NumPy, matplotlib) · Mixpanel · Google Forms · Claude (research, drafting and design support)

## Limitations

- The survey sample is small (14 BNPL users): results show patterns, not precise rates.
- All funnel and experiment figures come from a simulation, not company data. Their purpose is to show how the problem would be measured and how a decision would be made.
- Competitors’ approval models are not public; the comparison covers only what each company discloses.

---

**Author:** [ASMAA ADEL ] · [LinkedIn](https://www.linkedin.com/in/asmaa-adel-44435a204/)
