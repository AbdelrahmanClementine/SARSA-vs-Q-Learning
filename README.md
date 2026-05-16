# SARSA vs Q-Learning on Mountain Car

This Jupyter notebook implements and compares SARSA and Q-Learning algorithms on the Mountain Car Continuous environment from Gymnasium. It demonstrates temporal-difference learning methods as part of a reinforcement learning trilogy (Dynamic Programming, Monte Carlo, Temporal-Difference).

## Overview

The notebook covers:

- Implementation of SARSA and Q-Learning agents
- Discretization of the continuous Mountain Car environment for tabular methods
- Hyperparameter tuning experiments (learning rate α, exploration ε, discretization bins)
- Performance comparison between SARSA and Q-Learning
- Analysis of learning curves and convergence behavior

## Prerequisites

- Python 3.7+
- Jupyter Notebook
- Required packages:
  - numpy
  - gymnasium
  - matplotlib

## Installation

Install the required dependencies:

```bash
pip install numpy gymnasium matplotlib
```

## Usage

1. Open the notebook in Jupyter:

   ```bash
   jupyter notebook SARSA_Q-Learning.ipynb
   ```

2. Run the cells in order to execute the experiments.

3. The notebook includes:
   - Environment setup and discretization
   - Agent implementations
   - Training loops
   - Visualization of results

## Key Findings

- Q-Learning typically converges faster and achieves higher returns than SARSA on Mountain Car
- Optimal hyperparameters depend on the discretization resolution
- TD methods provide a good balance between sample efficiency and computational requirements

## Structure

The notebook is organized into sections covering:

1. Environment adaptation for discrete methods
2. Agent implementations (SARSA and Q-Learning)
3. Hyperparameter experiments
4. Comparative analysis
5. Conceptual questions and solutions

## Troubleshooting

- Ensure all dependencies are installed
- The Mountain Car environment may require some time to train
- Adjust hyperparameters if convergence is slow
