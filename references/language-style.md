# Language and Notebook Style

## 1. Default Language

Use clear Chinese. Keep standard English technical terms when they are shorter or more precise, such as:

```text
policy, trajectory, token, reward, rollout, teacher, student,
attention, prompt, backbone, decoder, sampling, baseline
```

Define the term at first use when the target reader may confuse it with a nearby concept.

## 2. Sentence Design

Prefer one logical relation per sentence.

Good:

```text
Judge 给 trajectory 打分。高分轨迹进入 student 的 SFT 数据。
```

Avoid sentences that contain several nested clauses, long qualifications, and repeated motivation.

## 3. Compact Causal Writing

Use:

```text
现象 → 原因
模块 → 训练信号
设计 → 行为变化
实验 → 支持的 claim
```

Do not use arrows when the relation is uncertain. Write `可能原因` or `研究解读` instead.

## 4. Headings

Use a limited number of headings.

Default hierarchy:

```text
1. 问题设定
2. 符号
3. 主方法
4. 核心公式
5. 实验
6. 边界
```

Add training, inference, or example sections only when needed.

## 5. Tables

Use tables only for:

- compact symbol definitions;
- multi paper comparison;
- claim to evidence mapping;
- small experimental summaries.

Limits:

- at most two tables in `STANDARD`;
- at most four columns;
- at most eight rows per table;
- no long prose inside cells.

## 6. Equations

Use valid LaTeX.

Place equations near the corresponding method step. Do not collect all equations at the end when their dependency matters.

For handwritten readability:

- retain original notation;
- avoid unnecessary line breaks;
- define new symbols immediately;
- state optimization direction explicitly;
- use one concise explanation block per equation.

## 7. Numerical Results

Always retain units and metric direction.

Examples:

```text
F1: 0.82 → 0.87, +5 percentage points
Latency: 42 ms → 31 ms
RSS MAE: 6.4 dB → 4.9 dB
```

Do not mix relative improvement with percentage point change.

## 8. Claims

Use calibrated verbs:

- `shows` only for direct observation;
- `supports` for evidence aligned with a claim;
- `suggests` for limited evidence;
- `may result from` for mechanism interpretation;
- `does not establish` when evidence is insufficient.

In Chinese, prefer concrete statements such as:

```text
消融表明该模块对性能有贡献。
当前实验仍不足以确认增益来自作者声称的机制。
```

## 9. Avoid

Avoid:

- generic praise;
- repeated statements;
- long background summaries;
- slogan style conclusions;
- dense blocks of numbers;
- rare words that do not improve precision;
- excessive parentheses;
- unnecessary hyphenated expressions in prose;
- artificial contrast sentence patterns;
- vague modifiers without evidence.

## 10. Notebook Memory Anchors

Use one of these compact endings when helpful:

```text
一句话：...
三个关键词：A / B / C
主链：A → B → C → D
```

Do not repeat the full conclusion inside the memory anchor.
