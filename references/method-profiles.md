# Method Mechanism Profiles

Load only the activated method sections. Each profile specifies the objects, execution chain, equations, training signal, inference path, and common audit points.

## AUTOREGRESSIVE_TRANSFORMER

Define:

- token and vocabulary;
- input and target sequence;
- embedding and positional information;
- causal mask;
- query, key, and value;
- logits and conditional probability;
- decoding strategy.

Core factorization when used by the paper:

\[
p(x_{1:T})=\prod_{t=1}^{T}p(x_t\mid x_{<t})
\]

Training chain:

```text
ground truth prefix
→ Transformer
→ next token logits
→ token loss
→ parameter update
```

Inference chain:

```text
predicted prefix
→ next token distribution
→ decoding
→ append token
→ repeat
```

Required questions:

1. What is one token physically or semantically?
2. Which tokens can attend to which tokens?
3. Does training use teacher forcing?
4. Does inference feed previous predictions back into context?
5. Where can exposure bias or error accumulation arise?
6. Is decoding greedy, beam based, sampled, or constrained?
7. Are there stop, invalid action, or padding tokens?

Attention audit:

```text
Q comes from which representation?
K and V come from which representation?
What information is retrieved?
What mask or bias constrains access?
```

Do not write “attention fuses features” without identifying direction and object.

## DIFFUSION_DISCRETE_DIFFUSION

Define:

- clean sample \(x_0\);
- corrupted state \(x_t\);
- terminal state \(x_T\);
- timestep \(t\);
- forward process;
- reverse model;
- corruption or noise schedule;
- model prediction target.

Training chain:

```text
x0
→ sample t
→ corrupt to xt
→ model prediction
→ target comparison
→ loss
→ update
```

Inference chain:

```text
initialize xT
→ reverse update
→ xT-1
→ ...
→ x0
```

Identify the parameterization exactly:

- noise \(\epsilon\);
- clean sample \(x_0\);
- score;
- velocity \(v\);
- posterior parameters;
- token distribution.

For discrete diffusion or Diffusion LM, identify:

- mask, replacement, deletion, insertion, or transition matrix corruption;
- whether all positions are predicted in parallel;
- remasking or confidence based scheduling;
- number of refinement steps;
- conditional information;
- variable length handling;
- absorbing states or special tokens.

Required questions:

1. Is the forward process fixed or learned?
2. Does training sample one timestep or unroll several?
3. What is predicted at each position?
4. Is the reverse transition exact, approximated, or heuristic?
5. What controls generation speed and quality?
6. How are invalid or already correct tokens treated?
7. Is there a train inference mismatch in the corruption distribution?

Do not state that iterative denoising eliminates error accumulation without evidence. Explain the dependency structure and report the actual experiment.

## FLOW_MATCHING

Define:

- source distribution \(p_0\);
- target distribution \(p_1\);
- time \(t\);
- interpolation path \(x_t\);
- target velocity field;
- learned vector field \(v_\theta(x,t)\);
- ODE solver.

Training chain:

```text
source sample + target sample + t
→ intermediate xt
→ target velocity
→ predicted velocity
→ regression loss
→ update
```

Inference chain:

```text
sample x0 from source
→ integrate learned ODE
→ x1 target sample
```

Audit:

- coupling between source and target;
- interpolation path;
- conditional versus unconditional field;
- solver steps and tolerance;
- exact or approximate likelihood;
- numerical integration cost;
- relation to diffusion claimed by the authors.

Do not merge flow matching and diffusion terminology unless the paper explicitly links them.

## RL_POLICY_OPTIMIZATION

Define when present:

\[
\pi_\theta(a\mid s),\quad V(s),\quad Q(s,a),\quad A(s,a),\quad R_t
\]

Trace:

```text
policy
→ rollout
→ rewards
→ returns or advantages
→ policy objective
→ update
→ new policy
```

Required questions:

1. What is the state or observation?
2. What is the action space?
3. Who provides reward?
4. Is reward sparse, dense, learned, or shaped?
5. How is advantage estimated?
6. Is there a critic or baseline?
7. Is data on policy or off policy?
8. What prevents unstable updates?

For PPO style methods:

```text
old policy rollout
→ probability ratio
→ advantage
→ clipped objective
→ policy update
```

Explain what clipping or a trust region constrains.

For language or agent RL, record:

- unit of action: token, turn, tool call, or trajectory;
- reward assignment across steps;
- KL to reference policy;
- rollout count and judge access;
- reward hacking checks.

## MULTI_AGENT

