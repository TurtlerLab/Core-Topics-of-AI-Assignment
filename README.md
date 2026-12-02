# Multi-Agent Orchestration
This repository documents the complete, step-by-step experimental workflow and pipeline conducted for the assignment with the addition of all the files generated in the process.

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
