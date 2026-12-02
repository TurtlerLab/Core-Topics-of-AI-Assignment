# Multi-Agent Orchestration
- This repository documents the complete, step-by-step experimental workflow and pipeline conducted for the assignment with the addition of all the files generated in the process.
- The goal of this experimental workflow was to generate results that are directly comparable to group members, who utilized the same dataset, with the addition of showing what state-of-the-art agentic work is, what it can do, and what considerations from a technical and ethical perspective can be derived from it.


# Setup
- Windows 11 machine.
- CPU: Ryzen 5 5600
- RAM: 32Gb @ 4000Mhz
- GPU: Nvidia RTX 5060 Ti 16Gb

# Software requirements

### Agent Orchestration
- Antigravity CLI (https://antigravity.google/product/antigravity-cli/) (Gemini 3.8 Flash delegated as a live monitor agent).
- OpenCode CLI (https://opencode.ai/product) (DeepSeek V4.1 Flash Free delegated as an autonomous ML engineering agent).

### Python & Runtime Environment
- Python: 3.11
- Core Packages: `torch` (`2.14.1+cu130` for RTX 5060 Ti Blackwell GPU in Experiment 2; `2.15.0` CPU in Experiment 1), `transformers`,
    `tokenizers`, `scikit-learn`, `pandas`, `numpy`, `scipy`, `joblib`, `nltk`

# Used Data
- "A collection of conversations from the ChangeMyView (CMV) subreddit that derail into personal attacks (6,842 conversations, 42,964 comments)."
- https://github.com/CornellNLP/ConvoKit/blob/master/examples/conversations-gone-awry-cmv/scd-example.ipynb

# Agentic Pipeline steps
1. Goal definition.
2. Prompt Engineering.
3. Setting up agents:
- Provision of extensive prompt instructions for Deepseek V4.1 Flash via OpenCode CLI. (Prompt - Experiment 1.md + Prompt - Experiment 2.md)
- Provision of a simple prompt for Gemini 3.8 Flash via Antigravity CLI (Antigravity CLI Prompt.md)
4. End-to-end task completion.


# Results

### Experiment 1
- Under CPU-only constraints, DeepSeek misinterpreted the prompt slightly and generated two models - a small transformer model and a linear classifier. The linear classifier won and the transformer model was removed from eventual analysis due to it performing at near-chance levels.

### Experiment 2
- The updated GPU, from-scratch prompt led DeepSeek to build and evaluate 15 transformer variants, after which the top 4 valid models were averaged into a final probability ensemble.

# Observations


