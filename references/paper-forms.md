# Paper Form Profiles

Select the profile that matches the paper's main contribution. The profile changes the note structure and the evidence audit.

## METHOD

Focus chain:

```text
problem → design → modules → objective → update → inference → evidence
```

Required:

- task input and output;
- central design choice;
- real execution order;
- supervision source;
- trainable and frozen components;
- inference path;
- full model result and decisive ablations.

Avoid spending space on a complete literature taxonomy.

## THEORY

Focus chain:

```text
definition → assumptions → lemma → theorem → implication → empirical relevance
```

Required:

- formal problem;
- every assumption needed by the theorem;
- statement of the main guarantee;
- proof idea, with the dependency between lemmas;
- what the result does and does not guarantee;
- relation between theory and experiments.

For each theorem:

```text
条件：...
结论：...
直觉：...
证明主链：...
边界：...
```

Do not copy long algebra unless the algebra contains the key idea.

## BENCHMARK_DATASET

Focus chain:

```text
capability claim → data construction → split → metric → baseline protocol → findings
```

Required:

- data source and filtering;
- annotation process;
- split unit and leakage prevention;
- what is seen and unseen;
- metric definition and what it rewards;
- baseline access to information;
- benchmark limitations and representativeness.

Treat dataset and evaluation protocol as the method.

## SYSTEM

Focus chain:

```text
workload → architecture → data path → bottleneck → design → runtime effect
```

Required:

- components and deployment environment;
- data and control path;
- compute, memory, communication, or I/O bottleneck;
- scheduling, caching, parallelism, or hardware choices;
- latency, throughput, memory, energy, reliability, and scale;
- comparison under matched hardware and workload.

Explain where the measured speedup comes from operationally.

## SURVEY_TAXONOMY

Focus chain:

```text
field scope → taxonomy axes → method families → tradeoffs → gaps
```

Required:

- inclusion scope and time range;
- taxonomy dimensions;
- representative families;
- comparison criteria;
- consensus, disagreement, and open problems;
- authors' organization versus the reader's interpretation.

Do not force a training loss or inference pipeline.

## EMPIRICAL_ANALYSIS

Focus chain:

```text
question → measurement design → controls → observation → alternative explanation → boundary
```

Required:

- exact hypothesis or research question;
- datasets and controlled variables;
- measurement procedure;
- robustness checks;
- correlation versus causation;
- failed hypotheses and null results;
- scope of generalization.

## POSITION_PERSPECTIVE

Focus chain:

```text
current problem → proposed viewpoint → supporting evidence → implications → unresolved objections
```

Required:

- central thesis;
- definitions introduced by the authors;
- evidence type;
- actionable implications;
- assumptions and counterarguments.

Clearly distinguish argument from empirical validation.

## REPLICATION_REASSESSMENT

Focus chain:

```text
original claim → reproduction protocol → deviations → results → explanation → revised conclusion
```

Required:

- original claim and setup;
- exact reproduction conditions;
- implementation or data differences;
- matched and unmatched factors;
- successful and failed replications;
- revised scope of the original claim.
