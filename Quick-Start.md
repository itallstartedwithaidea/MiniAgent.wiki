# Quick Start Guide

## Fastest Path (No Training Required)

### Chat in Terminal
```bash
git clone https://github.com/itallstartedwithaidea/MiniAgent.git
cd MiniAgent
pip install -r requirements.txt
python -m miniagent.chat
```
This runs in knowledge-base mode — no GPU needed, no model download. You can ask about CPA, ROAS, GAQL, campaign structure, and more.

### Install MCP Server for Claude Code
```bash
pip install miniagent
claude mcp add miniagent-google -- python -m miniagent.mcp.google_ads
```

### Install Agent Skills
```bash
/plugin marketplace add itallstartedwithaidea/miniagent
/plugin install advertising-full@miniagent
```

## Train Your Own Model (2 Hours, 1 GPU)

```bash
git clone https://github.com/itallstartedwithaidea/MiniAgent.git
cd MiniAgent
pip install -r requirements.txt

# Pretrain — learns advertising language
python trainer/pretrain.py --dim 512 --n_layers 8

# SFT — learns to follow advertising instructions
python trainer/sft.py --load_from ./checkpoints/pretrain_512.pth

# Chat with your trained model
python -m miniagent.chat --model ./checkpoints/sft_512.pth
```

## Run Benchmarks
```bash
python eval/advertising_bench.py --quick
```
