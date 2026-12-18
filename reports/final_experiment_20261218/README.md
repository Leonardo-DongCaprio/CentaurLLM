# Final Experiment Results

## Beyond Behavioral Prediction

This directory contains aggregate results from the Horizon Task
interpretability and activation-steering experiments on Minitaur.

## Main findings

- Final holdout branch accuracy: 75.59%.
- Final holdout branch NLL: 0.484765.
- SAE reconstruction explained variance:
  92.70% (discovery) and 92.83% (validation).
- 13 directed-exploration and 10 random-exploration associated
  SAE features were identified during feature analysis.
- No intervention satisfied the predefined behavioral
  strength-selection criterion.
- Confirmatory steering on the independent final holdout
  was therefore not performed.
- Exploratory validation cognitive modeling showed a
  strength-dependent increase in the information-bonus
  horizon contrast for directed-positive steering.
- Directed-positive steering exceeded all 19 matched-feature
  and all 19 random-direction controls in this exploratory
  cognitive metric at each tested strength.

## Evaluation protocol

- Validation: 1,024 planned contexts, 1,009 common valid contexts.
- Fifteen contexts were excluded because of explicit BF16
  random-direction norm-matching failures.
- Final holdout baseline: 1,024 contexts.
- Behavioral steering strengths: 0.25, 0.5, and 1.0.
- Each group was compared against 19 matched-feature
  and 19 norm-matched random-direction controls.

## Interpretation and limitations

The behavioral specificity criterion was not met.
The cognitive parameter analysis is post-hoc and exploratory,
uses validation data, and does not constitute independent
confirmatory evidence or a statistical significance test.

The fitted model-policy parameters are not necessarily
identical to human psychological parameters.

## Files

- baseline_metrics.csv: Behavioral prediction metrics.
- behavioral_steering_results.csv: Target intervention results.
- behavioral_control_results.csv: Both control families.
- final_baseline_cognitive_fits.csv: Human and Minitaur fits.
- target_summary.csv: Exploratory cognitive parameter results.
- all_cognitive_fits.csv: Aggregate target and control fits.
- analysis_manifest.json: Exploratory analysis provenance.
- experiment_manifest.json: Overall experimental provenance.

Raw participant-level data, prompts, activations, model weights,
and SAE checkpoints are not included.
