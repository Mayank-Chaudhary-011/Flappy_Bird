#  Flappy Bird AI using Deep Q-Network (DQN)

This project implements an AI agent that learns to play Flappy Bird using **Deep Reinforcement Learning (DQN)**.

---

## Key Concepts

* Reinforcement Learning (RL)
* Deep Q-Network (DQN)
* Experience Replay
* Epsilon-Greedy Exploration
* Neural Networks (PyTorch)

---

## Environment

The agent interacts with a Flappy Bird game:

* **State** → Bird position, velocity, pipe distance
* **Actions** → Flap / Do Nothing
* **Rewards** →

  * +1 → Survive / pass pipe
  * Negative → Collision

---

## 📁 Project Structure

```
Flappy_Bird/
│
├── agent.py              # RL agent logic
├── dqn.py                # Neural network model
├── experience_replay.py  # Replay buffer
├── Flappy_bird.py        # Game environment
├── parameters.yaml       # Hyperparameters
├── runs/                 # Training logs
└── README.md
```

---

## ⚙️ How It Works

1. Agent observes the game state
2. Chooses action using epsilon-greedy strategy
3. Stores experience in replay buffer
4. Learns by sampling past experiences
5. Updates Q-values using neural network

---

## How to Run

### Install dependencies

```
pip install torch pygame numpy pyyaml
```

### Train the agent

```
python Flappy_bird.py
```

---

##  Training Details

* Algorithm: Deep Q-Network (DQN)
* Optimizer: Adam
* Loss: MSE / Huber
* Gamma (γ): 0.99
* Epsilon decay for exploration

---

##  Future Improvements

* Double DQN (DDQN)
* Dueling Networks
* Better reward shaping
* Model saving/loading

---

##  Note

This project was built to understand core **Reinforcement Learning concepts** and practical implementation of DQN.
