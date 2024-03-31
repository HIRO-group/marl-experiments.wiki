|   **Number**  | **Reference** | **Description** |
|---------------|---------------|-----------------|
|      1.       | [Batch Policy Learning Under Constraints](https://arxiv.org/abs/1903.08738) | One of the main papers that influenced our work on batch offline policy learning |
|      2.       | [IPO: Interior-point Policy Optimization under Constraints](https://arxiv.org/abs/1910.09615)               | Another constrained policy optimization algorithm, they use a "logarithmic barrier function" which may be something we want to implement for our constraints               |
|      3.       | [Constrained Policy Optimization](https://arxiv.org/abs/1705.10528) | Formulates problem as "Constrained MDP" (CMDP) and solves using "trust region optimization" |
|      4.       | [Learning Phase Competition for Traffic Signal Control](https://arxiv.org/abs/1905.04722) | This is the "FRAP" paper, focused on a reward definition such that instead of considering individual traffic movements, an agent should focus on relative relation between traffic movements  |
|      5.       | [Off-policy Learning for Multiple Loggers](https://arxiv.org/abs/1907.09652) | Looks at how to learn a policy using the logs (i.e. experiences) from many other policies, applied to the context of recommender systems |
|      6.       | [Multi-Objective Multi-Agent Decision Making: A Utility-based Analysis and Survey](https://arxiv.org/pdf/1909.02964.pdf) |                 |
|      7.       | [MO-MIX: Multi-Objective Multi-Agent Cooperative Decision-Making with Deep Reinforcement Learning](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10145811) | Novel algorithm for solving multi-agent multi-objective RL problems based on the CTDE framework (**NOTE:** the current batch policy learning algorithm is more a solution of "constrained RL" rather than "multi-objective RL" problems) |
|      8.       | [Multi-Agent Constrained Policy Optimization](https://arxiv.org/pdf/2110.02793.pdf) | Proposes two algorithms (MACPO and MAPPO-Lagrangian for solving constrained MARL problems, formulates problems as constrained Markov games, has a repository for their code here: https://github.com/chauncygu/Multi-Agent-Constrained-Policy-Optimisation                |
|      9.       | [Multi-Objective Multi-Agent Decision Making: A Utility-based Analysis and Survey](https://arxiv.org/pdf/1909.02964.pdf) |                 |
|      10.      | [Actor-Critic Algorithms for Constrained Multi-agent Reinforcement Learning](https://arxiv.org/pdf/1905.02907.pdf) |  Presents 3 versions (centralized, independent, and CTDE) of a meta actor-critic paradigm for constrained multi-agent RL, inner actor-critic performs normal MARL while outer actor-critic learns penalty functions |
|      11.      |               |                 |
|      12.      |               |                 |
|      13.      |               |                 |
|      14.      |               |                 |
|      15.      |               |                 |
|      16.      |               |                 |
|      17.      |               |                 |
|      18.      |               |                 |
|      19.      |               |                 |
|      20.      |               |                 |