# TaxiRL - Reinforcement Learning with Q-Learning

## Overview
TaxiRL is a Reinforcement Learning project built using Gymnasium's Taxi-v4 environment.

The agent learns to:
- Navigate a taxi grid
- Pick up passengers
- Drop passengers at the correct destination
- Minimize penalties
- Maximize rewards

## Technologies
- Python
- Gymnasium
- NumPy
- Q-Learning

## Environment
- State Space: 500
- Action Space: 6

Actions:
- 0: South
- 1: North
- 2: East
- 3: West
- 4: Pickup
- 5: Dropoff

## Training

Q-Learning Hyperparameters:

- Alpha = 0.1
- Gamma = 0.6
- Epsilon = 0.1
- Episodes = 10000

## Results

Random Agent:
- Timesteps: 2435
- Penalties: 799

Trained Agent:
- Learns an optimal policy
- Significantly reduces penalties
- Completes tasks efficiently

## Run

```bash
pip install -r requirements.txt