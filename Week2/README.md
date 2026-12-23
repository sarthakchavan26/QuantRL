# QuantRL · Week 2: Probability Continued and Intro to RL

| File | Purpose |
|---|---|
| `00_distributions_markov_walks.ipynb` | Distributions, Markov chains (stationary distribution), random walks, gambler's ruin |
| `01_two_coins.ipynb` | Warm-up: two coins, 100 flips. Test-then-pick, the cost of exploring, and why a smarter strategy is needed |
| `02_bandits_and_mdp.ipynb` | k-armed bandit environment, incremental updates, then the MDP problem: Bellman equations, policy evaluation, value iteration on a mini inventory problem |
| `03_epsilon_greedy.ipynb` | **Deliverable:** build an ε-greedy agent in NumPy, run the 10-armed testbed, then optimistic values, non-stationary bandits and decaying ε |

Work through them in order. Notebook 1 is a short warm-up that introduces the explore/exploit trade-off using only Week 1 skills. Notebook 2 sets up the bandit and the inventory MDP that Notebook 3 and Week 3 build on.

## How to work
- Replace every `...` under a `# TODO` with your code.
- Run the check cell after each task; it prints "passed" when your code is correct.
- Write reflection answers in the markdown cells.
- Notebook 2 runs many simulations (about 2-3 minutes in total). Keep `n_runs` as given unless your laptop is slow.
- Before submitting, use **Restart & Run All** to confirm everything runs top to bottom.

## Reading Material
- [Sutton & Barto, *Reinforcement Learning: An Introduction*](../../Resources/RL/Sutton%20&%20Barto%20-%20Reinforcement%20Learning.pdf): Chapter 2 (bandits) and Chapter 3 (MDPs).

## Submission
Complete the notebooks inside the `Week2/` folder of **your fork**, commit them, and push to your fork.
