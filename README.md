![77hu — Applied ML and Control](assets/header.svg)

I build tools for testing how models and controllers behave when conditions change. My projects range from simulated conversations to battery cooling schedules and radar tracking.

## Selected projects

| Project | What you can explore |
| :--- | :--- |
| [**CartPole RL Benchmark**](https://github.com/77hu/CartPole-RL-Benchmark) | Compare PID, LQR, DQN and PER-DQN under ideal and constrained conditions in a Gradio dashboard. |
| [**VRFB Thermal Optimizer**](https://github.com/77hu/VRFB-Thermal-Optimizer) | Plan 24 hours of cooling for a vanadium flow battery using weather forecasts, hourly electricity prices and dynamic programming. |
| [**AutoML Agent Skills**](https://github.com/77hu/AutoML-Agent-Skills) | Follow nine stages from data inspection to model delivery. A Python validator checks the outputs at each stage. |
| [**MedAgent Eval**](https://github.com/77hu/MedAgent-Eval) | Explore how simulated patients’ emotions and symptom descriptions affect a doctor agent’s responses. |
| [**FMCW Deep TBD**](https://github.com/77hu/FMCW-Deep-TBD) | Follow radar signals from simulation and packet parsing through track initiation and multi-target tracking. |
| [**Plant Gene Expression**](https://github.com/77hu/DNA_model) | Explore a deep learning project on plant gene expression, with training scripts and result analysis. |

## Experiment note · CartPole

**Does prioritized replay help in both environments?** In this run, PER-DQN scored higher than DQN in the ideal environment and lower under constraints. PID and LQR both reached 500 in the ideal setup.

| Mean reward over 100 episodes | PID | LQR | DQN | PER-DQN |
| :--- | ---: | ---: | ---: | ---: |
| Ideal | **500.00** | **500.00** | 72.15 | 193.52 |
| Constrained | **28.91** | 24.54 | 20.28 | 10.52 |

[Experiment setup](https://github.com/77hu/CartPole-RL-Benchmark/blob/master/experiments/exp1_comparison.py) · [Recorded results](https://github.com/77hu/CartPole-RL-Benchmark/blob/master/results/logs/exp1_results.json) · [Plots](https://github.com/77hu/CartPole-RL-Benchmark/tree/master/results/figures)

<!-- Add a figure here once uploaded, e.g. ![CartPole trajectories](assets/cartpole.png) -->

<details>
<summary><strong>中文简介与项目导航</strong></summary>

我关注模型和控制器在条件变化时的表现。比如，给倒立摆加上约束后，原本表现更好的算法还能保持优势吗？上面这组实验中，PER-DQN 与 DQN 的排名发生了反转。这个结果来自一次实验，还需要用多个随机种子验证。

- **控制与优化** · [倒立摆算法对比](https://github.com/77hu/CartPole-RL-Benchmark) / [全钒液流电池冷却调度](https://github.com/77hu/VRFB-Thermal-Optimizer)
- **智能体** · [机器学习工作流](https://github.com/77hu/AutoML-Agent-Skills) / [模拟医患对话评估](https://github.com/77hu/MedAgent-Eval)
- **科学计算** · [雷达目标跟踪](https://github.com/77hu/FMCW-Deep-TBD) / [植物基因表达预测](https://github.com/77hu/DNA_model)

</details>
