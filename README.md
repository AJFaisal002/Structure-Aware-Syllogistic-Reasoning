# Structure-Aware Syllogistic Reasoning in Language Models

Official implementation of **CUETLuminaries** for **SemEval-2026 Task 11, Subtask 1: Disentangling Content and Formal Reasoning in Language Models**.

The project investigates formal syllogistic reasoning in language models by separating **logical validity** from **semantic plausibility** through canonical abstraction and bias-aware evaluation.

## 📄 Publication

**CUETLuminaries at SemEval-2026 Task 11: Disentangling Logical Validity from Semantic Plausibility through Canonical Abstraction**

**Adnan Faisal & Shiti Chowdhury**

*Proceedings of the 20th International Workshop on Semantic Evaluation (SemEval-2026), ACL, 2026.*

- **Paper:** https://aclanthology.org/2026.semeval-1.70/
- **DOI:** https://doi.org/10.18653/v1/2026.semeval-1.70

## 🧠 Approach

The proposed framework combines:

- Canonical abstraction of syllogistic structures
- Structure-aware logical reasoning
- Cross-validation and structured aggregation
- Bias-aware evaluation and multi-run analysis

## 📊 Results

| Metric | Result |
|---|---:|
| **Accuracy (ACC)** | **93.19%** |
| **Total Content Effect (TCE)** | **3.13** |
| **Combined Score** | **38.56** |

Lower TCE indicates greater resistance to content-induced bias.

## 📂 Repository

```text
├── Main_bias_aware_syllogism_kfold_fine_tuned.ipynb
├── semeval-kfold.ipynb
├── semeval-task11-baseline-symbolic.ipynb
├── semeval-task11-hybrid-vote.ipynb
└── semeval-task11-llm-parser.ipynb
```

## 🔬 Research Areas

`NLP` • `LLM Reasoning` • `Syllogistic Reasoning` • `Semantic Bias` • `Bias-Aware Evaluation`

## 👥 Authors

**Adnan Faisal**  
**Shiti Chowdhury**  
Department of Computer Science and Engineering  
Chittagong University of Engineering and Technology (CUET)

## 📖 Citation

```bibtex
@inproceedings{faisal-chowdhury-2026-cuetluminaries,
  title={CUETLuminaries at SemEval-2026 Task 11: Disentangling Logical Validity from Semantic Plausibility through Canonical Abstraction},
  author={Faisal, Adnan and Chowdhury, Shiti},
  booktitle={Proceedings of the 20th International Workshop on Semantic Evaluation (2026)},
  pages={490--496},
  year={2026},
  publisher={Association for Computational Linguistics},
  doi={10.18653/v1/2026.semeval-1.70}
}
```
