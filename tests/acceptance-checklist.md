# Acceptance Checklist

Use this checklist to evaluate a generated note or a modification to the skill.

## A. Fidelity

- [ ] Every central statement can be located in the paper.
- [ ] Missing details are marked instead of inferred.
- [ ] Constructed examples are labeled.
- [ ] Auxiliary derivations are labeled.
- [ ] Main text and appendix conflicts are reported.

## B. Routing

- [ ] Paper form matches the main contribution.
- [ ] Domain is chosen from the task object and setting.
- [ ] Primary method matches the actual update or inference mechanism.
- [ ] Secondary profiles are limited to mechanisms that change interpretation.
- [ ] Profiles triggered only by related work terminology are removed.

## C. Problem and Symbols

- [ ] Input and output are explicit.
- [ ] Existing limitation is specific.
- [ ] Important assumptions are stated.
- [ ] Symbols are defined before equations.
- [ ] Symbol reuse and ambiguity are flagged.

## D. Method

- [ ] Steps follow execution order.
- [ ] Every step has an input and output.
- [ ] The reason for each central module is clear.
- [ ] Outputs connect to later modules.
- [ ] The full loop closes.

## E. Training Signal

- [ ] Supervision source is identified.
- [ ] Filtering or target construction is shown.
- [ ] Objective is identified.
- [ ] Trainable parameters are identified.
- [ ] Frozen and training only components are identified.

## F. Inference

- [ ] Actual inference inputs are explicit.
- [ ] Training only components are removed.
- [ ] Iterative, autoregressive, or one pass behavior is clear.
- [ ] Initialization and stopping rule are included when relevant.
- [ ] Privileged information is audited.

## G. Mathematics

- [ ] Optimization direction is correct.
- [ ] Conditioning and expectation variables are correct.
- [ ] KL direction is correct.
- [ ] Composite loss terms have separate roles.
- [ ] Formula explanations state learning effects.

## H. Experiments

- [ ] Main claim maps to a result.
- [ ] Unseen unit is explicit.
- [ ] Baseline access and compute are checked.
- [ ] Important ablations are included.
- [ ] Useful negative results are included.
- [ ] Percentage points and units are correct.

## I. Handwriting Length

- [ ] Selected mode is respected.
- [ ] No duplicated contribution text.
- [ ] Symbol table stays within budget.
- [ ] Formula count stays within budget.
- [ ] Method has 4 to 8 useful steps in `STANDARD`.
- [ ] Experiment section contains only decisive evidence.
- [ ] Tables are small and limited.
- [ ] No paragraph is unnecessarily long.

## J. Recovery Test

After reading only the note, can the reader answer:

1. What problem is solved?
2. What are the input and output?
3. Why does the problem exist?
4. What is the actual computation chain?
5. Where does supervision come from?
6. Which parameters are updated?
7. How does inference run?
8. What do the core equations change?
9. Which experiments support which claims?
10. What assumptions and limitations remain?

A `STANDARD` note passes when all ten questions can be answered without exceeding its hard length cap.
