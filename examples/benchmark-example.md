# Synthetic Example: Benchmark Note

> Route: `BENCHMARK_DATASET + AGENT`. Synthetic style example.

## 1. 能力定义

评估 Agent 在网页环境中完成多步信息检索和表单操作的能力。

```text
Input: task instruction + initial webpage
Output: environment verified task completion
```

## 2. 数据与协议

- task 来源：人工模板与真实网页组合；
- split unit：website domain；
- unseen：测试域未出现在训练域；
- annotation：人工给出目标状态和允许 action；
- metric：environment success rate；
- budget：每个 task 最多 N 次 action。

## 3. 需要核对

- 同一网页模板是否跨 split；
- Agent 是否通过 prompt 看到测试答案；
- baseline 是否拥有相同浏览器工具；
- success checker 是否存在误判；
- 网页变化是否导致任务失效；
- 模型预训练是否包含公开测试任务。

## 4. 关键发现写法

```text
Observation: Agent A 在 unseen domain 高于 Agent B 8 pp
Direct conclusion: 在该 benchmark 协议下，A 的跨域 success rate 更高
Boundary: 尚不能排除工具实现、prompt 或 rollout budget 差异
```

## 5. Benchmark 边界

结果依赖网页可访问性、checker 正确性和任务覆盖。domain holdout 比随机 task split 更严格，但仍需检查共享模板与公共网页内容。
