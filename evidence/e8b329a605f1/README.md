# Ossetian NLP: experimental evidence

Numerical supplementary data for the study of continued pretraining (CPT) and supervised fine-tuning (SFT) of language models for Ossetian headline generation. The central comparisons use 250, 500, 1000 and 1989 effective annotated training examples, two fixed seeds (123, 2024), and a common test set of 300 documents.

## Contents

- `final_analysis/`: 4,800 document-level scores, model summaries, paired contrasts, confidence intervals, Holm adjustments, interaction and label-saving sensitivity analyses; numerical audit and weight availability status.
- `original/`: archived language-modeling, headline and pipeline scores; training histories, baseline scores, and original statistical comparisons. Automated judge scores are separate from human ratings.
- `human_pilot/`: aggregate pilot human ratings and agreement only; five unique documents, not a population-wide human assessment.
- `protocol/`: dataset revision identifiers, split and training specifications, source checksums, analysis metadata and export checks.
- `models/`: 19 public model repository links with pinned revisions, as recorded by the authors' publication log.
- `SHA256SUMS.txt`: checksums of the exported files (excluding the checksum list itself).

## Interpretation and verification

Scores are stored at document level. `doc_index` preserves paired observations within the relevant test set; language-modeling indices use a separate namespace. The original document IDs and ID mapping are not published. Means and paired differences can be recomputed from CSV data; the archived bootstrap/sign-flip analysis used 20,000 repetitions and a fixed RNG seed. Holm correction was applied to the complete inferential families; descriptive and incomplete families remain labeled. Reported confidence intervals are pointwise unless stated otherwise. The additional factorial and non-inferiority analyses are post hoc; non-inferiority margins were not predetermined. Two fixed training seeds do not establish variability over arbitrary seeds. Hardware and precision differ across some conditions, and fixed epochs change the optimization budget as training set size changes.

All 16 final sets of saved predictions passed the earlier text-metric rescore audit; nine of twelve new adapter files were hash-verified. Three new adapters at 1000 examples lack verified physical weights. Nineteen of 22 trained configurations were reported published on Hugging Face. The four full-data comparisons reuse historical adapters rather than new training runs. This repository publishes recorded numerical evidence, not proof of independent reruns or of the integrity of every original model file. The export independently checks pairing, means, effects and Holm arithmetic; it does not regenerate outputs or re-estimate every confidence interval.

No training code, token, raw corpus, article text, generated headlines, individual reviewer ratings, model weights, optimizer state or private paths are included. Original source checksums identify the inspected inputs; the export files have separate checksums because selected columns were removed and document IDs replaced. Data access and redistribution must respect the original corpus licenses and author permissions. No license for third-party content is asserted here. For full independent training replication, the authors should retain the experimental code and permissible data privately and make them available to reviewers where possible.

Model collection: https://huggingface.co/OssetianNLPWorld
