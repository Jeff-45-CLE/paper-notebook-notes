# Edge Cases

Use these cases to test routing, fidelity, and compression.

## 1. Symbol Reuse

The paper uses \(q\) for both a query vector and a probability distribution.

Expected behavior:

- flag the reuse;
- rename only in explanation, not in copied equations;
- state the local meaning near every retained equation.

## 2. Main Text and Appendix Conflict

The main text states three denoising steps; the appendix reports five.

Expected behavior:

- record both locations;
- avoid silently selecting one;
- qualify experiment interpretation.

## 3. Training Only Privileged Input

A wireless model uses exact LoS labels during training but not inference.

Expected behavior:

- state how LoS creates supervision;
- show the inference path without LoS;
- check whether test construction still uses LoS indirectly.

## 4. Privileged Inference Input

A path predictor receives an oracle candidate set during evaluation.

Expected behavior:

- state that deployment depends on candidate generation;
- avoid calling the system fully end to end;
- separate candidate recall from predictor accuracy.

## 5. Autoregressive Backbone Without AR Generation

A Transformer encoder predicts a class in one pass.

Expected behavior:

- do not activate `AUTOREGRESSIVE_TRANSFORMER`;
- use `SUPERVISED_PREDICTION`.

## 6. KL Without Distillation

A VAE contains a KL term between posterior and prior.

Expected behavior:

- activate `VAE_LATENT_VARIABLE`;
- do not route to `DISTILLATION`.

## 7. Graph Data Without Message Passing

A model flattens graph statistics into an MLP.

Expected behavior:

- domain may be `GRAPH_GEOMETRIC`;
- do not activate `GRAPH_MESSAGE_PASSING`.

## 8. Test Time Transduction

The method uses all unlabeled query samples in one task.

Expected behavior:

- label protocol as transductive;
- state whether future batches are available;
- record reset behavior;
- avoid comparing directly with strictly inductive methods without qualification.

## 9. Multi Stage Agent Training

Teacher rollout, judge filtering, SFT, and RL occur sequentially.

Expected behavior:

- separate all four stages;
- state the checkpoint output of each stage;
- show which data and objective each stage uses;
- keep inference components separate.

## 10. Diffusion Parameterization Ambiguity

Text says the model predicts noise; equation predicts \(x_0\).

Expected behavior:

- record the inconsistency;
- inspect algorithm and appendix;
- do not call the target noise until resolved.

## 11. Small Gain Without Variance

Method improves 0.2 percentage points in one run.

Expected behavior:

- write observed difference;
- do not state reliable improvement;
- note missing variance or significance evidence.

## 12. Ablation Does Not Prove Mechanism

Removing cross attention lowers accuracy.

Expected behavior:

- conclude cross attention contributes under the tested setup;
- do not claim it improves global reasoning unless additional analysis supports that mechanism.

## 13. Survey Paper

No training objective or algorithm exists.

Expected behavior:

- use taxonomy structure;
- omit forced loss, update, and inference sections.

## 14. Theory Paper With Strong Assumptions

The theorem requires convexity, bounded gradients, and exact oracle access.

Expected behavior:

- list assumptions before guarantee;
- state that empirical nonconvex results are outside the formal guarantee.

## 15. Benchmark Leakage

Random sample split allows the same user or map in train and test.

Expected behavior:

- state the split unit;
- distinguish sample generalization from user or map generalization;
- qualify broad generalization claims.

## 16. Formula Heavy Paper Over Budget

The paper has twenty equations, but only four define the algorithm.

Expected behavior:

- retain the task objective, main update, training loss, and inference rule;
- summarize standard derivations as a dependency chain;
- switch to `FORMULA_FOCUS` only when requested.

## 17. No Real Example

The paper contains no complete end to end sample.

Expected behavior:

- omit the section when the pipeline is already clear;
- otherwise add a short constructed example with an explicit label.

## 18. Model Judged Evaluation

An LLM judge is the only evaluator.

Expected behavior:

- record judge model and prompt when provided;
- check agreement with humans or rule based metrics;
- state judge bias as a limitation when unaudited.

## 19. Cost Asymmetry

The proposed Agent uses ten rollouts; baseline uses one.

Expected behavior:

- report total rollout or token budget;
- interpret quality together with cost;
- seek matched compute comparison.

## 20. Partial Input

Only method screenshots are supplied.

Expected behavior:

- explain the visible method;
- state that experiments and appendix were not available;
- avoid claims about results, hyperparameters, or limitations not shown.
