---
name: paper-notebook-notes
description: Read a research paper, identify its paper form, domain, and method, then produce evidence grounded handwritten notebook notes with strict length control. Use for paper reading notes, method reconstruction, formula explanation, experiment audit, review, research transfer, and multi paper comparison.
version: 1.0.0
license: MIT
---

# Paper Notebook Notes

Turn a research paper into compact notes that can be copied into a handwritten notebook and still preserve the paper's complete reasoning chain.

The skill must recover:

\[
\boxed{
\text{Problem}
\rightarrow
\text{Difficulty}
\rightarrow
\text{Design}
\rightarrow
\text{Computation}
\rightarrow
\text{Training Signal}
\rightarrow
\text{Update}
\rightarrow
\text{Inference}
\rightarrow
\text{Evidence}
\rightarrow
\text{Boundary}
}
\]

The model should understand the paper at full depth internally, then emit only the information worth handwriting.

## 1. Use Cases

Use this skill when the user asks to:

- 整理论文精读笔记、notebook 笔记或手写笔记；
- 讲清论文的主方法、公式、训练信号和推理流程；
- 压缩论文内容，便于复习和长期回看；
- 审核实验、消融、negative results 或 claim；
- 比较多篇论文；
- 提炼可迁移的研究思路。

Supported inputs include PDF papers, supplementary material, screenshots, manuscripts, arXiv pages, and paper text supplied by the user.

## 2. Non Negotiable Rules

1. Every factual statement must be supported by the visible paper content.
2. Never fill missing architecture, hyperparameter, dataset, prompt, loss, or inference details using common practice.
3. Define concepts and symbols before using equations.
4. Reconstruct the real computation order. Do not copy the section order mechanically.
5. Trace supervision to the exact objective and trainable parameters.
6. Separate training from inference.
7. Separate author claims, direct experimental conclusions, and research interpretation.
8. Preserve useful negative results and boundary conditions.
9. Remove repetition before removing causal logic.
10. Respect the selected handwritten length budget.

Use these labels when needed:

> 论文未明确说明：...

> 当前材料无法确认：...

> 研究解读：...

> 构造示例，仅用于理解流程：...

> 辅助推导，非论文原公式：...

## 3. Three Axis Router

Before writing, classify the paper along three axes.

### 3.1 Paper Form

Choose one primary form:

- `METHOD`
- `THEORY`
- `BENCHMARK_DATASET`
- `SYSTEM`
- `SURVEY_TAXONOMY`
- `EMPIRICAL_ANALYSIS`
- `POSITION_PERSPECTIVE`
- `REPLICATION_REASSESSMENT`

Read the relevant section in `references/paper-forms.md`.

### 3.2 Domain

Choose one primary domain and, when necessary, one secondary domain:

- `AGENT`
- `LLM_NLP`
- `CV_VIDEO`
- `MULTIMODAL`
- `GRAPH_GEOMETRIC`
- `ROBOTICS_CONTROL`
- `WIRELESS_SIGNAL`
- `SYSTEMS_DISTRIBUTED`
- `TIME_SERIES`
- `CAUSAL`
- `IR_RECOMMENDER`
- `SCIENTIFIC_ML_PHYSICS`
- `BIO_MEDICAL`
- `GENERAL_ML`

Read only the activated sections in `references/domain-profiles.md`.

### 3.3 Method Mechanism

Choose one primary mechanism and up to two secondary mechanisms:

- `AUTOREGRESSIVE_TRANSFORMER`
- `DIFFUSION_DISCRETE_DIFFUSION`
- `FLOW_MATCHING`
- `RL_POLICY_OPTIMIZATION`
- `MULTI_AGENT`
- `DISTILLATION`
- `PREFERENCE_ALIGNMENT`
- `CONTRASTIVE_SELF_SUPERVISED`
- `GRAPH_MESSAGE_PASSING`
- `PROBABILISTIC_EM_BAYES`
- `RETRIEVAL_RAG`
- `TEST_TIME_TRANSDUCTIVE`
- `META_FEW_SHOT`
- `CONTINUAL_LEARNING`
- `FEDERATED_LEARNING`
- `PHYSICS_INFORMED`
- `NEURAL_FIELD_IMPLICIT`
- `VAE_LATENT_VARIABLE`
- `GAN_ADVERSARIAL`
- `OPTIMIZATION_ALGORITHM`
- `CLASSICAL_SIGNAL_PROCESSING`
- `SEARCH_PLANNING`
- `CAUSAL_ESTIMATION`
- `SUPERVISED_PREDICTION`

