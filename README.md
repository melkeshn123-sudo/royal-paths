# Royal Paths: Keep Players, Bring Them Back

A personal product project on the mobile game **Royal Match**. It looks at two moments: when players get stuck, and after they have left.

| Goal | Idea | Test |
| :--- | :--- | :--- |
| Keep stuck players | A themed side path that opens at the first hard level (level 39) | Test 1 |
| Bring back players who left | One of their finished rooms in a playful mess, with 500 coins to collect | Test 2 |

1. **[Feature teardown (PDF)](royal-paths-teardown.pdf):** the problem in 1,000 App Store reviews from Turkey and the US, both ideas, a comparison with current events and teams, pricing and test plans.
2. **[Test notebook](royal_paths_abc_test.ipynb):** both A/B/C tests, simulated and analysed in Python.

> **Note:** All players in the tests are simulated, and the results depend on my assumptions. This project uses no Royal Match player data and is not affiliated with Dream Games.

---

## Test 1: Does the side path keep players?

138,000 simulated players. A: today's game. B: side path with preset decorations. C: side path with decorations the player chooses.

| Check | Result | Reading |
| :--- | :--- | :--- |
| **30-day retention, B vs A** | +0.85 points (97.5% CI: +0.12 to +1.58) | Side path helps |
| **Revenue per player, B vs A** | +6.1% (95% CI: +0.5% to +11.8%), limit: -5% | Guardrail passes |
| **30-day retention, C vs B** | +0.68 points (97.5% CI: -0.05 to +1.41) | Choice not proven |

**Decision:** launch B.

* **What drives revenue:** staying longer adds only about 1.2%. Most of the gain comes from stage sales, as long as one 900-coin stage replaces fewer than about 1.4 extra-move purchases out of a possible 2.
* **Limit for C:** I assumed a gain of 0.3 points for player choice. This sample was too small to find it, and a real test would need about 516,000 players per group.

![Simulated effect of the side path by player segment](results.png)

## Test 2: Does the messy room bring players back?

135,000 simulated players who have been away for 14 days. A: plain message. B: 500 coins at once. C: 10 items to tidy in a finished room, 50 coins each.

| Check | Result | Reading |
| :--- | :--- | :--- |
| **Active 7 days later, C vs A** | +0.77 points (97.5% CI: +0.55 to +0.98) | Room helps |
| **Active 7 days later, C vs B** | +0.28 points (97.5% CI: +0.05 to +0.51) | Room adds to the coins |
| **Paid coins per player, C vs A** | +12.7% (95% CI: -19.4% to +44.7%), limit: -5% | Guardrail not clear |

**Decision:** do not launch to everyone yet. Start with a small share of players, keep a group without the room and watch paid coins for longer. Few returning players pay, so this test cannot rule out a large drop.

![Simulated effect of the messy room on returning players](results_returning_players.png)

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook royal_paths_abc_test.ipynb
```

## Files

- `royal-paths-teardown.pdf`: both ideas, evidence and test plans
- `royal_paths_abc_test.ipynb`: assumptions, simulations, tests and decisions
- `results.png`: main chart of test 1
- `results_returning_players.png`: main chart of test 2
- `requirements.txt`: Python packages
