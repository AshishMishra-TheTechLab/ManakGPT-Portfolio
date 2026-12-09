# ManakGPT — Public Project Portfolio

**An independent educational LLM research and development project**  
**Focus:** Python · PyTorch · Tokenization · Dataset Engineering · Language Model Fundamentals

> ManakGPT is a personal R&D project exploring how language models are built, trained, and evaluated. The project is being developed incrementally, with an emphasis on understanding the underlying engineering concepts rather than presenting a production-ready AI platform.

## Project overview

ManakGPT is an educational language-model project built from the ground up. Its goal is to develop a practical understanding of the core components involved in a language-model workflow: preparing text data, converting text into tokens, designing model components, developing training workflows, and evaluating model behaviour.

The project is developed locally using Python and PyTorch.

## Goals

- Understand the architecture and engineering workflow behind language models.
- Build and test tokenizer components.
- Prepare text datasets for model development.
- Develop a modular PyTorch-based model and training workflow.
- Document experiments, implementation decisions, and lessons learned.
- Keep the project reproducible and suitable for continued learning.

## Technology

| Area | Technology / approach |
|---|---|
| Primary language | Python |
| Deep-learning framework | PyTorch (CPU development environment) |
| Numerical computing | NumPy |
| Development | Visual Studio Code / local Python environment |
| Version control | Git and GitHub |
| Initial corpus | Tiny Shakespeare |
| Current tokenizer work | Character-level tokenizer |

## Development workflow

The project is organized around these stages:

1. **Dataset preparation** — source and inspect text data, record dataset characteristics, and prepare it for experiments.
2. **Tokenization** — convert text into token IDs and verify encoding/decoding behaviour.
3. **Model development** — implement and test language-model components using PyTorch.
4. **Training workflow** — develop the training pipeline, configuration, checkpointing, and experiment tracking.
5. **Evaluation and inference** — assess model behaviour and test text generation as the relevant components become available.

Some stages are under active development. This portfolio describes the project's direction and work completed to date; it does not claim production deployment or completed large-scale model training.

## Current progress

- Established a local Python development environment.
- Set up a PyTorch CPU environment.
- Initialized the project repository and development documentation.
- Prepared the initial Tiny Shakespeare text corpus.
- Implemented a character-level tokenizer and added tests.
- Organized project directories for data, tokenization, model development, training, inference, evaluation, and experiments.

## Project structure

The codebase is organized into separate areas for the main development concerns, including:

```text
ManakGPT/
├── api/
├── checkpoints/
├── configs/
├── data/
├── evaluation/
├── experiments/
├── inference/
├── logs/
├── models/
├── tokenizer/
├── README.md
├── DATASET.md
├── DEVELOPMENT_LOG.md
└── NEXT_STEP.md
```

The structure may evolve as implementation progresses.

## Engineering approach

The project follows a learning-oriented, incremental development approach:

- Keep components modular and testable.
- Record implementation decisions and experiment outcomes.
- Separate dataset preparation, tokenization, model development, training, and inference.
- Prefer reproducible local experiments.
- Be explicit about implementation status and limitations.

## Status and limitations

**Status:** Ongoing personal R&D project.

ManakGPT is not presented as a production-grade foundation model, a commercial AI service, or a deployed enterprise solution. Training scale, model quality, benchmarks, and deployment capabilities will only be reported when they have been implemented and measured.

## About

ManakGPT is independently developed as a personal technology project to deepen practical understanding of Python, PyTorch, and large language model engineering.

**Author:** Ashish Mishra  
**Project:** ManakGPT  
**Repository visibility:** This portfolio is intended for public sharing. The original development repository may remain private.

---

*This page is a public project overview. It intentionally excludes private source code, credentials, unpublished datasets, and internal development materials.*