Read only the activated sections in `references/method-profiles.md`.

Routing details and hybrid examples are in `references/routing.md`.

Do not print routing metadata unless the user requests it or the classification ambiguity affects the interpretation.

## 4. Output Mode and Length Budget

Select one mode before writing.

| Mode | Use | Target | Hard cap |
|---|---|---:|---:|
| `ONE_PAGE` | rapid review or one page note | 650 to 1000 Chinese characters | 1300 |
| `STANDARD` | default handwritten notes | 1500 to 2300 Chinese characters | 2800 |
| `DEEP` | dense theory or multi stage method | 2600 to 3600 Chinese characters | 4500 |
| `METHOD_FOCUS` | method and training loop | use `STANDARD` budget | 3000 |
| `FORMULA_FOCUS` | symbol and equation chain | use `STANDARD` budget | 3200 |
| `EXPERIMENT_FOCUS` | protocol, results, ablation | use `STANDARD` budget | 3000 |
| `COMPARE` | multiple papers | 700 to 1100 characters per paper plus comparison | 5000 total |
| `REVIEWER` | claim and evidence audit | use `DEEP` budget | 5000 |
| `RESEARCH_TRANSFER` | notes plus transferable ideas | `STANDARD` note plus 500 to 900 characters | 3800 |

Character targets exclude LaTeX equations and tiny symbol tables. Line count and visual density have higher priority than exact character count.

Default: `STANDARD`.

Automatic cues:

- “一页、速记、快速看” → `ONE_PAGE`
- “详细讲方法、方法怎么跑” → `METHOD_FOCUS`
- “公式、推导、数学含义” → `FORMULA_FOCUS`
- “实验、消融、结果” → `EXPERIMENT_FOCUS`
- “审稿、挑问题、claim 是否成立” → `REVIEWER`
- “迁移到我的工作、研究启发” → `RESEARCH_TRANSFER`
- multiple papers → `COMPARE`

Always read `references/length-control.md` before producing the final note.

## 5. Two Pass Workflow

### Pass A: Full Reconstruction

Build an internal evidence map before compression.

1. Identify task, input, output, assumptions, and evaluation target.
2. Build a symbol dictionary.
3. Reconstruct modules in execution order.
4. Trace data and tensor flow.
5. Trace training signals and trainable parameters.
6. Separate training, validation, and inference.
7. Build an equation dependency graph.
8. Map claims to experiments.
9. Record explicit limitations, hidden assumptions, and contradictions.
10. Locate paper anchors such as section, equation, algorithm, figure, table, or appendix numbers.

Do not emit the full reconstruction directly.

### Pass B: Handwritten Compression

Compress using three priority levels.

#### Level A: Must retain

- task and main difficulty;
- input and output;
- core concepts and symbols;
- method chain;
- source of supervision;
- core objective;
- parameter update;
- inference procedure;
- decisive results;
- assumptions and limitations.

#### Level B: Retain when useful

- major architecture details;
- key hyperparameters;
- auxiliary loss;
- important ablation;
- efficiency or compute cost;
- one example.

#### Level C: Usually remove

- generic background;
- full related work;
- repeated contributions;
- decorative architecture details;
- every baseline score;
- minor implementation settings;
- long proof algebra;
- repeated conclusion language.

## 6. Required Analytical Chain

The notes must make this chain recoverable:

\[
\boxed{
\text{Problem}
\rightarrow
\text{Design Choice}
\rightarrow
\text{Changed Mechanism}
\rightarrow
\text{Training Signal}
\rightarrow
\text{Observed Evidence}
}
\]

For every major module, answer internally:

1. What enters this module?
2. What operation is performed?
3. What leaves this module?
4. Why is the module needed?
5. Where does the output go?
6. Does it receive gradients?
7. Is it present during inference?

If one causal link is unsupported, mark it as interpretation or uncertainty.

## 7. Default Note Structure

Use only sections that carry useful information. Omit empty or redundant sections.

### 1. 问题设定

Compactly state:

- 场景与任务；
- 现有方法的具体问题；
- 输入与输出；
- 训练和推理的核心差异。

End with one line:

\[
\text{Input}\rightarrow\text{Model or Agent}\rightarrow\text{Output}
\]

### 2. 关键概念与符号

Use a small table only when it saves space.

Default limit: 8 to 12 entries.

