# Farrukh

Building tools for mathematical reasoning, local AI, and formal proof checking.

## Current project

### [MTAI](https://github.com/OlympiadMathAI/MTAI)

**Ideas. Solutions. Checked proofs.**

A math workflow with three roles:

- **Gemini** — optional ideas and approaches.
- **Qwen** — a locally fine-tuned math model that can run without Gemini.
- **Lean 4** — checking formal proofs against reviewed theorem statements.

The current model starts from `Qwen/Qwen2.5-Math-1.5B-Instruct` and uses a
Soup-trained LoRA adapter. I am developing the workflow through small,
reproducible experiments, with saved evaluations and a plan to train on a larger
curated math dataset.

[Explore MTAI](https://github.com/OlympiadMathAI/MTAI) ·
[Architecture](https://github.com/OlympiadMathAI/MTAI/blob/main/docs/architecture.md) ·
[First evaluation](https://github.com/OlympiadMathAI/MTAI/blob/main/docs/evaluations/report-001.md) ·
[Roadmap](https://github.com/OlympiadMathAI/MTAI/blob/main/docs/ROADMAP.md)

## Working principles

- Keep model outputs separate from formally checked proofs.
- Compare changes against a preserved baseline.
- Make experiments reproducible on accessible hardware.
