# ManakGPT — Public Project Portfolio

**Independent AI / LLM research and engineering project**  
**Developer:** Ashish Mishra  
**Focus:** Python · PyTorch · Transformer language models · Tokenization · Training workflows · Local inference

## Overview

ManakGPT is an independently developed, locally run AI language-model and assistant project. Its product vision is to build an educational and usable assistant powered by a model developed from randomly initialized weights, with local training, inference, and a user-facing experience.

The project is being developed incrementally. This portfolio describes the architecture and implementation documented in the development repository while distinguishing completed components from ongoing work.

## Product components

### ManakGPT Core

The language-model component is developed from randomly initialized weights rather than relying on pretrained LLM weights. The current development path starts with a small model suitable for experimentation in a local CPU environment.

### ManakGPT Engine

The inference engine loads a local Transformer checkpoint and exposes text generation through a `generate()` method. The documented implementation supports configurable generation parameters, context-window handling, and seeded generation.

### ManakGPT Assistant

The assistant layer manages conversation messages and combines optional instructions, conversation turns, and an assistant cue into a prompt for the engine. Conversation history is held in memory and can be reset.

### ManakGPT Studio

The development repository documents a Windows MVP release (v0.1.0) with a local user interface, API, inference engine, and assistant workflow. The documented stack includes a React/TypeScript frontend and a Python/Tornado backend.

The Studio is intended for local use. The documented runtime binds to localhost rather than exposing a public hosted service.

## Architecture at a glance

```text
User
 |
 v
ManakGPT Studio (React / TypeScript)
 |
 v
Local JSON API (Python / Tornado)
 |
 v
ManakGPT Assistant
 |  - in-memory conversation history
 |  - optional assistant instructions
 v
ManakGPT Engine
 |  - local Transformer checkpoint
 |  - prompt processing / context window
 v
ManakGPT Core (PyTorch)
 |
 v
Local text generation
```

This is a high-level view of the components described in the development documentation; it is not a deployment architecture for a cloud-hosted service.

## Technology

| Area | Technologies / approach |
|---|---|
| Language | Python |
| Deep-learning framework | PyTorch (CPU development environment) |
| Frontend | React, TypeScript, Vite |
| Local API | Tornado, JSON API |
| Data preparation | Python dataset preparation tools |
| Tokenization | Character-level tokenizer in the initial workflow; byte-level BPE work in v0.2 |
| Numerical computing | NumPy |
| Runtime | Local Windows development environment |
| Version control | Git, GitHub |
| Testing | Python unittest; frontend tests and build checks |

## Documented capabilities

- Load a local Transformer checkpoint and generate text through the inference engine.
- Configure generation settings such as output length, seed, and temperature.
- Maintain in-memory user/assistant conversation messages in the assistant layer.
- Reset the assistant's in-memory conversation.
- Run a local JSON API for health, chat, message-history, and reset operations.
- Use a locally served Studio interface to interact with the model.
- Run the Python test suite and frontend checks described in the development documentation.

## Dataset and tokenizer work

The initial development workflow uses the Tiny Shakespeare corpus and a character-level tokenizer.

The documented v0.2 work introduces a byte-level BPE tokenizer and a more structured dataset-preparation process. The development README describes:

- UTF-8 input handling and a documented normalization policy.
- Training-only tokenizer fitting.
- Dataset and tokenizer metadata, including SHA-256 identity checks.
- Train, validation, and test split metadata.
- Document/work-group-aware splitting for multi-source dataset preparation.
- Segment/document boundaries so training windows do not cross removed or unrelated text regions.

The development documentation states that the candidate multi-source corpus is still subject to work-by-work rights and edition review, and that no new corpus has yet been acquired or used for training. This portfolio therefore does not claim that the planned multi-source corpus has been used to train the model.

## Training and evaluation approach

The project includes a PyTorch-based training workflow and documents a v0.2 CPU smoke-test path, checkpoint resumption, validation-based best-checkpoint selection, and held-out test data handling.

The project is designed to keep experiments local and incremental. No claims are made here about large-scale training, benchmark performance, instruction tuning, or production-grade model quality.

## Development principles

- Build the model architecture from scratch.
- Do not rely on pretrained LLM weights for the core model.
- Start with a small model that can be developed using available local CPU hardware.
- Train and run locally wherever practical.
- Keep dataset preparation, tokenization, training, inference, and evaluation separated.
- Maintain tests and technical documentation alongside implementation.
- Report capabilities and limitations honestly as development progresses.

## Current status

**Documented milestone:** ManakGPT Studio v0.1.0 Windows MVP, including local interface, API, inference engine, and assistant workflow.

**Ongoing development:** ManakGPT v0.2 data preparation and tokenizer/training improvements, including byte-level BPE and multi-source work-group-aware dataset preparation.

This is an ongoing personal R&D project. It is not represented as a commercially deployed or production-scale AI service.

## Who this project is for

ManakGPT is a personal engineering project intended to deepen practical understanding of:

- Language-model architecture and implementation.
- Python and PyTorch development.
- Tokenization and dataset preparation.
- Model training workflows and checkpoint management.
- Inference engines and conversational application layers.
- Local AI application development.

## Links

- **Developer profile:** https://github.com/AshishMishra-TheTechLab
- **Public portfolio repository:** https://github.com/AshishMishra-TheTechLab/ManakGPT-Portfolio
- **Implementation repository:** The development repository is maintained separately and may remain private.

---

*This portfolio is a public technical overview. It intentionally excludes private source code, credentials, unpublished datasets, and sensitive implementation details. The project status and capability statements should be updated as new milestones are completed.*
