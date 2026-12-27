# Royal Paths: A Feature Teardown for Royal Match

A personal product project exploring how to retain players who get stuck in the mobile game **Royal Match**.

It has two parts:
1. **[Feature teardown (PDF)](royal-paths-teardown.pdf):** Problem definition (1,000 App Store reviews from Turkey and the US), the *Jester's Circus* side path design, 900-coin pricing rationale, and A/B/C test plan.
2. **[A/B/C test notebook](royal_paths_abc_test.ipynb):** Experiment simulation and statistical analysis in Python on 138,000 simulated players (about 46,000 per group).

> **Note:** All players in the test are simulated. This project uses no Royal Match player data and is not affiliated with Dream Games.

---

## Research Question
Can a themed side path opening at the first hard level (Level 39) increase 30-day retention without lowering revenue per player by more than 5%?

## Simulation Results

| Check | Result | Reading |
| :--- | :--- | :--- |
| **30-Day Retention (B vs A)** | +0.85 percentage points (97.5% CI: +0.12 to +1.58) | Side path helps |
| **Revenue per Player (B vs A)** | +6.1% (95% CI: +0.5% to +11.8%) *(guardrail threshold: > -5%)* | Guardrail passes |
| **30-Day Retention (C vs B)** | +0.68 percentage points (97.5% CI: -0.05 to +1.41) | Decoration choice not proven |

* **Decision:** Launch **Variant B** (the side path with preset decorations).
* **Main lesson:** Staying longer adds only about **1.2%** to revenue on its own; most of the lift comes from stage sales. The side path pays off as long as one 900-coin stage replaces fewer than **~1.4** extra-move purchases, making substitution rate the first metric to watch in a live test.

![Simulated effect of the side path by player segment](results.png)

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook royal_paths_abc_test.ipynb
```

## Files

- `royal-paths-teardown.pdf`: feature idea, evidence and test plan
- `royal_paths_abc_test.ipynb`: assumptions, simulation, tests, segments and decision
- `results.png`: main chart
- `requirements.txt`: Python packages
