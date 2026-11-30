# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems

I divided the task into five clear parts:

**1. Store modeling.**
This block is the store itself. Every day we see the current balance of the goods on the shelf, place an order, observe the random demand from buyers and calculate the profit per day. Depending on the method used, this module either performs step-by-step simulation (day by day) or provides exact P transition probabilities and expected R rewards. 

**2. Policy-finding routes**
This covers the three ways to get an ordering strategy. The order-up-to sweep tests different target shelf levels through simulation and picks the best one. Value iteration uses the exact P and R tables to compute the optimal policy directly. Q-learning interacts with the shop one day at a time and updates its action values from experience without ever seeing the tables.


**3. Unified assessment system and regret calculation.**
After the method has formed a strategy, an assessment of its effectiveness is carried out. Each strategy is assessed based on the mathematical expectation of discounted income, starting from the initial stock (5 units) in an infinitely functioning store (with a discount rate of gamma = 0.95). The difference between the optimal indicator and the result of a particular method determines the amount of "regret" expressed in tenge.

**4. Experiments using different random initial values (SEEDS) and changing the store conditions.** 
To assess the reliability of each method, stochastic algorithms are tested for ten different fixed initial values of the random number generator (SEEDS). This block also provides for a change in the conditions of the store: a fixed shipping cost is entered for each order. Also, a comparison of the effectiveness of Q-learning and the enumeration method is carried out when the total number of days is limited (from 1,000 to 100,000).

**5. Saving results.**
At the final stage, all the estimates received, the data on the different initial values and the number of steps, are written to the Results.json file, which allows you to save the results for subsequent inclusion in the report. 
 
Checking for completeness and lack of duplication: comparing the description of the problem with the five selected stages, check that nothing is missed: Store modeling (1), search for strategies using three approaches (2), their assessment according to a single rule (3), checking the sensitivity to the cost of delivery, daily budgets and initial values of the random number generator (4), as well as the preservation of results (5). There is no duplication, since each stage has its own specific task. For example, approaches to the search for strategies only form the decision-making rule, but do not evaluate them. 

It would be possible to combine the search for strategies (2) and their assessment (3) so that each approach calculates the final indicator directly in the process. However, I decided to leave them separate as Q-learning and enumeration (sweep) methods rely on 100-day episodes containing random "noise". Assessment of the assessment stage in a separate block ensures that after the training is completed, each strategy will be evaluated by the same formula free from the influence of random factors.

## 2. Inputs, outputs and data flow
1. Store modeling
- Inputs: The shop parameters from Lecture 11.1 (shelf capacity, selling price, unit cost, holding cost, shortage penalty, starting stock of 5, 100-day episode length, demand distribution) plus the optional fixed delivery fee.
- Outputs: Either an interactive shop environment that steps forward day by day, or the exact transition probability table P and reward table R for every valid stock-and-order pair.
- Invalid inputs: If costs are negative, probabilities do not add up to 1, or an order exceeds the remaining shelf space, the shop should reject the input immediately instead of running with broken numbers.

2. Policy-finding routes
- Inputs:
  - Order-up-to sweep: Access to the shop simulator, discount factor gamma, number of episodes to test, and a random seed.
  - Value iteration: The exact P and R tables, valid action limits, and gamma.
  - Q-learning: Access to the shop simulator, total number of days allowed, a random seed, exploration rate epsilon, and a decaying step size alpha.
- Outputs: A deterministic ordering policy mapping every possible stock level (0 to 10) to an order size, along with the cost of finding it (days used, number of updates, and runtime).
- Failures and unusable results: If value iteration fails to settle within a reasonable number of sweeps, it should stop and raise an error rather than loop forever. If any route tries to output a policy that orders more than the shelf can hold, the validator should reject it.

3.Unified assessment system and regret calculation.
- Inputs: The shop parameters, a candidate policy from one of the routes, and gamma = 0.95.
- Outputs: The exact expected discounted return in tenge and the regret compared to value iteration.
- Failures: Since the scoring rule assumes an endless shop, gamma must be strictly below 1. If gamma is 1 or higher, the infinite sum will not converge and scoring should fail with an error.

4. Experiments across seeds and shop changes
- Inputs: The base shop and the modified shop with a delivery fee > 0, the list of 10 seeds, and the list of day budgets (1,000 to 100,000).
- Outputs: Summary tables showing mean score, standard deviation, min, max, and mean regret across the 10 seeds for each route and budget.
- Failures: Running on fewer than two seeds makes it impossible to measure spread, so the experiment runner should require at least two seeds. Also, if a day budget is too small for the sweep to test every level properly, it should enforce a minimum number of episodes and report the actual days spent.

5. Saving results
- Inputs: All metrics from the baseline shop, the delivery-fee shop, and the budget comparison.
- Outputs: A results.json file and a check confirming all required parts ran.
- Failures: If any student function is still unfinished or fails its sanity checks, this step should flag what is missing rather than silently saving incomplete data.

Data flow order:
First, the shop parameters set up the store rules. Those rules then feed the exact P and R tables into value iteration, while feeding simulated days into the order-up-to sweep and Q-learning. Next, all three routes pass their finished policies to the scoring module to get exact tenge scores and regret values. The experiment runner repeats this pipeline across 10 seeds, first on the original shop and then with the delivery fee and day budgets. Finally the saver writes those aggregated numbers into results.json.

## 3. Constraints, assumptions and the reason for the split

Constraints on each part:
- Information boundaries: Value iteration can use the exact P and R tables, so it uses zero simulated days. Both the sweep and Q-learning are banned from seeing P or R and must rely strictly on sampled days from the simulator.
- Fair comparison: All three routes must be tested on the exact same shop settings, gamma = 0.95, starting stock of 5, and the same 10 random seeds.
- Physical limits: Shelf capacity is capped at 10 units, so at stock s, any legal order must be between 0 and 10 - s.


Assumptions:
- Zero lead time: Orders placed in the morning arrive right away before customers show up. Because nothing is waiting in transit, the morning stock count alone is a valid Markov state.
- Truncation vs. termination: When a 100-day episode ends, it is only a calendar cutoff, not the store going out of business. Q-learning therefore still looks ahead to future value on day 100 instead of treating the future as zero.
- Stationary demand: Customer demand follows the same probability distribution every single day.

Why this split and one rejected alternative:
I was considering the possibility of splitting the work along the routes, creating three separate, independent scripts (for "pass" (sweep), iteration by value iteration and Q-learning), where each script runs its own store simulation cycle and calculates its own Final indicator. I abandoned this approach, since duplicating the logic of the store and the mathematical calculations of the assessment in three different places would most likely lead to discrepancies, for example, to a situation where, for one route, the indicators are calculated on the horizon of 100 days, and for another, on an infinite horizon. The use of a single store model and a common assessment mechanism guarantees the correctness of the comparison. 

Key Assumption: The most critical is the assumption that there is no delivery time (Zero Lead Time). If the delivery of goods took at least a day or two, data on the current balances on the shelves would not be enough to forecast stocks the next day, since orders in transit would also have to be taken into account. If you do not expand the state space by including expected deliveries, the P transition table will be incorrect, the value iteration method will lead to the choice of the erroneous strategy, and the Q-learning algorithm will face difficulties due to the presence of hidden state variables.
