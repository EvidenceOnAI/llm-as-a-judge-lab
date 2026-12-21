# Selected primary references

These references motivate the concepts taught in the laboratory. The synthetic
data in this package do not reproduce the experiments or numerical findings of
these papers.

1. Zheng, L., et al. (2023). **Judging LLM-as-a-Judge with MT-Bench and
   Chatbot Arena.** *Advances in Neural Information Processing Systems 36,
   Datasets and Benchmarks Track.*
   https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html

2. Koo, R., et al. (2024). **Benchmarking Cognitive Biases in Large Language
   Models as Evaluators.** *Findings of the Association for Computational
   Linguistics: ACL 2024.* https://aclanthology.org/2024.findings-acl.29/

3. Chen, G. H., et al. (2024). **Humans or LLMs as the Judge? A Study on
   Judgement Bias.** *EMNLP 2024.*
   https://aclanthology.org/2024.emnlp-main.474/

4. Li, Z., et al. (2024). **Split and Merge: Aligning Position Biases in
   LLM-based Evaluators.** *EMNLP 2024.*
   https://aclanthology.org/2024.emnlp-main.621/

5. Huang, H., et al. (2025). **An Empirical Study of LLM-as-a-Judge for LLM
   Evaluation: Fine-tuned Judge Model is not a General Substitute for GPT-4.**
   *Findings of ACL 2025.* https://aclanthology.org/2025.findings-acl.306/

6. Zhou, Y., et al. (2025). **Evaluating Judges as Evaluators: The JETTS
   Benchmark of LLM-as-Judges as Test-Time Scaling Evaluators.** *ICML 2025.*
   https://proceedings.mlr.press/v267/zhou25af.html

7. Liu, Y., et al. (2023). **G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment.**
   *EMNLP.* https://aclanthology.org/2023.emnlp-main.153/

8. Raina, V., Liusie, A., and Gales, M. (2024). **Is LLM-as-a-Judge Robust?
   Investigating Universal Adversarial Attacks on Zero-shot LLM Assessment.**
   *EMNLP.* https://aclanthology.org/2024.emnlp-main.427/

9. Cohen, J. (1960). **A Coefficient of Agreement for Nominal Scales.**
   *Educational and Psychological Measurement*, 20, 37–46.
   https://doi.org/10.1177/001316446002000104

10. Hayes, A. F., and Krippendorff, K. (2007). **Answering the Call for a
    Standard Reliability Measure for Coding Data.** *Communication Methods
    and Measures*, 1, 77–89. https://doi.org/10.1080/19312450709336664

11. Shrout, P. E., and Fleiss, J. L. (1979). **Intraclass Correlations:
    Uses in Assessing Rater Reliability.** *Psychological Bulletin*, 86, 420–428.
    https://doi.org/10.1037/0033-2909.86.2.420

## Where the papers enter the lab

| Notebook activity | What to take from the literature |
| --- | --- |
| §§3–5, comparing two answers | Zheng et al. [1] compare model judgments with human preferences. Koo et al. [2] and Chen et al. [3] test how cues influence judgments. Use the synthetic pairs to ask which cues the rubric should ignore. |
| §4, writing a rubric | G-Eval [7] provides a precedent for criterion-based scoring. The lab asks learners to write their own evidence requirements and pairwise decision rules. |
| §5, swapping answer order | The order check illustrates position effects studied in [1, 4]. PORTIA [4] addresses this problem by aligning answer segments. |
| §7, inspecting a candidate response | Raina et al. [8] provide empirical evidence for evaluator manipulation. D07 is a separately authored teaching example. |
| §8, calibrating against labels | Cohen [9] gives a chance baseline for two categorical raters. Hayes and Krippendorff [10] discuss alpha for different coding designs. Shrout and Fleiss [11] explain how the rating design determines the appropriate ICC. |
| §§10, 14, deciding how far a claim travels | Huang et al. [5] test how fine-tuned judges generalise. JETTS [6] assesses judges in downstream uses such as reranking. Both motivate specifying where an evaluation will be used. |

