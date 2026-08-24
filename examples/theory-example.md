# Synthetic Example: Theory Note

> Route: `THEORY + GENERAL_ML + OPTIMIZATION_ALGORITHM`. Synthetic style example.

## 1. 问题

研究随机优化算法在光滑非凸目标下的收敛速度。

\[
\min_{x\in\mathbb R^d} f(x)
\]

## 2. 假设

- \(f\) 的梯度为 \(L\) Lipschitz；
- stochastic gradient 无偏；
- gradient variance 被 \(\sigma^2\) 上界；
- step size 满足给定范围。

## 3. 主结论

### Theorem 1

```text
条件：Assumption 1–3 + step size η
结论：平均 gradient norm 在 T 步后满足 O(1/√T)
含义：算法趋向一阶 stationary point
边界：未保证达到 global optimum
```

## 4. 证明主链

```text
smoothness inequality
→ one step expected descent
→ substitute unbiased gradient and variance bound
→ sum over iterations
→ telescope objective values
→ obtain average gradient bound
```

## 5. 实验作用

实验只能说明有限数据和有限步数下的行为与理论趋势一致，不能替代理论条件。需要核对实际 step size 和噪声是否满足假设。
