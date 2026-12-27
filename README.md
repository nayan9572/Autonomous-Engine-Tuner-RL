# Autonomous Engine Tuner RL

**Digital-twin Otto-cycle engine + tabular Q-learning.** The agent tunes spark timing to maximize thermal efficiency while keeping peak cylinder pressure below **100 bar**.

## What It Does

- Simulates engine kinematics and thermodynamics in Python
- Uses Q-learning to choose spark timing from a discrete action set
- Enforces a pressure safety constraint during optimization
- Visualizes learning, safety compliance, and the final P–V diagram

## Results (Notebook Run)

| Metric | Initial / Unsafe | Learned / Safe |
|---|---|---|
| Spark timing | 33° BTDC | **~16° BTDC** |
| Thermal efficiency | ~34.9% | **~36.8%** |
| Peak pressure | ~130 bar | **< 100 bar** |

> Indicative results from the included run; rerunning the notebook can produce slightly different values.

## Files

- `The_Digital_Twin.ipynb` — complete simulation, training, reporting, and plots
- `dashboard.png` — AI decision path and safety compliance
- `pv_diagram.png` — optimized P–V diagram
- `learning_curve.png`, `Reward_curve.png` — reward/convergence plots

## How to Run

Requires Python 3 with `numpy` and `matplotlib`. No separate `main.py` or `requirements.txt` is used — everything is inside the notebook.

```bash
pip install notebook numpy matplotlib
jupyter notebook The_Digital_Twin.ipynb
```

Run all cells. The notebook prompts for engine geometry; press Enter to use its defaults:
Bore `0.1 m`, Stroke `0.1 m`, Compression Ratio `11`, Rod Length `0.25 m`.

## Scope

Educational digital-twin / RL demonstration, not a real ECU tuner or a high-fidelity engine simulator.

**Author:** Nayan Kumar · [LinkedIn](https://www.linkedin.com/in/nayan-kumar-79a0bb360/)
