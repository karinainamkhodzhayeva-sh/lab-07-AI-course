# JUSTIFICATION — which route, and why

## 1. What was held identical

I wrote three functions: `bellman_backup`, `epsilon_greedy` and `q_update`. The shop, the drivers, the sweep and the scoring were supplied. Both checks passed. They only test small cases, so they do not prove that Q-learning converges. For that I rely on the results below.
 
All three routes used the same shop, γ = 0.95, the same scoring rule (exact expected return from stock 5 in an endless shop) and the same ten seeds (0–9). One thing was not equal: days. In Parts 3 and 4b the sweep used 33,000 days, Q-learning 100,000, and value iteration 0. Part 4c fixes this by giving both the same budget.

## 2. Why each route behaves as it does

Value iteration repeats the Bellman optimality backup until the values stop changing. I expected the exact optimum, and what I got: 386 sweeps, score 8,460.2 tenge, policy "order up to 4 when stock ≤ 3". It needs the table P and R, so it cannot be used if the manager does not have them.
 
Q-learning learns from single days and needs every order to be tried often and the step size to shrink. There is I expected a good but not perfect policy that differs between seeds. There are results: mean regret 39.2 (sd 41.5) at fee 0 and 86.2 (sd 108.2) at fee 200. It breaks down if it never explores (ε = 0). I did not test that.
 
The sweep tries each "order up to S" rule and keeps the best. It can only find rules of that form. Without a fee the best policy is of that form, so I expected zero regret, and got it (level 4 in all ten seeds). With a fee the best policy is "order only when stock is low, then order a lot" (order up to 6 when stock ≤ 2), such a strategy cannot be expressed through a rule with a fixed target S level. Here there is a “regret” that cannot be eliminated by simply increasing the number of days of training.

## 3. What was measured
All numbers: γ = 0.95, ten seeds, default settings (α = 0.5, half-life 50, ε = 0.2, unchanged), 30 sweep episodes per level.
 
| shop | route | mean score | sd | regret | days | backups |
|---|---|---|---|---|---|---|
| fee 0 | sweep | 8,460.2 | 0.0 | 0.0 | 33,000 | 0 |
| fee 0 | value iteration | 8,460.2 | 0.0 | 0.0 | 0 | 25,476 |
| fee 0 | Q-learning | 8,421.0 | 41.5 | 39.2 | 100,000 | 100,000 |
| fee 200 | sweep | 5,082.2 | 0.0 | 983.3 | 33,000 | 0 |
| fee 200 | value iteration | 6,065.5 | 0.0 | 0.0 | 0 | 24,882 |
| fee 200 | Q-learning | 5,979.3 | 108.2 | 86.2 | 100,000 | 100,000 |
 
Same days, fee 200 (mean regret; the sweep used more than the budget at 1,000 and 3,000 days, namely 2,200):
 
| days | Q-learning | Q worst seed | sweep | sweep worst seed |
|---|---|---|---|---|
| 1,000 | 641.8 | 1,424.8 | 1,004.2 | 1,192.5 |
| 3,000 | 351.4 | 747.6 | 1,004.2 | 1,192.5 |
| 10,000 | 204.6 | 687.3 | 1,004.2 | 1,192.5 |
| 30,000 | 46.2 | 135.5 | 983.3 | 983.3 |
| 100,000 | 86.2 | 373.9 | 983.3 | 983.3 |

I choose 200 in Part 4a the best order-up-to rule lost 54.3 tenge at fee 50, 352.1 at fee 100 and 983.3 at fee 200. At 200 the loss is clear, but the shop still makes sense.
 
Why regret and the same seeds: a fee can push scores below zero, and regret simply says "how far from the best possible". The same seeds mean that differences between routes are not luck of the demand.

## 4. The choice, and what would reverse it

If the manager has the table, use value iteration: exact, zero days, regret 0.0 in both shops.
 
If the manager only has past days, use Q-learning when there is a delivery fee. At fee 200 its mean regret was lower than the sweep's at every budget (for example 46.2 against 983.3 at 30,000 days). The sweep never gets below 983.3. The cost is days: 30,000 days is more than 80 years of a real shop, so this only works with a simulator or lots of records.
 
What would reverse this recommendation:
- No fee: the sweep already has regret 0.0 and is simpler. I would use it.
- Very few days: at 1,000 days Q-learning's worst seed (1,424.8) is worse than the sweep's worst (1,192.5). A careful manager might prefer the sweep.
- A table becomes available: then value iteration. I did not test a table estimated from data.

## 5. What this comparison cannot settle

- Ten seeds and two shops (fee 0 and fee 200). Other fees and other demand might change the ranking.
- I kept α, half-life and ε at their defaults, so I do not know how much they matter.
- Some differences are within the spread. Q-learning at 30,000 days (46.2, sd 40.5) and at 100,000 days (86.2, sd 108.2) cannot be told apart, so I do not claim that more days is worse.
- The shop is synthetic and the scoring uses the true model.
 
To make the ranking more reliable: run more seeds (50 or more), try other fees, and vary α and ε. This makes me sure about "value iteration if you have the table" and "the sweep is not enough once there is a fee", and less sure about the exact budget where Q-learning pays off.

## 6. AI-use declaration

I  used Cloud code for the explanation of the task, what i need to do and etc, also edit the results tables for part 3
