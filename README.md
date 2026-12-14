# Home lab setup

My AI and data dev environment, built from scratch as part of moving from operations into AI.

## Hardware
| Part | Spec |
| --- | --- |
| CPU | Intel (model) |
| GPU | NVIDIA RTX 3080 (10 or 12 GB) |
| RAM | 32 GB |
| OS | Ubuntu Desktop LTS (bare metal) |

## Stack
| Layer | Tool | Why I chose it |
| --- | --- | --- |
| OS | Ubuntu Desktop LTS | |
| GPU driver | NVIDIA proprietary driver | |
| Editor | VS Code | |
| Containers | Docker Engine + NVIDIA Container Toolkit | |
| Database | Postgres 16 in Docker | |
| Python | uv | |
| Local LLMs | Ollama on the 3080 | |

## Setup steps
Write each step in your own words as you go (Days 1 to 4).

## GPU benchmark (Day 4)
| Model | Size | Tokens/sec | VRAM used | Notes |
| --- | --- | --- | --- | --- |
| llama3.1:8b | 4.9 GB | 118.9 | 417 | Fast; hallucinated confidently on vague prompts |

## Lessons learned
