# Multi-Agent UAV Trajectory Optimization

![Python](https://img.shields.io/badge/Python-Optimization-3776AB) ![LLM](https://img.shields.io/badge/LLM-Multi--Agent-0891B2)

A research prototype exploring collaborative agent-based UAV trajectory optimization in simulation.

## Architecture
```mermaid
flowchart LR
 P[Planner] --> O[Optimization]
 O --> S[Simulator]
 S --> E[Evaluator]
 E --> P
 E --> V[Visualization]
```

## Repository structure
- `src/`: initial simulation and objective implementation.
- `uav_framework/`: agent orchestration, simulation, optimization, reporting and dashboard modules.
- `uav_optimizer/`: additional optimization implementation, configuration and tests.

## Getting started
Create a Python virtual environment and install dependencies from `requirements.txt`. Review the CLI and configuration in the chosen implementation before running simulations. See [framework documentation](uav_framework/README.md).

This is a simulation research project, not a validated flight-control system.