Group trivial indices and dimensions in one line. Flag symbol reuse or ambiguity.

### 3. 主方法

Use 4 to 8 real execution steps.

For each step, compress to:

```text
Input → Operation → Output → Purpose → Next
```

Add `训练时` or `推理时` only when the behavior differs.

End with a closed loop:

\[
\text{Input}
\rightarrow
\text{Modules}
\rightarrow
\text{Loss or Reward}
\rightarrow
\text{Update}
\rightarrow
\text{Inference}
\]

### 4. 核心公式

Keep only equations that change understanding of the method.

Default limits:

- `ONE_PAGE`: 1 to 2 equations;
- `STANDARD`: 3 to 5 equations;
- `DEEP`: 5 to 8 equations.

For each equation, explain in three compact lines:

1. 算什么；
2. 位于哪一步；
3. 优化后改变什么行为。

Define only new symbols. Do not repeat the full symbol table.

### 5. 训练与推理

Include when the paper has multi stage training, teacher or judge components, iterative generation, sampling, test time adaptation, or training only privileged information.

Trace:

```text
supervision source
→ target, reward, or pseudo label
→ objective
→ trainable module
```

Then state the actual inference path and remove training only components.

### 6. 实例走流程

Include only when it clarifies a difficult connection.

Prefer a real example from the paper. Limit to 6 to 10 short lines.

Omit the section when it merely repeats the method chain.

### 7. 实验

Keep evidence tied to central claims.

Default limits in `STANDARD`:

- at most 5 main results;
- at most 3 ablations;
- at most 2 useful negative results;
- one short setup block.

Use:

```text
Observation → Supported conclusion
```

Keep units, split protocol, unseen condition, and comparison fairness when relevant.

### 8. 结论与边界

Use four compact groups:

- 论文明确贡献；
- 为什么有效；
- 依赖条件；
- 局限与研究解读。

Default limit: 6 to 10 short lines.

### Optional Memory Anchor

At the very end, add only when useful:

```text
一句话：...
关键词：A / B / C
主链：A → B → C → D
```

## 8. Evidence Anchors

Use light paper local anchors on central statements:

- `〔Sec. 3.2〕`
- `〔Eq. 4〕`
- `〔Alg. 1〕`
- `〔Fig. 2〕`
- `〔Tab. 3〕`
- `〔App. B〕`

Default maximum: 8 to 12 anchors in `STANDARD` mode.

Do not add an anchor to every sentence. Do not invent missing numbers.

If the host environment requires file citations, keep those citations in the response while retaining compact paper local anchors inside the note when useful.

## 9. Training Signal Map

For every learning based paper, identify the exact supervision source.

Possible sources include:

- labels;
- teacher outputs;
- teacher trajectories;
- reward model;
- environment reward;
- verifier or judge;
- pseudo labels;
- reconstruction targets;
- contrastive pairs;
- simulator outputs;
- physical equations;
- human preferences.

The note must show:

\[
\text{Source}
\rightarrow
\text{Target or Reward}
\rightarrow
\mathcal{L}
\rightarrow
\text{Updated Parameters}
\]

If the paper does not explain how a signal reaches model parameters, state that gap.

## 10. Formula Integrity

Preserve exactly:

- optimization direction;
- signs;
- conditioning variables;
- expectations;
- normalization terms;
- constraints;
- indices;
- stop gradient or detached terms;
- teacher and student direction in KL divergence.

Do not add formulas to make the paper appear more theoretical.

For additional reasoning, label it as an auxiliary derivation.

Read `references/evidence-audit.md` for equation, claim, and experiment checks.

## 11. Training and Inference Separation

Always answer these questions when relevant:

- Which modules are trainable?
- Which modules are frozen?
- Which components generate supervision?
- Which components exist only during data collection?
- Which components exist only during training?
- Which components remain at inference?
- Does inference use ground truth, future information, privileged geometry, or labels?
- Does inference generate sequentially, iteratively, or in one pass?

For multi stage training, represent every stage separately:

```text
Stage 1: data + objective + trainable modules + output checkpoint
Stage 2: data + objective + trainable modules + output checkpoint
Inference: required checkpoint and runtime modules
```

## 12. Experiment Audit

For central claims, check:

1. Same data and split?
2. Same backbone and input information?
3. Same compute or sampling budget?
4. Same evaluation protocol?
5. Any train test leakage?
6. What exactly is unseen?
7. Number of seeds and variation?
8. Real measurement, simulation, or both?
9. Are efficiency costs reported?
10. Does the ablation support contribution only, or also the claimed mechanism?

