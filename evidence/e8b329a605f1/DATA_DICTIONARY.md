# Data dictionary

- `doc_index`: integer pairing key, 1–300 for headline tests; separate indexing for language modeling. Pipeline and classical baseline scores preserve the headline index.
- `job`, `condition`, `branch`, `seed`, `n_train`: experiment configuration, training branch, random seed and effective SFT sample size.
- `chrfpp`: document-level chrF++ (0–100); `rougeL_f1` and `exact_match`: 0–1. `latency_s`: recorded seconds, not hardware-controlled across devices.
- `nll_nats`, `predicted_tokens`, `predicted_utf8_bytes`, `nats_per_token`, `bpb_predicted`: language modeling loss and denominators; PPL is exp(total NLL / total predicted tokens).
- `delta`, `ci_low`, `ci_high`: paired effect and confidence interval; `p_signflip`: unadjusted permutation/sign-flip probability; `p_holm`: multiplicity-adjusted probability for its specified family. Blank cells mean unavailable/not applicable, not zero.
- `contains_lost_adapter`, `contains_unverified_weights`, `hardware_mixed`, `train_environment`, `eval_environment`: reproducibility and comparison-scope flags; not quality scores.
- `lower_one_sided_95_bonferroni`: adjusted lower confidence bound for exploratory label-saving comparisons. Margin thresholds are sensitivity analyses, not confirmed non-inferiority criteria.
- `grammar`, `faithfulness`, `headline_quality` in `automated_judge/` are machine ratings. Human pilot aggregate scores and ordinal agreement are in `human_pilot/`.
- Training history records loss, validation loss, optimizer step, epoch and learning rate where available. Tokens and timing refer to recorded experimental conditions.
- `score_sha256`, expected/actual weight hashes and source hashes are provenance markers for original inputs; exported bytes have their own checksum list.
