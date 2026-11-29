# SLMFix

**Validator-Guided Code Repair with Small Language Models and Reinforcement Learning**

CodeFixer explores whether lightweight language models can serve as specialized error-correction modules for larger language models, improving the reliability of code generation without retraining the original generator.

The framework integrates program analysis, interpreter feedback, and reinforcement learning for automated repair of domain-specific languages (DSLs), primarily SQL and Bash.

## Architecture

```text
Natural Language Instruction
             │
             ▼
     Proposer LLM (7B)
             │
             ▼
      Code Validation
        │         │
      Valid     Invalid
        │         │
        │         ▼
        │    Fixer SLM (0.5B)
        │         │
        │    Re-validation
        │         │
        ▼         ▼
       Final Code Output
```

| Component | Implementation |
|---|---|
| Proposer | Qwen2.5-Coder-7B-Instruct |
| Fixer | Qwen2.5-Coder-0.5B-Instruct |
| Validation | SQLGlot, SQLite, Bashlex, ShellCheck |
| Optimization | PPO-inspired reinforcement learning |
| Reward | Adaptive syntactic and structural feedback |

## Methodology

- **Error-conditioned repair:** The fixer receives the original instruction, generated code, and diagnostic feedback from the validator.
- **Adaptive reward shaping:** Training dynamically balances syntactic validity and structural similarity to reference programs.
- **Structure-aware evaluation:** Abstract Syntax Tree (AST) similarity provides feedback beyond token-level matching.
- **Parameter-efficient architecture:** Only the 0.5B correction model is optimized, while the 7B proposer remains frozen.

The adaptive reward is defined as:

$$
R=(1-p)R_{\text{static}}+pR_{\text{semantic}}
$$

where $p$ represents the batch-level validation pass rate. As syntactic validity improves, greater emphasis is placed on structural alignment.

## Datasets

| Benchmark | Domain | Repair Triples |
|---|---|---:|
| Spider | SQL | 1,634 |
| NL2Bash | Bash | 9,297 |
| **Total** | | **10,931** |

## Preliminary Results

| SQL Recovery Experiment | Result |
|---|---:|
| Initially valid programs | 76.66% |
| Successfully recovered programs | 1,473 |
| Error recovery rate | 90.15% |
| Post-repair validity | **97.70%** |

The preliminary recovery experiment demonstrates the potential of specialized correction models, increasing SQL program validity from 76.66% to 97.70%.

These results are obtained from training-set recovery experiments prior to reinforcement learning. Held-out evaluation and final RL comparisons remain ongoing.

## Evaluation

The experimental framework includes:

- Direct generation, self-correction, and in-context learning baselines.
- Pass Rate, BLEU, CodeBERTScore, and AST Similarity.
- Syntactic and semantic reward ablations.

## Getting Started

Open `CodeFixer.ipynb` in a CUDA-enabled Google Colab environment. Configure the dataset and model checkpoint paths before executing the pipeline.

## Acknowledgements

This project is a research implementation inspired by *SLMFix: Leveraging Small Language Models for Domain Specific Language Error Fixing with Reinforcement Learning*.