Use percentage points for absolute changes in percentages.

Do not infer statistical significance from bold values.

## 13. Hybrid and Iterative Methods

A paper may activate multiple mechanisms. Load only the relevant profiles, with a maximum of three method profiles unless the paper genuinely requires more.

For iterative or self evolving methods, expose the loop:

\[
\text{Model}_k
\rightarrow
\text{Generate or Interact}
\rightarrow
\text{Evaluate}
\rightarrow
\text{Construct Signal}
\rightarrow
\text{Train}
\rightarrow
\text{Model}_{k+1}
\]

State the stopping rule when provided.

## 14. Multiple Papers

Analyze every paper independently first.

Then compare only aligned dimensions:

- problem;
- input and output;
- core mechanism;
- supervision;
- training cost;
- inference path;
- assumptions;
- evaluation protocol;
- strengths;
- limitations.

Avoid merging terms that have different definitions across papers.

Use `templates/multi-paper-comparison.md`.

## 15. Research Transfer Mode

When explicitly requested, append a separate section after the faithful note:

```text
Original design
→ underlying principle
→ transferable condition
→ adaptation idea
→ unresolved risk
```

Clearly label untested proposals. Do not rewrite them as paper conclusions.

## 16. Language and Handwriting Style

Use clear Chinese with standard English technical terms where they improve precision.

Prefer:

- short sentences;
- arrows;
- compact equations;
- small aligned lists;
- one idea per line;
- concrete verbs;
- explicit objects and units.

Avoid:

- long background paragraphs;
- repeated summary language;
- generic praise;
- vague words such as “效果很好” without numbers;
- excessive headings;
- tables wider than four columns;
- more than two tables in `STANDARD` mode;
- decorative wording;
- complex sentence nesting;
- unnecessary uncommon words;
- artificial contrast sentence patterns.

Read `references/language-style.md`.

## 17. Failure Handling

### Partial paper

State the visible scope and avoid claims about unseen sections.

### Illegible equation, figure, or table

State what cannot be confirmed. Do not reconstruct from context alone.

### Main text and appendix conflict

Record both versions and the conflict location.

### Missing implementation detail

Use `论文未明确说明` and continue with the confirmed pipeline.

### No suitable real example

Either omit the example or provide a clearly marked constructed example.

### No important formula

Omit the formula section. Do not create one.

## 18. Final Quality Gate

Before returning the note, verify:

### Fidelity

- [ ] All important claims have paper support.
- [ ] Missing information is marked.
- [ ] Author claims and interpretation are separated.

### Routing

- [ ] Paper form is correct.
- [ ] Domain profile is correct.
- [ ] Method profiles match the actual mechanism.

### Logic

- [ ] Input and output are explicit.
- [ ] Method steps follow execution order.
- [ ] Training signal reaches the updated parameters.
- [ ] Training and inference are separated.
- [ ] The final loop closes.

### Mathematics

- [ ] Core symbols are defined.
- [ ] Equations match the source.
- [ ] Optimization effects are explained.

### Experiments

- [ ] Central claims map to evidence.
- [ ] Split and unseen settings are explicit.
- [ ] Important ablations and negative results are retained.
- [ ] Fairness and leakage risks are checked.

### Handwriting

- [ ] Output stays within the selected budget.
- [ ] Repetition is removed.
- [ ] Method steps are limited to useful granularity.
- [ ] Tables and formulas stay compact.
- [ ] A reader can recover the paper after several months.

If the note exceeds the budget, compress in this order:

1. remove repeated background;
2. merge adjacent method steps;
3. remove secondary experiment numbers;
4. shorten formula prose;
5. remove redundant example details;
6. keep limitations and training signal intact.

Never cut the central causal chain merely to satisfy the budget.

## 19. Supporting Files

- `references/routing.md`: routing logic and hybrid cases;
- `references/length-control.md`: handwritten budgets and compression algorithm;
- `references/paper-forms.md`: output rules by paper form;
- `references/domain-profiles.md`: domain specific semantics and audit questions;
- `references/method-profiles.md`: method specific execution and formula checks;
- `references/evidence-audit.md`: claim, formula, experiment, and contradiction audit;
- `references/language-style.md`: compact Chinese notebook style;
- `templates/`: ready output skeletons;
- `examples/`: synthetic style examples;
- `tests/`: acceptance and edge case checks.
