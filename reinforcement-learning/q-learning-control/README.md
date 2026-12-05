# Tabular Q-Learning Control

Model-free tabular Q-Learning control implementation in a configurable `GridWorld` Markov Decision Process (MDP) environment with learning-curve diagnostics.

## Key Components
- **`GridWorld` Environment**: Discrete state-action grid with boundary validation (`is_valid_state`), state scalarization (`get_scalar_state`), transition dynamics (`step`), and rendering (`render`).
- **Tabular Q-Learning**: Epsilon-greedy exploration, Bellman optimality updates, and convergence tracking.
- **Diagnostics**: Episode reward and step learning curves (`plot_learning_curves`).

## Tech Stack
- Python, NumPy, Matplotlib

## How to Run
Open [`q_learning_control.ipynb`](./q_learning_control.ipynb) in Jupyter or Google Colab and execute all cells.
