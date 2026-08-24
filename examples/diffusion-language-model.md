# Synthetic Example: Diffusion Language Model

> Route: `METHOD + LLM_NLP + DIFFUSION_DISCRETE_DIFFUSION`. Synthetic style example.

## 1. 问题设定

目标是生成离散 token sequence。模型从被 mask 的序列出发，多轮恢复全部位置。核心问题是定义离散 corruption、反向 token prediction 和采样 schedule。

```text
Input: condition c + corrupted sequence x_t
Output: reconstructed sequence x_0
```

## 2. 符号

| 符号 | 含义 | 作用 |
|---|---|---|
| \(x_0\) | clean token sequence | 训练目标 |
| \(x_t\) | 第 \(t\) 步 corrupted sequence | denoiser 输入 |
| \(t\) | corruption level | 控制噪声强度 |
| \(p_\theta(x_0\mid x_t,c)\) | token prediction | reverse model |

## 3. 主方法

1. `clean sequence \(x_0\) → sample t → mask selected positions → \(x_t\)`。
2. `\(x_t\) + t + condition c → denoiser → every position token distribution`。
3. `ground truth tokens → denoising loss → update \(\theta\)`。
4. 推理从 highly masked \(x_T\) 开始，每轮恢复高置信位置，并保留或重新 mask 低置信位置。
5. schedule 达到终点后输出 \(x_0\)。

\[
x_0\rightarrow x_t\rightarrow p_\theta(x_0\mid x_t,c)
\rightarrow\mathcal L_{\mathrm{denoise}}ightarrow\theta
\]

## 4. 核心公式

\[
\mathcal L_{\mathrm{denoise}}
=-\mathbb E_{x_0,t,x_t}
\sum_{i\in M_t}\log p_\theta(x_{0,i}\mid x_t,t,c)
\]

- 算什么：被 corruption 位置上的 token cross entropy。
- 位置：单个随机 timestep 的训练。
- 优化影响：模型学会利用剩余上下文恢复 clean tokens。

## 5. 实验应记录

- quality 随 sampling steps 的变化；
- 与 autoregressive baseline 的生成质量和 latency；
- corruption schedule 消融；
- parallel prediction 是否带来真实加速；
- length、重复 token 和全局一致性 failure cases。

## 6. 边界

并行预测改变 token dependency 和采样过程。它是否降低序列错误传播，需要由整句或整链指标支持。迭代步数减少时，质量可能下降。
