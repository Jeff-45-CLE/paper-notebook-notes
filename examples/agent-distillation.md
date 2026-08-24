# Synthetic Example: Agent Trajectory Distillation

> Route: `METHOD + AGENT + DISTILLATION`. Synthetic style example.

## 1. 问题设定

Agent 从 instruction 出发，在环境中执行多步 action。普通蒸馏直接模仿 teacher trajectory，错误步骤也会进入训练数据。本文式方法先验证未来轨迹，再训练 student。

```text
Input: task + observation
Output: successful action trajectory
```

## 2. 符号

| 符号 | 含义 | 作用 |
|---|---|---|
| \(o_t\) | 第 \(t\) 步 observation | policy 输入 |
| \(a_t\) | action | 改变环境 |
| \(\tau\) | trajectory | 蒸馏对象 |
| \(J(\tau)\) | judge score | 轨迹筛选 |
| \(\pi_\theta\) | student policy | 推理主体 |

## 3. 主方法

1. `task → teacher rollout → candidate trajectory \(\tau\)`。
2. `\(\tau\) + future outcome → judge → validity score \(J(\tau)\)`。
3. `high score trajectories → filtered dataset \(D^+\)`。
4. `\(D^+\) → token or action imitation loss → update \(\pi_\theta\)`。
5. 推理时只保留 student：`observation → action → environment → next observation`。

\[
\text{Task}\rightarrow\text{Teacher Rollout}\rightarrow\text{Validation}
\rightarrow D^+\rightarrow\mathcal L_{\mathrm{SFT}}ightarrow\pi_\theta
\]

## 4. 训练信号

\[
\mathcal L_{\mathrm{SFT}}
=-\sum_t\log \pi_\theta(a_t\mid o_{\le t},a_{<t})
\]

- 算什么：student 对已验证 action 的负对数概率。
- 位置：轨迹筛选之后。
- 优化影响：提高有效 action sequence 的生成概率。

## 5. 实验应记录

- full method 与直接 teacher imitation 的 success rate；
- 去掉 future validation 后的下降；
- judge 错误率和过滤比例；
- rollout 数量与训练成本；
- 推理时是否仍调用 teacher 或 judge。

## 6. 边界

有效性依赖 teacher 能产生足够多的正确轨迹，也依赖 judge 对未来结果的判断。筛选过强可能降低轨迹多样性。消融只能证明 validation 有贡献，仍需额外分析确认增益是否来自错误过滤。

```text
一句话：先验证 teacher trajectory，再用通过验证的数据蒸馏 student。
```
