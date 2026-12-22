# From Claims to Evidence: A Hands-On Lab for Reliable LLM-as-a-Judge Evaluation

[![arXiv:2612.34021](https://img.shields.io/badge/arXiv-2612.34021-b31b1b.svg)](https://arxiv.org/abs/2612.34021)

**Leon Yang** · School of IT, Deakin University, Australia  
[NeurIPS 2026 Education Track](https://neurips.cc/virtual/2026/177855) · Public edition **v1.2** · [Cite this resource](#citation) · [Reuse the materials](#licensing)

**A simulated LLM judge prefers System B on 17 of 20 response pairs. Would you claim that B improved?**

Start with two votes of your own. On the first pair, see what happens when the judge reads the answers in reverse order. On the second, check whether the judge’s choice agrees with a scientific reference. Then return to the original 20 comparisons and write a conclusion you can defend.

**Associated paper**

[**From Claims to Evidence: Auditing the Reliability of LLM-as-a-Judge Evaluation**](https://arxiv.org/abs/2612.34021)

The preprint uses the lab’s synthetic examples to show how a judge can be consistently wrong and how changing the judging protocol can affect a system comparison.

## Start here

1. **Download the complete package.** On GitHub, choose **Code → Download ZIP**. Extract the archive and keep its folders together.
2. **Try the three-minute activity.** Open [explore.html](explore.html) locally in a browser with JavaScript enabled. Vote on D01 and D02 before revealing the teaching keys. No coding is required.
3. **Run the lab.** Open [Reliable LLM-as-a-Judge Evaluation.ipynb](notebooks/Reliable%20LLM-as-a-Judge%20Evaluation.ipynb) in JupyterLab, Jupyter Notebook or VS Code with a Python 3.9+ kernel. Run the cells in order. The notebook includes saved outputs and expandable answers for readers without a running kernel.

The lab runs offline once downloaded. The exercises use the Python standard library and require no API key, model download or GPU.

| Planning a class | Details |
| --- | --- |
| Audience | Advanced undergraduate and beginning postgraduate students |
| Prerequisites | Basic Python and familiarity with language model outputs |
| Core lab | 90–120 minutes |
| Optional extension | 45–60 minutes for discussion and the Evaluation Card, or an hour or more to adapt the lab to another project |
| Teaching notes | [Instructor guide](INSTRUCTOR_GUIDE.md) with a session plan, discussion prompts and assessment guidance |

## Why 20 comparisons and 12 diagnostics?

| Stage | Evidence | Question |
| --- | --- | --- |
| Compare systems | [20 project records](data/project_results.csv), P01–P20 | What does the 85% preference for B tell us? |
| Test the judge | [12 diagnostic pairs](data/diagnostic_pairs.jsonl), D01–D12, and [simulated decisions](data/judge_snapshots.jsonl) | Does the judge follow the criteria, stay consistent and refer cases when necessary? |
| Revisit the claim | The **same 20 project records** | Which B votes survive a change of protocol? What happens if the unresolved cases favour one system? |

The 85% figure measures how often the judge chose B. It does not measure correctness. The 12 diagnostics are separate examples with full answers and teaching keys. They cannot tell you which of the 17 votes changed. For that, compare the recorded decisions for the same P identifiers. See the [data dictionary](data/DATA_DICTIONARY.md) for the counting rules.

## Learning objectives

By the end of the lab, learners should be able to:

1. Turn a claim of model improvement into a testable comparison with a baseline.
2. Choose among deterministic tests, task metrics, human review and LLM judging.
3. Specify a pairwise rubric and explain when pointwise scores or reference checks would help.
4. Investigate order effects, repetition, presentation cues and attempts to influence the judge.
5. Compare judgments with a teaching key, report coverage and plan independent human validation.
6. Create an Evaluation Card documenting the claim, data provenance, judging protocol, validation evidence, uncertainty and limitations.
7. Decide whether the evidence supports a model improvement claim and state how far the conclusion applies.

Use the [judge protocols](templates/judge_protocols.md) to specify criteria, compare both answer orders and set a rule for disagreements. Complete the [Evaluation Card](templates/evaluation_card.md) to document what the evidence supports. The [annotated references](REFERENCES.md) connect the exercises to the research behind them.

## What changed in v1.2

Following feedback on the NeurIPS resource and further review, this edition clarifies how the datasets fit together and preserves the original poster counts. It adds a test of how a consistent audit can fail (D09), separates a provisional preference from mandatory review (D10) and hides identity cues until after the first vote (D12).

The project CSV uses `synthetic_preference` for the constructed preference field. It matches the rubric decisions by design. No human ratings were collected. The examples illustrate failure modes and cannot estimate how often a deployed judge fails.

## Citation

**For the analysis**, please cite the preprint.

> Yang, L. (2026). *From Claims to Evidence: Auditing the Reliability of LLM-as-a-Judge Evaluation*. [arXiv:2612.34021](https://arxiv.org/abs/2612.34021). [DOI](https://doi.org/10.48550/arXiv.2612.34021)

<details>
<summary>BibTeX for the preprint</summary>

```bibtex
@article{yang2026claims,
  author  = {Yang, Leon},
  title   = {From Claims to Evidence: Auditing the Reliability of {LLM-as-a-Judge} Evaluation},
  journal = {arXiv preprint arXiv:2612.34021},
  year    = {2026},
  doi     = {10.48550/arXiv.2612.34021},
  url     = {https://arxiv.org/abs/2612.34021}
}
```

</details>

**For the teaching materials**, cite the original resource and identify the edition you used.

> Yang, L. (2026). *From Claims to Evidence: A Hands-On Lab for Reliable LLM-as-a-Judge Evaluation* [Educational resource]. NeurIPS 2026 Education Track. [Conference record](https://neurips.cc/virtual/2026/177855). [Public edition v1.2, EvidenceOnAI](https://github.com/EvidenceOnAI/llm-as-a-judge-lab/releases/tag/v1.2).

[CITATION.cff](CITATION.cff) provides machine-readable metadata for the lab and identifies the preprint as the preferred citation.

## Licensing

| Material | Licence |
| --- | --- |
| Original teaching text, prompts, exercises, answers, templates and synthetic datasets | [Creative Commons Attribution 4.0 International](LICENSES/CC-BY-4.0.txt) |
| Python code and the HTML, CSS and JavaScript implementing the viewer | [Apache License 2.0](LICENSES/Apache-2.0.txt) |

Both the notebook and the viewer contain teaching material and code. The licence follows the component you reuse. If you redistribute the full lab, include the [licence guide](LICENSE) and both licence texts. Referenced publications retain their own terms.

**Example credit for an adaptation**

> Adapted from [*From Claims to Evidence*](https://github.com/EvidenceOnAI/llm-as-a-judge-lab) by Leon Yang, public edition v1.2, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The prompts were translated and the classroom examples were changed.

Replace the last sentence with the changes you made. If you redistribute the software, include the Apache licence, identify modified files and retain applicable notices. See Section 4 of the licence for the full conditions.

## Research and collaboration

We welcome classroom adaptations, translations and independent evaluations. To share a teaching experience, suggest a new diagnostic case or discuss collaboration, [open an issue](https://github.com/EvidenceOnAI/llm-as-a-judge-lab/issues). Please use synthetic examples and keep student information out of public discussions.

## Generative-AI use and data provenance

OpenAI ChatGPT assisted with the editing of instructional text, synthetic diagnostic 
examples, frozen judge records, and supporting documentation. All datasets and judge
records in this package are synthetic teaching artifacts created specifically for 
this educational resource; they do not contain student data and do not represent 
measurements of any named language model.
