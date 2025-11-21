Netflix-Style Adaptive Bitrate Streaming with Q-Learning

This project implements a Reinforcement Learning (RL) agent using Q-Learning to simulate an Adaptive Bitrate (ABR) streaming algorithm, similar to the technology used by Netflix or YouTube.

The agent learns to dynamically switch between video qualities (360p, 720p, 1080p) based on fluctuating network bandwidth to maximize quality while preventing "rebuffering" events.

Project Overview

Environment: A custom Python simulation of a network buffer and fluctuating bandwidth.

Agent: A Q-Learning agent that updates a Q-Table based on State (Buffer Health, Network Speed) and Reward.

Goal: Maximize video quality reward while avoiding the heavy penalty of the buffer hitting zero.

Results

The agent successfully learns to:

Buffer Up: Build a safety margin when the network is fast.

Survival Mode: Drop quality immediately when bandwidth falls to prevent crashing.

How to Run

Install dependencies:

pip install -r requirements.txt


Run the simulation:

python abr_project.py


Technology Stack

Python

NumPy (Mathematical operations)

Matplotlib (Visualization)