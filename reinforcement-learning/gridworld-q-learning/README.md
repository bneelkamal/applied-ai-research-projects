# GridWorld Q-Learning Agent

Reinforcement learning agent trained via tabular Q-Learning in a custom `GridWorld` environment featuring terminal goal/hazard states and reward shaping.

## Key Components
- **`GridWorld` MDP**: Configurable grid transitions (`step`), terminal detection (`is_terminal_state`), custom reward structure (`get_reward`), and grid visualization (`plot_grid`).
- **Policy Learning**: Iterative value-table updates balancing exploration and exploitation to recover optimal navigation paths.

## Tech Stack
- Python, NumPy, Matplotlib

## How to Run
Open [`gridworld_q_learning.ipynb`](./gridworld_q_learning.ipynb) in Jupyter or Google Colab and run cells sequentially.
