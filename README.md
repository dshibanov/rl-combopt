# rl-combopt

**Reinforcement learning versus classical solvers on combinatorial optimization: an honest benchmark.**

> **Status:** just started. No code and no results yet. This README states the plan and the rules of the comparison.

## Why

Logistics-style problems (packing, routing, scheduling) are classically solved
with operations-research tools: heuristics, MIP and CP solvers. RL-based
approaches promise fast, adaptive heuristics, but they are only worth using
where they actually beat or complement those tools. This project measures
that, instead of assuming it.

## Plan

1. **Problem 1: bin packing.** A gym-style environment, instance generators and
   a verifier for feasibility and objective.
2. **Baselines first.** First-fit-decreasing, then an exact/anytime solver
   (OR-Tools CP-SAT) with a time limit.
3. **RL agent.** PyTorch policy trained with a standard RL library on generated
   instances.
4. **Comparison.** Solution quality (gap to best known), wall-clock time, and
   scaling with instance size, on held-out and larger instances.
5. **Problem 2 (stretch): capacitated vehicle routing**, using public CVRPLIB
   instances and OR-Tools routing as the baseline.

## Rules of the comparison

- Same instances, same time budget, same hardware for every method.
- Every solution passes the same independent feasibility check.
- Report where the solver wins as well as where RL wins.
- Fixed seeds and a single command to reproduce each result.

## Stack (planned)

Python, PyTorch, an RL library (RLlib or Stable-Baselines3), OR-Tools, pytest.

## Layout

To be added as the code lands.
