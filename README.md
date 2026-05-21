Meta-Reinforcement Learning for CPU Scheduling Under Prediction Uncertainty
 Overview

 This project presents an AI-driven CPU scheduling system that uses Meta-Reinforcement Learning (Meta-RL) to dynamically select among classical operating system scheduling algorithms under uncertain burst-time predictions.

Instead of directly scheduling processes, the AI agent learns to choose the most effective scheduling heuristic at each decision step, making the system adaptive and interpretable.

 Key Idea

Classical CPU scheduling algorithms (like SJF and SRTF) assume accurate knowledge of process burst times — which is unrealistic in real operating systems.

This project addresses that limitation by:

Training an RL agent to adaptively select scheduling strategies based on prediction uncertainty.

 Approach
A Deep Q-Network (DQN) is implemented from scratch using NumPy
The agent selects from 6 scheduling heuristics instead of individual processes
The system operates in a discrete-event CPU simulation environment
Burst-time predictions are intentionally noisy to simulate real OS conditions
  Action Space (Heuristics)
Shortest Remaining Time
Longest Waiting Time
I/O Priority Scheduling
Priority + Aging
First Come First Serve
Earliest Deadline First
   Implemented Algorithms
Classical Schedulers
FCFS
SJF (Predicted)
SRTF (Predicted)
Round Robin
Priority Scheduling with Aging
EDF (Earliest Deadline First)
MLFQ (Multi-Level Feedback Queue)
Oracle Baselines (Upper Bounds)
SJF Oracle
SRTF Oracle
  Reinforcement Learning System

The AI scheduler is built using:

Deep Q-Network (DQN)
Experience Replay Buffer
Double Q-Learning
Adam Optimizer (NumPy implementation)
Epsilon-Greedy Exploration
State Representation

A 24-dimensional feature vector representing:

CPU utilization
queue statistics
waiting times
process priorities
I/O ratios
predicted remaining times
  Experimental Setup

The system is evaluated under different levels of burst-time prediction error:

MAPE Level	Description
0%	Perfect prediction (oracle-like)
25%	Low noise
50%	Realistic OS prediction error
75%	High uncertainty
   Key Results
At low error, SRTF (Predicted) performs best
As uncertainty increases, classical schedulers degrade
At ~40–60% prediction error, the AI Meta-RL scheduler outperforms all deployable classical schedulers
The agent automatically adapts:
Uses Shortest Remaining Time when predictions are reliable
Switches to Earliest Deadline First under uncertainty
   Metrics Evaluated
Average Waiting Time
Maximum Waiting Time
99th Percentile Wait
Jain’s Fairness Index
Context Switch Count
CPU Utilization
Deadline Miss Rate
  Tech Stack
Python
NumPy
Matplotlib
Reinforcement Learning
Discrete Event Simulation
  Project Structure
.
├── notebook.ipynb        # Full implementation
├── README.md             # Project description
└── results/              # Graphs and experiment outputs
  Author

Ahmad Faraz
Supervisor: Ghullam Jillani
Institution: IMS Peshawar

  Conclusion

This project demonstrates that Meta-Reinforcement Learning can improve CPU scheduling under real-world uncertainty, outperforming classical scheduling heuristics when prediction error is high.
