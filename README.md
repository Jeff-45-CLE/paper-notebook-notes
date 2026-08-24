# Paper Notebook Notes

一个面向科研论文精读的 Markdown Skill。它先完整重建论文逻辑，再将内容压缩成适合手写 notebook 的笔记。

核心目标：读者只看笔记，也能恢复论文的任务、方法、公式、训练信号、推理过程、实验依据和适用边界。

## 功能

- 按“论文形态 + 研究领域 + 方法机制”三级路由；
- 覆盖方法、理论、benchmark、系统、survey、实证分析和复现类论文；
- 覆盖 Agent、LLM、CV、多模态、图学习、通信、机器人、时序、因果、系统与 Scientific ML；
- 覆盖 autoregressive Transformer、diffusion、flow matching、RL、distillation、RAG、EM、test time adaptation、federated learning 等机制；
- 追踪 `supervision source → objective → gradient → updated parameters`；
- 区分训练、数据生成、验证、test time adaptation 和真实推理；
- 建立公式依赖、claim–evidence、实验公平性与信息泄漏检查；
- 使用硬性篇幅预算，控制公式、符号、方法步骤、实验结果和表格数量；
- 支持一页速记、标准笔记、方法聚焦、公式聚焦、实验聚焦、多论文比较、Reviewer 和研究迁移模式。

## 手写篇幅

默认使用 `STANDARD`：

- 约 50–80 条短行；
- 约 1500–2300 个中文字符，硬上限 2800；
- 3–5 个核心公式；
- 8–12 个关键符号；
- 3–5 个主结果；
- 2–3 个消融；
- 0–2 个小表格。

Skill 会先完成内部证据重建，再删除背景、重复结论、次要数字和装饰性细节。训练信号、推理闭环、关键证据和局限不会因压缩被省略。

## 目录

```text
paper-notebook-notes/
├── SKILL.md
├── README.md
├── README_EN.md
├── LICENSE
├── CITATION.cff
├── CONTRIBUTING.md
├── .github/
├── references/
│   ├── routing.md
│   ├── length-control.md
│   ├── paper-forms.md
│   ├── domain-profiles.md
│   ├── method-profiles.md
│   ├── evidence-audit.md
│   └── language-style.md
├── templates/
│   ├── standard-note.md
│   ├── one-page-note.md
│   ├── method-focus.md
│   ├── formula-focus.md
│   ├── experiment-focus.md
│   ├── multi-paper-comparison.md
│   ├── reviewer-note.md
│   └── research-transfer.md
├── examples/
└── tests/
```

## 使用

将整个目录放入宿主支持的 Skill 目录，并让宿主读取 `SKILL.md`。详细 profile 放在 `references/` 中，只在被路由激活时读取，减少无关上下文。

也可以直接将 `SKILL.md` 作为系统提示词使用，并保留相对路径下的 supporting files。

### 标准精读

```text
请使用 paper-notebook-notes 整理这篇论文。使用 STANDARD 模式，严格对齐原文，输出适合手写 notebook 的中文笔记。
```

### 一页速记

```text
请使用 ONE_PAGE 模式整理。保留任务、核心方法、一个关键公式、主结果和局限。
```

### 方法与公式

```text
请使用 METHOD_FOCUS 模式。重点讲清每一步输入、操作、输出、训练信号、参数更新和推理闭环。
```

```text
请使用 FORMULA_FOCUS 模式。先定义符号，再建立公式依赖图，并解释每个目标实际让模型学习什么。
```

### 实验审核

```text
请使用 EXPERIMENT_FOCUS 模式。核对 split、baseline fairness、unseen 定义、消融、negative results 和计算成本。
```

### 多论文比较

```text
分别整理这些论文，再使用 COMPARE 模式按问题、机制、supervision、推理、协议、假设和局限对齐比较。
```

## 输出原则

笔记按照真实计算顺序组织：

```text
Problem
→ Design
→ Computation
→ Training signal
→ Update
→ Inference
→ Evidence
→ Boundary
```

论文未说明的信息会被显式标记。构造示例、辅助推导和研究迁移会与论文原结论分开。

## 示例

`examples/` 中提供 Agent distillation、Diffusion LM、理论论文和 benchmark 的合成示例。示例只展示组织方式，不对应具体论文。

## License

MIT License. See `LICENSE`.
