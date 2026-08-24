# Routing Rules

Use a three axis route:

\[
\text{Paper Form} + \text{Domain} + \text{Method Mechanism}
\]

The route controls what to inspect and what to write. It should not force the paper into a fixed template.

## 1. Routing Order

1. Determine the paper form from its main contribution.
2. Determine the domain from the task objects and evaluation setting.
3. Determine the primary mechanism from the actual computational core.
4. Add at most two secondary mechanisms that materially affect training or inference.
5. Select output mode and length budget.

## 2. Paper Form Decision

Use `METHOD` when the main contribution is a new model, algorithm, objective, or training procedure.

Use `THEORY` when the central contribution is a theorem, bound, proof, identifiability result, convergence result, or formal characterization.

Use `BENCHMARK_DATASET` when task construction, data collection, split protocol, metric, or evaluation suite is the main contribution.

Use `SYSTEM` when the central contribution is an implemented system with data path, scheduling, hardware, runtime, memory, communication, or deployment design.

Use `SURVEY_TAXONOMY` when the contribution is field organization, taxonomy, comparison, and open questions.

Use `EMPIRICAL_ANALYSIS` when the paper mainly measures, diagnoses, or explains behavior without proposing a substantial new method.

Use `POSITION_PERSPECTIVE` when the paper argues for a research direction or conceptual framework.

Use `REPLICATION_REASSESSMENT` when the paper verifies, challenges, or reproduces earlier claims.

## 3. Domain Decision

Choose the domain based on the object being modeled and the evaluation environment, not the architecture name.

Examples:

- an LLM controlling web tools → `AGENT` primary, `LLM_NLP` secondary;
- a Transformer for channel path prediction → `WIRELESS_SIGNAL` primary;
- diffusion for text generation → `LLM_NLP` primary;
- graph model for molecules → `GRAPH_GEOMETRIC` primary, `SCIENTIFIC_ML_PHYSICS` secondary;
- vision language navigation → `ROBOTICS_CONTROL` primary, `MULTIMODAL` secondary.

## 4. Method Decision

Choose the method from the core update or inference mechanism.

Examples:

- next token factorization → `AUTOREGRESSIVE_TRANSFORMER`;
- iterative token corruption and reconstruction → `DIFFUSION_DISCRETE_DIFFUSION`;
- rollout, reward, advantage, policy update → `RL_POLICY_OPTIMIZATION`;
- teacher outputs or trajectories supervise a student → `DISTILLATION`;
- graph neighborhood aggregation → `GRAPH_MESSAGE_PASSING`;
- latent responsibility and alternating optimization → `PROBABILISTIC_EM_BAYES`;
- adaptation on unlabeled test batch → `TEST_TIME_TRANSDUCTIVE`.

## 5. Hybrid Precedence

When mechanisms overlap, select the mechanism that defines the learning signal as primary.

Examples:

### Agent trajectory distillation

```text
Form: METHOD
Domain: AGENT
Primary method: DISTILLATION
Secondary: RL_POLICY_OPTIMIZATION when reward or policy updates are present
```

### Diffusion language model

```text
Form: METHOD
Domain: LLM_NLP
Primary method: DIFFUSION_DISCRETE_DIFFUSION
Secondary: AUTOREGRESSIVE_TRANSFORMER only if an AR component remains central
```

### Graph based wireless predictor

```text
Form: METHOD
Domain: WIRELESS_SIGNAL
Secondary domain: GRAPH_GEOMETRIC
Primary method: GRAPH_MESSAGE_PASSING
Secondary: SUPERVISED_PREDICTION
```

### RAG Agent

```text
Form: METHOD
Domain: AGENT
Primary method: RETRIEVAL_RAG
Secondary: SEARCH_PLANNING
```

### Physics guided diffusion for radio maps

```text
Form: METHOD
Domain: WIRELESS_SIGNAL
Secondary domain: SCIENTIFIC_ML_PHYSICS
Primary method: DIFFUSION_DISCRETE_DIFFUSION
Secondary: PHYSICS_INFORMED
```

## 6. Ambiguous Cases

When classification is uncertain:

1. Use the paper's actual input, update rule, and inference loop as evidence.
2. Prefer `GENERAL_ML` over an unsupported specialist domain.
3. Prefer `SUPERVISED_PREDICTION` over a fashionable label that the algorithm does not implement.
4. Mention ambiguity only when it changes the note structure or interpretation.

## 7. Route to Output Mapping

| Route feature | Mandatory note emphasis |
|---|---|
| multi stage training | separate every stage and checkpoint |
| iterative inference | show loop, initialization, update, stop rule |
| privileged training information | state availability at training and inference |
| theory | assumptions before theorem |
| benchmark | data construction, split, metric, leakage |
| system | data path, bottleneck, runtime metrics |
| survey | taxonomy and comparison, no forced loss pipeline |
| empirical analysis | measured phenomenon, controls, alternative explanation |
| hybrid method | show where mechanisms connect |

## 8. Do Not Over Route

Do not load a profile merely because a term appears in related work.

Examples:

- a Transformer backbone alone does not require `AUTOREGRESSIVE_TRANSFORMER`;
- a graph shaped dataset alone does not require `GRAPH_MESSAGE_PASSING`;
- a KL term alone does not make the paper `DISTILLATION`;
- a language model used as a frozen evaluator does not make the domain `LLM_NLP` primary;
- a stochastic process alone does not make the method diffusion.
