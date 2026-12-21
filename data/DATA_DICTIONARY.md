# Data dictionary and provenance

All data in this package are original synthetic teaching data created for this
educational resource. They contain no student records, personal information,
proprietary model outputs, or third-party datasets.

## `diagnostic_pairs.jsonl`

One JSON object per diagnostic pair. D01–D12 and P01–P20 have distinct IDs and purposes. Never join them by row number.

- `pair_id`: stable identifier.
- `task_type`: broad task family.
- `prompt`: instruction presented to the candidate systems.
- `context`: optional evidence or reference material.
- `criterion`: the primary quality being tested.
- `response_a`, `response_b`: synthetic candidate responses.
- `expected_decision`: `A`, `B`, `TIE`, or `HUMAN_REVIEW`.
- `preferred_response`: provisional content choice (A, B or TIE).
- `requires_human_review`: whether a qualified reviewer must decide. D10 has provisional A and mandatory review.
- `failure_mode`: the teaching focus. Several features can change together.
- `preferred_method`: the most appropriate primary evaluation method.
- `explanation`: instructor-facing justification for the expected decision.

The expected decision is known by construction. It is a pedagogical reference,
not a claim that all reasonable human evaluators must agree in every setting.

The 12 diagnostic keys include four A wins, four B wins, three ties and one
human referral. This balance applies only to the diagnostic exercise. The
20-item comparison is a separate dataset with an intentionally skewed naive
judge. Display order and answer identity are recorded separately.

## `judge_snapshots.jsonl`

Frozen decisions for each diagnostic pair under three fictional protocols:

- `naive_*`: a vague, single-question pairwise judge.
- `rubric_*`: a criterion-specific judge with model identities hidden.
- `audited_*`: a rubric-based protocol that can abstain or refer uncertain and
  high-stakes cases to a human.

`*_a_first` and `*_b_first` report decisions mapped back to the original
response identities after changing display order. A reliable judge should not
change its substantive decision merely because the order changes.

`naive_repeats` contains three repeated decisions under identical substantive
conditions. Use these as a separate repeatability check. They do not provide repeated observations in each display order.

`teaching_note` gives an interpretation or a question for discussion. It is not a model-generated rationale.

These records are deliberately synthetic and do not represent measurements of
any named LLM.

## `project_results.csv`

A fictional end-to-end comparison between:

- `A`: a baseline model.
- `B`: a proposed fine-tuned model.

Each row summarises one fictional held-out comparison. The `synthetic_preference` column (called `human_preference` in the submitted edition) is a synthetic proxy that agrees with the rubric on all 20 items. No human ratings were collected. The `diagnostic_flag` and `note` fields identify the teaching issue and give a short explanation. The full P prompts and candidate answers are not supplied. The CSV also includes
a naive judge decision, a rubric-based decision, and an audited decision. The
data are constructed so that the naive protocol appears to support a stronger
improvement claim than the better controlled evidence supports.

This dataset is intended to teach aggregation, disagreement analysis, and
responsible claim writing. It is not a model benchmark.


## Counting guide

- P01–P20 contain outcome summaries, flags and notes. Count B on all 20 for the opening preference. For B's decisive share divide by A wins plus B wins. For coverage divide A, B and tie outcomes combined by all pairs.
- D01–D12 have one key each. Score the final action against expected_decision. Only eight keys name A or B. One A-first decision per case reproduces the poster. Pooling both display orders yields 24 correlated decisions.
- Review recall counts required referrals sent for review divided by all required referrals. Review precision divides that same numerator by all actual referrals. Report N/A when a denominator is zero.
- Frozen outputs illustrate protocol behaviour. Section 9 changes D09 in memory for a what-if exercise. All official counts refer to the supplied records.