Define:

- agent identities and roles;
- shared or private observation;
- action and communication channel;
- shared or individual reward;
- coordination protocol;
- central training or decentralized execution.

Trace one interaction round:

```text
observations
→ individual decisions
→ messages or actions
→ joint environment transition
→ rewards
→ policy updates
```

Required questions:

1. Are policies shared?
2. Is communication learned or prompted?
3. Who aggregates proposals?
4. How are conflicts resolved?
5. Does performance come from more compute or genuine coordination?
6. Is the number of agents matched in baselines?
7. What happens when agents disagree or duplicate work?

Experiment focus:

- single agent baseline;
- same total token or rollout budget;
- communication ablation;
- role ablation;
- scalability with agent count;
- coordination failure cases.

## DISTILLATION

Identify:

- teacher;
- student;
- distillation object;
- target construction;
- temperature or filtering;
- training only and inference components.

Possible distillation objects:

- logits;
- token probabilities;
- features;
- attention maps;
- actions;
- trajectories;
- reasoning traces;
- values or policies;
- generated data.

Core chain:

```text
teacher
→ signal or trajectory
→ optional validation and filtering
→ distillation target
→ student objective
→ student update
```

Required questions:

1. Is the teacher frozen?
2. Does the student see the same input?
3. Is the target hard or soft?
4. Which KL direction or regression objective is used?
5. Are incorrect teacher outputs filtered?
6. Does filtering reduce diversity?
7. Is the teacher used during inference?
8. Is the reported gain due to teacher quality, extra data, or the distillation mechanism?

For trajectory distillation, separate:

```text
trajectory generation
→ trajectory validation
→ step or sequence target
→ student training
```

## PREFERENCE_ALIGNMENT

Define:

- prompt \(x\);
- chosen response \(y^+\);
- rejected response \(y^-\);
- policy model;
- reference model;
- reward model when present;
- preference source.

Possible stages:

```text
SFT
→ preference data
→ reward or direct preference objective
→ aligned policy
```

Required questions:

1. Who creates preference labels?
2. Are pairs on policy or from a fixed dataset?
3. Is a reference model used?
4. What probability ratio is optimized?
5. How is length bias handled?
6. Does the objective improve preference score at the cost of diversity or factuality?
7. Is evaluation human, model judged, or benchmark based?

For RLHF, separate reward model training from policy optimization.

For direct preference methods, explain the actual log probability difference rather than only naming the objective.

## CONTRASTIVE_SELF_SUPERVISED

Define:

- anchor;
- positive;
- negative;
- encoder;
- representation;
- similarity;
- temperature;
- augmentation or masking rule.

Trace:

```text
raw sample
→ views or pairs
→ encoders
→ representations
→ similarity scores
→ contrastive or predictive loss
→ update
```

Required questions:

1. How are positives constructed?
2. How are negatives sampled?
3. Can false negatives occur?
4. Are encoders shared or momentum updated?
5. Is collapse prevented explicitly?
6. What downstream task evaluates the representation?
7. Is the gain due to more data or the pretext objective?

Explain representation geometry:

```text
positive similarity increases
negative similarity decreases
→ class or semantic neighborhoods change
```

For masked or reconstruction based self supervision, identify what part of the original sample creates the target.

## GRAPH_MESSAGE_PASSING

Define:

- graph \(G=(V,E)\);
- node state \(h_i^{(l)}\);
- neighborhood \(\mathcal N(i)\);
- message;
- aggregation;
- update;
- readout.

Generic chain:

```text
neighbor states and edge features
→ messages
→ aggregation
→ node update
→ repeated layers
→ readout
```

Required questions:

1. How is the graph built?
2. What information crosses one edge?
3. Is aggregation sum, mean, max, attention, or learned?
4. Are self loops used?
5. Does the graph change by layer or time?
6. What is the receptive field after \(L\) layers?
7. Are there over smoothing, over squashing, or degree bias risks?

For graph attention, define how attention weights are normalized and what features generate them.

## PROBABILISTIC_EM_BAYES

Define:

- observed variable;
- latent variable;
- parameters;
- likelihood;
- prior;
- posterior;
- responsibility;
- evidence or marginal likelihood.

For EM:

```text
current parameters
→ E step: infer latent responsibility
→ M step: optimize parameters under responsibility
→ repeat
```

Required questions:

1. Which variable is latent?
2. What is fixed in each step?
3. Is the E step exact or approximate?
4. Is the M step closed form or numerical?
5. What initialization is used?
6. What convergence or local optimum issue exists?
7. Are priors or regularization included?

