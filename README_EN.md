# Paper Notebook Notes

A Markdown skill for turning research papers into compact handwritten notebook notes.

The skill first reconstructs the full paper logic, then compresses it while preserving the task, method, equations, training signal, inference path, experimental evidence, assumptions, and limitations.

## Features

- Three axis routing: paper form, research domain, and method mechanism.
- Supports method, theory, benchmark, system, survey, empirical, perspective, and replication papers.
- Domain profiles for agents, LLMs, vision, multimodal learning, graphs, wireless systems, robotics, time series, causal inference, distributed systems, and scientific machine learning.
- Method profiles for autoregressive Transformers, diffusion, flow matching, reinforcement learning, distillation, preference alignment, RAG, EM, test time adaptation, federated learning, and more.
- Explicit supervision tracing:

```text
source → target or reward → objective → gradient recipient
```

- Separate training, data generation, validation, adaptation, and deployment inference.
- Formula integrity, claim to evidence mapping, fairness checks, leakage checks, and negative result extraction.
- Strict budgets for handwritten length, equations, symbols, method steps, experiment results, and tables.

## Default Length

`STANDARD` mode targets:

- 50 to 80 short lines;
- 1500 to 2300 Chinese characters, with a 2800 character hard cap;
- 3 to 5 core equations;
- 8 to 12 symbols;
- 3 to 5 main results;
- 2 to 3 ablations;
- no more than two small tables.

## Structure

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
├── templates/
├── examples/
└── tests/
```

The main behavior is defined in `SKILL.md`. Detailed profiles are loaded from `references/` only when activated by routing.

## Usage

Place the entire directory in a skill location supported by the host application and load `SKILL.md`.

Example:

```text
Use paper-notebook-notes in STANDARD mode. Read the paper carefully and produce Chinese handwritten notebook notes grounded in the original equations, algorithms, figures, tables, and appendix.
```

One page mode:

```text
Use ONE_PAGE mode. Keep the task, core mechanism, one decisive equation, main result, and limitations.
```

Method mode:

```text
Use METHOD_FOCUS mode. Trace every module from input to output, identify the supervision source, show parameter updates, and close the inference loop.
```

## License

MIT License. See `LICENSE`.
