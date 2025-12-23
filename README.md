# LLM Prediction Tasks Research Lab

This [notebook](experiments-and-research.ipynb) presents stepwise experiments to benchmark LLM performance on prediction tasks and evaluate improvements via prompting and agentic methods, followed by a literature-driven fine-tuning roadmap. The models under investigation are `llama2` and `mistral` from the [Ollama](https://ollama.ai/) library. The notebook is separated into three sections. 
- Section 1: Basic exploratory assessment of the model's performances
- Section 2: Improving the prediction performances using the [ReAct](https://arxiv.org/abs/2210.03629) prompting framework executed by [LangChain](https://python.langchain.com/docs/modules/agents/) agents. 
- Section 3: Fine-tuning approach with references to recent studies.

## Preparation
- Download and install [Ollama](https://ollama.com/).
- Pull the models `llama2` (~3.8 GB), `mistral` (~4.5 GB) and `mistral:instruct` (~4.1 GB) via the terminal:
```bash
ollama pull llama2
ollama pull mistral
ollama pull mistral:instruct
```
- Generate an API key for [Tavily AI](https://app.tavily.com/) and save it as an environment variable `TAVILY_API_KEY` in `.env`.

```bash
# Create and activate venv
python3 -m venv .venv

# Install dependencies
pip install -r requirements.txt
```
- Open `experiments-and-research.ipynb`