For Bayesian methods, distinguish:

- posterior inference;
- parameter estimation;
- posterior predictive distribution;
- uncertainty from data and model.

Do not call normalized scores a posterior unless the paper defines a probabilistic model.

## RETRIEVAL_RAG

Define:

- query;
- corpus;
- retriever;
- embedding or sparse score;
- candidate set;
- reranker;
- retrieved context;
- generator.

Trace:

```text
query
→ retrieval
→ top k candidates
→ optional reranking or filtering
→ context construction
→ generator
→ answer
```

Required questions:

1. Is retrieval used in training, inference, or both?
2. Is the retriever frozen, jointly trained, or updated separately?
3. What corpus and timestamp are used?
4. How are top k and context length selected?
5. Does evaluation separate retrieval and generation errors?
6. Can the answer be produced without retrieved evidence?
7. How are conflicting documents handled?
8. Is citation correctness evaluated?

Keep retrieval Recall or NDCG separate from answer accuracy.

## TEST_TIME_TRANSDUCTIVE

Define:

- source trained model;
- unlabeled test sample or batch;
- test time state;
- adaptation objective;
- pseudo label or neighborhood relation;
- reset policy between tasks.

Trace:

```text
pretrained model
→ current unlabeled test batch
→ test time objective or propagation
→ adapted state or predictions
→ output
```

Required questions:

1. Does the method access the full test batch?
2. Is future test data used?
3. Are model parameters updated or only predictions refined?
4. Is adaptation reset between tasks?
5. Are test labels used for model selection?
6. What happens under small batch or class imbalance?
7. Is the protocol inductive, transductive, online, or episodic?

Experiment focus:

- matched test batch size;
- no future leakage;
- adaptation compute;
- order sensitivity;
- collapse or error reinforcement;
- per task reset.

## META_FEW_SHOT

Define:

- task distribution;
- episode;
- support set;
- query set;
- inner loop;
- outer loop;
- adaptation steps.

Trace:

```text
sample task
→ support adaptation
→ query evaluation
→ meta objective
→ outer update
```

Required questions:

1. Are classes disjoint across meta train and meta test?
2. What is K way N shot?
3. Are support labels available at inference?
4. Which parameters adapt in the inner loop?
5. Is the comparison episodically matched?
6. Does performance depend on transductive access to query samples?

## CONTINUAL_LEARNING

Define:

- task or data stream;
- task boundary;
- replay buffer;
- regularizer;
- old and new tasks;
- forgetting metric;
- forward and backward transfer.

Trace:

```text
model at step k
→ new task data
→ replay or regularization
→ update
→ evaluation on old and new tasks
```

Required questions:

1. Are task identities known at inference?
2. Is replay memory allowed and how large?
3. Are old data or old models stored?
4. How are forgetting and average accuracy computed?
5. Is the stream class incremental, task incremental, or domain incremental?
6. Are compute and memory budgets matched?

## FEDERATED_LEARNING

Define:

- clients;
- local data distribution;
- server;
- communication round;
- local update;
- aggregation;
- privacy or security mechanism;
- client sampling.

Trace:

```text
server model
→ selected clients
→ local training
→ client updates
→ aggregation
→ next global model
```

Required questions:

1. Are client data IID or non IID?
2. How many local steps and rounds?
3. What is communicated?
4. Are client compute and communication costs reported?
5. Are privacy claims formal or empirical?
6. How are dropped or malicious clients handled?
7. Does evaluation include personalization?

## PHYSICS_INFORMED

Define:

- learned variable;
- governing equation;
- boundary and initial conditions;
- residual;
- data term;
- physical term;
- weighting.

Trace:

```text
input coordinates or conditions
→ model output
→ data residual + physical residual + boundary residual
→ composite objective
→ update
```

Required questions:

1. Is the physics constraint exact, soft, or used for data generation only?
2. Which derivatives are required?
3. Where are collocation points sampled?
4. How are loss weights balanced?
5. Does the physical term improve extrapolation or only regularize training?
6. Are violations measured independently?

## NEURAL_FIELD_IMPLICIT

Define:

- coordinate input;
- conditioning signal;
- implicit function;
- field output;
- sampling or rendering operation;
- resolution.

Trace:

```text
coordinate + condition
→ neural field
→ local value
→ integration or rendering
→ observable output
```

Required questions:

1. Is the representation continuous in coordinate space?
2. What positional encoding is used?
3. How are samples selected?
4. Is inference per coordinate or amortized?
5. What controls resolution and memory?
6. How is geometric or physical consistency evaluated?

