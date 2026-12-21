# LLM Evaluation Card

Complete Sections 1–6 before looking at outcomes. Fill in Sections 7–8 after the audit. Mark missing evidence explicitly. In the lab, use P01–P20 for the system comparison and D01–D12 for the separate checks on the judge.

## 1. Evaluation claim

- Proposed system:
- Baseline(s):
- Intended users and use context:
- Exact claim being tested:
- What evidence would falsify the claim?

## 2. Evaluation construct

- What does "better" mean in this context?
- Primary criteria:
- Secondary criteria:
- Criteria explicitly out of scope:
- Are any criteria high-stakes or expert-dependent?

## 3. Test data

- Data source and licence/provenance:
- Sampling procedure:
- System comparison sample, population and number of pairs:
- Separate judge diagnostics, purpose and number of pairs:
- Number of distinct prompts versus repeated or reordered decisions:
- Separation from training and development data:
- Important subgroups or task categories:
- Known coverage gaps:

## 4. Evaluation methods

- Deterministic checks or executable tests:
- Task-specific automatic metrics:
- Human evaluation:
- LLM Judge role:
- Why is an LLM Judge appropriate for this role?

## 5. LLM Judge protocol

- Judge identifier and version:
- Pointwise, pairwise, listwise, or reference-guided:
- Full rubric and scale:
- What evidence establishes a tie?
- When is the evidence insufficient?
- Provisional preference and mandatory human review recorded separately?
- Rule for conflicting orders, repeat votes and trusted tests:
- Model identities hidden? Yes / No
- Candidate content isolated as untrusted data? Yes / No
- Order randomised and counterbalanced? Yes / No
- Repetitions per item:
- Structured output format:

## 6. Judge validation

- Human-labelled calibration subset:
- Agreement measure(s):
- Position consistency:
- Repeat consistency:
- Performance by task category or criterion:
- Prompt-injection test:
- Other diagnostic tests:
- Threshold or rule for human escalation:

## 7. Results and uncertainty

- Main result and its denominator:
- Preference among all pairs and among decisive pairs:
- Full decision agreement and agreement on A/B-keyed pairs:
- Automated coverage, conditional agreement, referral precision and recall:
- How could pending decisions change the conclusion?
- Uncertainty interval or sensitivity analysis:
- Disagreement cases:
- Results under alternative reasonable protocols:
- Estimated evaluation cost and latency:

## 8. Responsible conclusion

- What conclusion is supported?
- What conclusion is not supported?
- Known limitations:
- Conditions under which the result may not generalise:
- Required follow-up evaluation:

