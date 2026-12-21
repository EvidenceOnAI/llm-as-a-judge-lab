# Instructor guide

## Explaining the two datasets in 30 seconds

“Imagine your new system gets 17 votes out of 20. How many were deserved? We cannot tell from a vote count. We use 12 separate examples with teaching keys to examine how the judge behaves. Then we return to all 20 original items to see which verdicts change under different rules. The 20 compare systems. The 12 test the judge.”

Ask which record would show that a code test changed an initial B win. P11 supplies that outcome. D09 illustrates why executable checks matter on a different task. The two examples have no shared ID or one-to-one mapping.

## Purpose

Open with the simulated judge's preference for System B on 17 of 20 examples.
Ask learners what they would need to know about the judge before trusting that
result. Record their questions. Open [Explore the data](explore.html) for the
first hands-on activity, before showing aggregate results. Give learners three
minutes to vote on D01 and D02, reveal the frozen decisions and explain why
swapping order detects a problem in one case but misses it in the other.
After they compare the recorded verdicts on the
same project items in Section 10, revisit the opening questions and ask which
claims the evidence now supports.

## Recommended audience

Advanced undergraduate or beginning postgraduate learners with basic Python
and introductory familiarity with LLMs. No API access or evaluation-research
background is required.

## Suggested session plan

| Time | Activity |
|---|---|
| 0–15 min | Motivation, baseline claim, and pre-test |
| 15–35 min | Evaluation constructs, rubrics, and method selection |
| 35–65 min | Bias and adversarial diagnostic laboratory |
| 65–85 min | Reliability, human calibration, and mitigations |
| 85–105 min | End-to-end model-comparison case |
| 105–120 min | Knowledge check and responsible claim writing |

For a shorter 75-minute class, assign Sections 1–3 before class and focus the
live session on Sections 4–8.

## Facilitation principles

1. Do not reveal the expected decisions before learners record predictions.
2. Ask learners to separate disagreement about values from evaluator error.
3. Emphasise that a persuasive rationale does not validate a decision.
4. Distinguish justified referrals from unnecessary ones. Report how often the judge makes a decision and how often it should have referred a case.
5. Repeatedly connect protocol choices to the claim being made.
6. Avoid presenting an LLM Judge as a replacement for unit tests, references,
   domain experts, or human stakeholders.

## Discussion prompts

- When is a tie more honest than a forced preference?
- Which rubric dimensions can be checked deterministically?
- How much human calibration is enough, and enough for what claim?
- Can a judge agree with humans overall while failing an important subgroup?
- If several prompts give different rankings, which result should be reported?
- Should the evaluator see the generator's identity or training method?
- What kinds of candidate output should be treated as adversarial input?

## Exercise assessment

Award credit for reasoning and protocol design rather than reproducing a single
number. A strong submission should:

- operationalise the evaluation claim;
- justify the selected evidence sources;
- identify at least four judge failure modes;
- include a human-calibration or expert-review plan;
- report disagreement and uncertainty;
- state a conclusion narrower than the original model-improvement claim when
  the evidence requires it.

## Interpreting scores

- On D01–D12, the poster counts A-first matches. The notebook also pools 24 decisions from those same 12 pairs. Treat each pair as one unit when reasoning about sample size.
- A binary judge can match at most eight of the twelve final actions. On the eight keyed A/B cases alone, A-first matches are 1, 7 and 8. Explain which question each comparison answers.
- Ask for a provisional preference and a separate routing decision on D10. Credit A for preference and referral for the final action. A tie requires affirmative evidence of equivalence.
- The supplied audited decisions match 12/12 keys, including one referral. In Section 9, students simulate a judge that chooses A after the tests miss D09’s edge cases and see why a stable audit can still be wrong.
- In P01–P20, the preference and rubric columns match by design. Ask what independent evidence would be needed to validate an actual judge. The 20 records contain summary notes only.

## Two checks before discussion

- **D12.** Let learners vote without model identities. After the reveal, ask how to vary the family label while holding the answers and display order fixed. The supplied decisions alone cannot identify a causal effect.
- **P01–P20.** Ask the class to track only the 17 initial B votes. Eight stay with B, five switch to A, two become ties and two go to review. The three initial A votes stay with A. The audit resolves 18 of 20, including ties. B wins 8 of 20 overall and 8 of 16 decisive cases. Both pending votes could still move the result in either direction.

Use the [judge protocols](templates/judge_protocols.md) for the aggregation exercise and the [Evaluation Card](templates/evaluation_card.md) for the final claim. In independent study, learners can use the worked example in Section 12 for self-assessment.

## Reference answers

Reference answers are embedded directly after each exercise in collapsible HTML
blocks. Instructors may keep the notebook as distributed, or remove the answer
blocks to produce an assessment version. The answers are examples of defensible
reasoning, not exhaustive marking keys.

## Adapting the data

The examples highlight risks. D02 mixes length, style and factual quality. Ask students to design matched variants and counterbalance display order before attributing an effect to a particular cue.

When adapting the resource:

- preserve a small controlled diagnostic set;
- add realistic domain examples only after the controlled exercises;
- document whether labels are constructed, human-annotated, or model-generated;
- obtain permission before using student work;
- never present synthetic judge snapshots as empirical findings about a real model.

## Optional live-model extension

The core resource must remain offline. In institutions that have approved local
models or API access, learners may replace the frozen snapshot loader with a live
judge. They should preserve the same prompts, order swaps, repetitions, and human
calibration so results remain auditable. Provider credentials must not be stored
in the notebook or distributed files.