## VAE_LATENT_VARIABLE

Define:

- encoder \(q_\phi(z\mid x)\);
- latent variable \(z\);
- prior \(p(z)\);
- decoder \(p_\theta(x\mid z)\);
- reconstruction term;
- KL term;
- reparameterization.

Trace:

```text
x
→ posterior parameters
→ sample z
→ decoder
→ reconstruction + KL
→ update encoder and decoder
```

Required questions:

1. What does the latent represent?
2. What posterior family is assumed?
3. How is sampling differentiated?
4. Is posterior collapse observed or addressed?
5. Is generation from the prior or an aggregated posterior?
6. What tradeoff does the KL weight create?

## GAN_ADVERSARIAL

Define:

- generator;
- discriminator or critic;
- real distribution;
- latent input;
- adversarial objective;
- update schedule.

Trace:

```text
noise or condition
→ generator sample
→ discriminator compares real and fake
→ alternating updates
```

Required questions:

1. What objective variant is used?
2. How many discriminator updates per generator update?
3. What stabilizers or regularizers are used?
4. Is mode collapse measured?
5. Are sample quality and diversity both evaluated?
6. Is the discriminator used at inference?

## OPTIMIZATION_ALGORITHM

Write the optimization problem first:

\[
\min_x f(x) \quad \text{s.t.}\quad g_i(x)\le 0,\; h_j(x)=0
\]

or the exact maximization form.

Define:

- decision variable;
- objective;
- constraints;
- feasible set;
- solver or update rule;
- stopping condition;
- complexity.

Trace:

```text
initial feasible or unconstrained state
→ update or subproblem
→ projection, dual step, or line search
→ stopping test
→ solution
```

Required questions:

1. What can the algorithm change?
2. What quantity is optimized physically?
3. Why is each constraint needed?
4. Is the problem convex, nonconvex, discrete, or stochastic?
5. Is the solution exact, approximate, or heuristic?
6. What guarantee is proven?
7. What baseline solver and runtime are used?

For alternating methods, state variables fixed in each step.

## CLASSICAL_SIGNAL_PROCESSING

Define:

- signal domain;
- noise and channel model;
- transform;
- estimator or filter;
- objective;
- assumptions such as stationarity or sparsity.

Trace:

```text
observed signal
→ transform or sufficient statistic
→ estimation or filtering
→ inverse transform or decision
```

Required questions:

1. What is measured physically?
2. What assumptions make the estimator valid?
3. What domain makes the structure simpler?
4. Is the estimator biased or unbiased?
5. What is the variance, resolution, or complexity tradeoff?
6. How does learned processing interact with the classical block?

Keep units and physical meaning attached to each symbol.

## SEARCH_PLANNING

Define:

- state space;
- action or transition;
- goal;
- path cost or utility;
- heuristic;
- frontier or beam;
- expansion and termination rule.

Trace:

```text
initial state
→ candidate expansion
→ scoring or heuristic
→ pruning
→ next frontier
→ goal or budget stop
```

Required questions:

1. Is the search complete or approximate?
2. Is the heuristic admissible or learned?
3. What budget limits nodes, depth, or rollouts?
4. How are duplicate states handled?
5. What is the branching factor?
6. Is the planner used during training, inference, or data generation?

## CAUSAL_ESTIMATION

Define:

- causal graph or structural equations;
- treatment, outcome, covariates;
- intervention;
- estimand;
- identification assumptions;
- estimator.

Trace:

```text
causal assumptions
→ identification formula
→ estimator
→ uncertainty or sensitivity
→ effect estimate
```

Required questions:

1. What causal quantity is identified?
2. Which assumptions are untestable?
3. Is overlap sufficient?
4. Is nuisance estimation cross fitted?
5. Are confidence intervals valid under the stated regime?
6. Does the paper test sensitivity to hidden confounding?

## SUPERVISED_PREDICTION

Define:

- input \(x\);
- target \(y\);
- predictor \(f_\theta\);
- loss;
- training distribution;
- evaluation split and metric.

Trace:

```text
labeled pair (x,y)
→ predictor
→ prediction
→ supervised loss
→ update
→ inference on x'
```

Required questions:

1. What label granularity is used?
2. Is the target noisy or imbalanced?
3. Does preprocessing use test statistics?
4. Is the split IID, grouped, spatial, temporal, or cross domain?
5. Is the metric aligned with the application objective?
6. Are calibration and uncertainty important?
