# Evidence, Formula, and Experiment Audit

Use this file during internal reconstruction. Emit only the findings that matter for the selected note mode.

## 1. Source Priority

Use sources in this order when reconstructing the paper:

1. formal problem statement;
2. equations and definitions;
3. algorithm pseudocode;
4. method text;
5. figure and caption;
6. experiment protocol;
7. appendix and supplementary material;
8. abstract and introduction claims.

The abstract is useful for locating claims. It is insufficient for confirming implementation details.

## 2. Claim Types

Classify central statements as:

### Author claim

A claim explicitly made by the paper.

### Direct observation

A numerical or qualitative result visible in an experiment.

### Supported conclusion

A conclusion aligned with the protocol and evidence.

### Mechanism interpretation

An explanation for why a result occurs. It may require additional evidence.

### Unsupported or under supported claim

The available experiment does not isolate or test the claim adequately.

Use a compact map internally:

| Claim | Evidence | Location | Alternative explanation | Strength |
|---|---|---|---|---|

Strength labels:

- strong;
- moderate;
- weak;
- unsupported.

Do not print the table unless the user requests reviewer mode or the paper contains disputed claims.

## 3. Formula Audit

For each retained equation, verify:

- every symbol is defined;
- random variables and conditioning are correct;
- scalar, vector, matrix, set, and distribution roles are clear;
- signs and normalization match the source;
- minimization or maximization direction is preserved;
- expectation sampling source is identified;
- gradient paths are clear;
- stop gradient, detached teacher, target network, or frozen encoder is noted;
- constraints and feasible set are retained;
- equation number and local context match.

### KL divergence direction

When KL appears, identify both distributions and direction:

\[
D_{\mathrm{KL}}(P\|Q)
\]

Explain which distribution weights the expectation and what behavior that direction encourages. Do not swap teacher and student.

### Composite loss

For:

\[
\mathcal L=\sum_i \lambda_i\mathcal L_i
\]

state:

- role of each term;
- whether weights are fixed or scheduled;
- which modules each term updates;
- whether terms compete or regularize.

### Alternating optimization

State what is fixed and what is updated in every substep.

### Theorem

List assumptions before the conclusion. Record finite sample, asymptotic, probabilistic, or deterministic scope.

## 4. Training Signal Audit

Construct:

```text
source
→ raw supervision
→ filtering or transformation
→ target, reward, or pseudo label
→ objective
→ gradient recipient
```

Check for:

- data produced by the same model being trained;
- reward hacking or judge bias;
- pseudo label confidence;
- teacher errors;
- target leakage;
- privileged information;
- mismatch between training objective and evaluation metric.

## 5. Experiment Fairness Audit

Check matched conditions:

- dataset and preprocessing;
- split and number of examples;
- input modalities and privileged information;
- backbone and parameter count;
- pretraining data;
- compute budget;
- sampling steps or rollout count;
- prompt and tool access;
- hyperparameter search;
- test time augmentation;
- metric implementation.

If a baseline is disadvantaged, note the exact difference.

## 6. Generalization Audit

Replace vague `unseen` language with the held out unit:

- sample;
- class;
- task;
- user;
- location;
- environment;
- map;
- graph;
- domain;
- time period;
- frequency;
- hardware;
- model family.

Check whether the split truly prevents nearby or related information from crossing into training.

## 7. Statistical Audit

Record when available:

- number of seeds;
- mean and standard deviation;
- confidence interval;
- significance test;
- sample size;
- multiple comparison correction.

Do not infer significance from formatting.

A small gain with no variance estimate should be written as an observed difference, not a reliable improvement.

## 8. Ablation Audit

An ablation may support:

- component contribution;
- sensitivity to a hyperparameter;
- robustness;
- efficiency tradeoff.

It does not automatically prove the author's proposed mechanism.

For each ablation:

```text
change
→ numerical effect
→ direct conclusion
→ mechanism interpretation, if supported
```

## 9. Negative Result Audit

Retain a negative result when it changes understanding or saves future effort.

Examples:

- additional depth hurts;
- larger context saturates;
- extra loss conflicts with the main objective;
- teacher filtering removes too much diversity;
- a stronger backbone gives little gain;
- a method fails under domain shift;
- compute rises without meaningful improvement.

Do not fill the note with minor unsuccessful settings.

## 10. Contradiction Audit

Check consistency across:

- abstract and result tables;
- main text and algorithm;
- equation and implementation description;
- figure and caption;
- main text and appendix;
- reported dataset size and split counts;
- claimed inference inputs and actual evaluation inputs.

When conflict exists:

```text
Conflict: main text says A; appendix says B. The current material does not resolve which implementation was used.
```

## 11. Information Leakage Audit

Look for:

- labels used to construct graph edges;
- future observations in temporal features;
- test statistics used for normalization;
- environment identity leaked through metadata;
- same user, scene, subject, or Tx appearing across splits;
- generated test questions present in pretraining or prompts;
- teacher or judge access to ground truth unavailable at deployment;
- oracle candidate sets.

State whether privileged information is used only during training or remains required during inference.

## 12. Compute and Cost Audit

Record when central to the claim:

- parameters;
- FLOPs;
- training hours;
- GPUs;
- inference latency;
- sampling steps;
- rollouts;
- tool or API calls;
- memory;
- energy;
- simulator or ray tracing cost.

Quality gains should be interpreted together with cost when the comparison is materially asymmetric.

## 13. Reproducibility Audit

Check whether the paper provides:

- code;
- data;
- prompts;
- random seeds;
- hyperparameters;
- model checkpoints;
- exact split;
- evaluation script;
- hardware;
- dependency versions.

In ordinary notebook mode, summarize only the missing item that materially blocks reproduction.
