
# ML Engineer Project | Jannik Hehemann

This notebook demonstrates an iterative exploration of the performance of LLMs in prediction tasks and proposes a fine-tuning approach. The models under investigation are `llama2` and `mistral` from the [Ollama](https://ollama.ai/) library. The notebook is separated into three sections. 
- Section 1: Basic exploratory assessment of the model's performances
- Section 2: Improving the prediction performances using the [ReAct](https://arxiv.org/abs/2210.03629) prompting framework executed by [LangChain](https://python.langchain.com/docs/modules/agents/) agents. 
- Section 3: Fine-tuning approach with references to recent studies.

## Preparation
- Download and install Ollama and pull the models `llama2`, `mistral` and `mistral:instruct`.
- Generate an API key for [Tavily AI](https://app.tavily.com/) and save it as an environment variable `TAVILY_API_KEY` in the environment file `.env`.
- run `pip install -r requirements.txt`
- Open the `submission-notebook.ipynb`
