# Domain Profiles

Load only the sections activated by the router. Each profile adds domain semantics, required distinctions, and experiment checks.

## AGENT

Define when present:

- state \(s_t\);
- observation \(o_t\);
- action \(a_t\);
- reward \(r_t\);
- policy \(\pi_\theta\);
- trajectory \(\tau\);
- environment;
- tool;
- planner, actor, critic, verifier, judge, teacher, memory.

Reconstruct the interaction loop:

\[
s_t \rightarrow o_t \rightarrow \pi_\theta \rightarrow a_t
\rightarrow \text{Environment} \rightarrow s_{t+1}
\]

Audit distinctions:

- state versus observation;
- thought or reasoning versus action;
- text generation versus environment action;
- trajectory versus single response;
- tool result versus reward;
- judge score versus environment reward;
- training rollout versus inference rollout.

Required questions:

1. Who creates the task?
2. Who generates the trajectory?
3. Who checks correctness?
4. How is the check converted into supervision?
5. Is memory persistent across episodes?
6. Which components remain at inference?
7. Are hidden reasoning traces supervised or only sampled?

Experiment focus:

- task success and partial success;
- tool call accuracy;
- trajectory length and cost;
- judge reliability;
- environment leakage;
- performance with and without memory, planning, reflection, or verification;
- number of rollouts and API calls.

## LLM_NLP

Define:

- prompt, context, token, vocabulary;
- input sequence and target sequence;
- logits and token probability;
- tokenizer;
- decoding method;
- context window;
- base model and trainable modules.

Trace:

```text
text or structured input
→ tokenization
→ model context
→ token or sequence prediction
→ decoding
→ output
```

Audit distinctions:

- pretraining, supervised fine tuning, preference tuning, and inference;
- teacher forcing versus free running generation;
- visible answer tokens versus latent states;
- prompt template versus learned parameters;
- exact match, semantic score, and model judged score;
- context length effects versus reasoning quality.

Record when reported:

- model size;
- tokenizer and vocabulary;
- prompt format;
- trainable parameter fraction;
- temperature, top p, top k, beam width;
- generation length;
- contamination checks.

## CV_VIDEO

Define:

- image or video input;
- spatial and temporal resolution;
- feature map;
- backbone, neck, head;
- prediction target;
- augmentation;
- pretraining source.

Trace:

```text
image or frames
→ encoder
→ spatial or temporal features
→ fusion or pyramid
→ task head
→ prediction
```

Task specific checks:

### Classification

- class label, top 1 or top k, calibration.

### Detection

- proposal, box, confidence, IoU, AP or mAP.

### Segmentation

- pixel or mask output, Dice, IoU, mIoU.

### Video

- frame sampling, temporal window, causal or bidirectional access.

Audit:

- image resolution and crop policy;
- pretrained backbone fairness;
- test time augmentation;
- class imbalance;
- spatial leakage between train and test;
- synthetic versus real images.

## MULTIMODAL

Define each modality separately:

```text
modality A → encoder A → tokens or features A
modality B → encoder B → tokens or features B
```

Then identify the first actual fusion point:

- projection;
- concatenation;
- cross attention;
- shared latent space;
- adapter;
- query tokens;
- late score fusion.

Required questions:

1. Which modality queries which modality?
2. Are encoders frozen?
3. Is alignment trained before task tuning?
4. What happens when one modality is missing or noisy?
5. Are paired data required?
6. Does the model use modality specific labels?

Experiment focus:

- unimodal baselines;
- fusion ablation;
- missing modality robustness;
- cross dataset transfer;
- alignment quality versus downstream quality;
- compute added by each encoder.

## GRAPH_GEOMETRIC

Define the graph before the network:

\[
G=(V,E)
\]

State:

- what a node represents;
- how an edge is created;
- direction, weight, and type;
- node and edge features;
- static or dynamic construction;
- neighborhood and readout.

Trace:

```text
raw objects
→ graph construction
→ messages
→ aggregation
→ node or edge update
→ graph readout
→ prediction
```

Required questions:

1. Does graph construction use labels or future information?
2. What information can move after \(L\) layers?
3. Is the graph recomputed during inference?
4. How are isolated or high degree nodes handled?
5. Is positional or geometric information preserved?

Experiment focus:

- graph construction ablation;
- edge feature ablation;
- depth and over smoothing;
- graph size and complexity;
- unseen graph or node generalization;
- comparison with non graph baselines.

## ROBOTICS_CONTROL

Define:

- physical state \(x_t\);
- observation \(o_t\);
- control input \(u_t\) or action \(a_t\);
- dynamics;
- planner;
- controller;
- cost or reward;
- safety and physical constraints;
- simulator and hardware.

Trace:

```text
sensor observation
→ perception
→ state estimate
→ planning or policy
→ control command
→ robot and environment
→ next observation
```

Required distinctions:

- simulation versus real hardware;
- open loop versus closed loop;
- planning horizon versus control frequency;
- policy output versus low level actuator command;
- collision avoidance versus task reward;
- sim to real adaptation.

Experiment focus:

- task success;
- collision and safety violation;
- control frequency and latency;
- trajectory length or energy;
- real robot trials and failure counts;
- robustness to sensor or dynamics shift.

## WIRELESS_SIGNAL

Connect every mathematical object to physical meaning.

Define only when relevant:

- transmitter and receiver;
- channel and propagation environment;
- path, ray, or multipath component;
- CSI, CIR, CFR;
- RSS, RSRP, SNR, SINR;
- delay, phase, amplitude, AoA, AoD;
- antenna, frequency, bandwidth;
- geometry, LoS, NLoS;
- map, grid, trajectory, user location.

Trace the physical and model chains together:

```text
Tx and environment
→ propagation or measurement
→ signal representation
→ model input
→ prediction
→ physical metric or decision
```

Required questions:

1. Is data measured, simulated, ray traced, or mixed?
2. Is the setting 2D or 3D, static or dynamic?
3. What channel knowledge is assumed at inference?
4. Are LoS labels, exact geometry, perfect CSI, or future paths privileged inputs?
5. What units and reference levels are used?
6. Does the split hold out locations, maps, Tx, Rx, frequencies, or environments?
7. Is the target path level, link level, beam level, or map level?

Experiment focus:

- seen versus unseen environment;
- spatial split and leakage;
- measured versus simulated validation;
- dB, dBm, degree, meter, second, or Hz units;
- path accuracy versus end metric such as RSS or beam gain;
- compute and sampling cost for ray tracing or simulation;
- physical consistency and violation cases.

## SYSTEMS_DISTRIBUTED

Define:

- workload;
- architecture components;
- deployment topology;
- data path and control path;
- scheduler;
- cache, memory, storage, network, accelerator;
- failure model.

Trace:

```text
request or workload
→ admission and scheduling
→ compute and communication
→ storage or cache
→ response
```

Required questions:

1. What is the bottleneck before the proposed design?
2. Which resource is saved or traded?
3. What happens under load growth?
4. What consistency or reliability guarantee is preserved?
5. Are hardware and software versions matched across baselines?

Experiment focus:

- latency distribution, not only average;
- throughput and saturation point;
- memory and storage footprint;
- communication volume;
- energy and cost;
- fault recovery;
- scale and workload diversity.

## TIME_SERIES

Define:

- observation sequence;
- time index and sampling interval;
- forecasting horizon;
- context window;
- covariates;
- missingness;
- seasonality and trend;
- probabilistic or point forecast.

Trace:

```text
historical window + covariates
→ temporal representation
→ forecast distribution or values
→ horizon specific evaluation
```

Required questions:

1. Is the split chronological?
2. Are future covariates truly available?
3. Is normalization fitted only on training data?
4. Are overlapping windows causing leakage?
5. Does evaluation aggregate across horizons?
6. Is uncertainty calibrated?

Experiment focus:

- horizon wise error;
- rolling or fixed origin evaluation;
- missing data robustness;
- distribution shift across time;
- seasonal naive baselines;
- deterministic and probabilistic metrics.

## CAUSAL

Define:

- treatment \(T\);
- outcome \(Y\);
- covariates \(X\);
- potential outcomes;
- intervention;
- causal estimand;
- confounder, mediator, collider when used.

Required chain:

```text
causal question
→ identification assumptions
→ estimand
→ estimator
→ uncertainty
→ sensitivity or falsification
```

Required questions:

1. Which assumptions identify the effect?
2. Are positivity, consistency, exchangeability, or exclusion restrictions required?
3. Is the target ATE, ATT, CATE, mediation effect, or another estimand?
4. Does the experiment establish causality or only prediction?
5. Are hidden confounders addressed?

Experiment focus:

- synthetic ground truth;
- semi synthetic evaluation;
- overlap diagnostics;
- sensitivity analysis;
- confidence intervals;
- policy value or effect estimation error.

## IR_RECOMMENDER

Define:

- query, user, item, document;
- candidate set;
- retrieval, ranking, reranking;
- interaction log;
- relevance or feedback;
- exposure and position bias;
- online versus offline evaluation.

Trace:

```text
query or user state
→ candidate generation
→ scoring
→ ranking
→ exposure
→ feedback
```

Required questions:

1. How are negatives sampled?
2. Does the split avoid user or item leakage?
3. Is feedback implicit or explicit?
4. Are propensity and exposure bias handled?
5. Is the metric computed on the full corpus or sampled candidates?

Experiment focus:

- Recall, NDCG, MRR, Hit Rate;
- cold start;
- long tail behavior;
- online A/B evidence;
- retrieval latency;
- candidate pool fairness.

## SCIENTIFIC_ML_PHYSICS

Define:

- physical state and units;
- governing equations;
- boundary and initial conditions;
- simulation or measurement source;
- discretization;
- conservation or symmetry;
- surrogate target.

Trace:

```text
physical condition
→ representation
→ learned operator or surrogate
→ physical output
→ residual or conservation check
```

Required questions:

1. Which physical laws enter the model or loss?
2. Are constraints exact, soft, or post processed?
3. Is training data generated by the same solver used for evaluation?
4. What resolution and parameter ranges are unseen?
5. Does the model preserve units and invariances?

Experiment focus:

- field error and derived physical quantities;
- conservation residual;
- extrapolation across parameters or geometry;
- resolution transfer;
- speedup relative to solver;
- failure outside the training regime.

## BIO_MEDICAL

Define:

- biological or clinical unit;
- cohort and inclusion criteria;
- label source;
- modality;
- endpoint;
- patient, sample, slide, or site split;
- intended use.

Required questions:

1. Is the split patient independent and site independent?
2. Are labels based on expert review, test results, or proxies?
3. Is there class, demographic, or site imbalance?
4. Is the result retrospective or prospective?
5. Does the paper evaluate calibration and clinically meaningful thresholds?
6. Are claims limited to the studied cohort?

Experiment focus:

- external validation;
- confidence intervals;
- sensitivity and specificity;
- subgroup analysis;
- missing data;
- deployment assumptions.

Do not add medical advice or clinical interpretation beyond the paper.

## GENERAL_ML

Use the universal chain:

```text
data
→ representation
→ predictor or generator
→ objective
→ optimization
→ inference
→ evaluation
```

Activate a method profile for the actual mechanism. Keep domain specific claims conservative when the paper does not provide a clear application setting.
