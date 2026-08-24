# Contributing

Contributions should improve paper fidelity, routing accuracy, handwritten compression, or domain coverage.

## Contribution Types

- add or refine a domain profile;
- add or refine a method mechanism profile;
- improve a paper form template;
- add an edge case or acceptance test;
- correct mathematical or experimental audit rules;
- add a synthetic style example.

## Adding a Profile

A new profile should contain:

1. objects and symbols that must be defined;
2. the real execution chain;
3. training signal and inference distinctions;
4. equations or objectives that require special handling;
5. experiment protocol checks;
6. common leakage, fairness, or interpretation risks;
7. conditions under which the profile should not be activated.

Keep profiles modular. Avoid repeating universal rules already present in `SKILL.md`.

## Style Requirements

- Use clear Chinese or concise English.
- Keep one idea per line where possible.
- Avoid generic claims and repeated explanations.
- Preserve exact mathematical direction and conditioning.
- Mark synthetic examples clearly.
- Do not add a profile solely because a fashionable term appears in a paper.

## Validation

Before submitting a change, run through:

- `tests/acceptance-checklist.md`;
- relevant cases in `tests/edge-cases.md`;
- at least one synthetic or public paper example;
- length checks for `ONE_PAGE` and `STANDARD` modes.

A contribution should not increase default note length unless it adds information needed to reconstruct the paper.
