# Lab 2 – Multi-Agent AI System

# Course
DSA 2020A – Artificial Intelligence

# Use Case
Personalized Education / Python Tutoring System

# Description
This project demonstrates a multi-agent AI system built using LangGraph.
Instead of a single agent, the system is composed of multiple specialized agents
that collaborate to deliver an educational experience.

# Agent Roles
- Planner: selects lesson topic
- Explainer: explains the concept
- Quiz Agent: generates a simple question
- Feedback Agent: evaluates the answer
- Reflection Agent: summarizes learning outcome

# Architecture
The system uses a supervisor graph to control agent execution order and shared state
to enable coordination between agents.

# How to Run
1. Open the Jupyter notebook
2. Install dependencies:
   ```bash
   pip install langgraph
