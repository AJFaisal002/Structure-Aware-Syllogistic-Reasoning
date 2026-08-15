# Structure-Aware Syllogistic Reasoning in Language Models

Official implementation of **CUETLuminaries** for **SemEval-2026 Task 11, Subtask 1: Disentangling Content and Formal Reasoning in Language Models**.

The project investigates formal syllogistic reasoning in language models by separating **logical validity** from **semantic plausibility** through canonical abstraction and bias-aware evaluation.

## 📄 Publication

**CUETLuminaries at SemEval-2026 Task 11: Disentangling Logical Validity from Semantic Plausibility through Canonical Abstraction**

**Adnan Faisal & Shiti Chowdhury**

*Proceedings of the 20th International Workshop on Semantic Evaluation (SemEval-2026), ACL, 2026.*

- **Paper:** https://aclanthology.org/2026.semeval-1.70/
- **DOI:** https://doi.org/10.18653/v1/2026.semeval-1.70

## 🎯 Task

The system was developed for **SemEval-2026 Task 11, Subtask 1**, which evaluates English syllogistic reasoning as a binary classification problem.

The objective is to determine whether a given syllogism is:

- **Logically Valid**
- **Logically Invalid**

while minimizing the influence of semantic plausibility on model predictions.

## 🧠 Approach

The proposed framework emphasizes **structure-aware reasoning** to distinguish logical validity from semantic plausibility while reducing content-induced bias.

### 1. Canonical Abstraction
Syllogistic statements are transformed into canonical representations that preserve logical structure while reducing reliance on semantic content.

### 2. Structure-Aware Reasoning
The framework analyzes the formal relationships between premises and conclusions to determine syllogistic validity.

### 3. Cross-Validation & Structured Aggregation
Cross-validation and structured prediction aggregation are employed to improve generalization and prediction stability across multiple runs.

### 4. Bias-Aware Evaluation
Model performance is assessed by jointly considering logical accuracy and sensitivity to semantic content, supporting a balance between predictive performance and bias resistance.

## 📈 Evaluation Metrics

The system is evaluated using the official SemEval metrics:

- **Overall Accuracy (ACC):** Measures the proportion of correctly classified syllogisms.
- **Total Content Effect (TCE):** Quantifies the influence of semantic content on predictions, where a **lower TCE** indicates greater resistance to content-induced bias.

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

![NLP](https://img.shields.io/badge/NLP-Natural%20Language%20Processing-3776AB?style=for-the-badge)
![LLM Reasoning](https://img.shields.io/badge/LLM-Reasoning-8A2BE2?style=for-the-badge)
![Syllogistic Reasoning](https://img.shields.io/badge/Syllogistic-Reasoning-2E8B57?style=for-the-badge)
![Semantic Bias](https://img.shields.io/badge/Semantic-Bias-FF8C00?style=for-the-badge)
![Bias-Aware Evaluation](https://img.shields.io/badge/Bias--Aware-Evaluation-DC143C?style=for-the-badge)

### Experimental Notebooks

- **Main_bias_aware_syllogism_kfold_fine_tuned.ipynb**  
  Main bias-aware syllogistic reasoning pipeline with K-fold cross-validation and fine-tuned configuration.

- **semeval-kfold.ipynb**  
  Experiments involving K-fold evaluation.

- **semeval-task11-baseline-symbolic.ipynb**  
  Symbolic reasoning baseline experiments.

- **semeval-task11-hybrid-vote.ipynb**  
  Hybrid prediction and voting experiments.

- **semeval-task11-llm-parser.ipynb**  
  LLM-assisted parsing experiments for syllogistic structures.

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
