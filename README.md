# Royal Paths: A Feature Teardown for Royal Match

A personal product project exploring how to retain players who get stuck in the mobile game **Royal Match**.

It has two parts:
1. **[Feature teardown (PDF)](royal-paths-teardown.pdf):** Problem definition (1,000 App Store reviews from Turkey and the US), the *Jester's Circus* side path design, comparison with Royal Match's current events and teams, 900-coin pricing rationale, and A/B/C test plan.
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
* **Does it halve the price of moves?** For a player who uses both packs, yes: 450 coins per pack instead of 900. Revenue still rises as long as a stage replaces fewer than **~1.4** purchases out of a possible 2. If it replaced both, revenue would fall by about 10%. This rests on my assumptions.
* **Limit of the test for C:** I assumed a small true gain of 0.3 points for player choice, and this sample was too small to find it (11% of 500 repeated tests did). A real test would need about 516,000 players per group for C.

## How It Differs from Current Events

Hidden Temple and Magic Cauldron also open at level 39, but players earn their pickaxes and elixirs by beating levels, so progress can slow when they are stuck. Royal Paths needs no win on the main path, and it gives extra moves to return with. The teardown compares it with teams and four events.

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
