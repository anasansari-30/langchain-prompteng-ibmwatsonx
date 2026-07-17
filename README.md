# Intro to LangChain & Prompt Engineering (IBM watsonx.ai)

My first hands-on project working with LLMs — learning core prompt
engineering techniques and LangChain fundamentals using IBM watsonx.ai as
the model provider. This is the starting point of a broader AI engineering
learning path that later moved on to Groq-based agents, tool calling, and
LangGraph (see my other repos).

## What this covers

- **Prompt engineering fundamentals** — zero-shot vs. few-shot prompting,
  instruction framing, and how prompt structure affects LLM output quality
  and consistency
- **LangChain prompt templates** — building reusable, parameterized prompts
  with `PromptTemplate` instead of hardcoding raw strings, so the same
  prompt structure can be reused with different inputs
- **Connecting to an LLM through LangChain** — using `langchain-ibm` to call
  IBM watsonx.ai foundation models through LangChain's standard interface,
  rather than calling the raw watsonx API directly

## Stack

```
ibm-watsonx-ai==1.0.8
langchain==0.2.11
langchain-ibm==0.1.7
langchain-core==0.2.43
```

These versions are intentionally pinned to match the IBM AI Engineering
course material this project was built from.

## Setup

```bash
git clone https://github.com/anasansari-30/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
conda create -n watsonx-intro python=3.11
conda activate watsonx-intro
pip install -r requirements.txt
```

Create a `.env` file in the project root with your IBM watsonx.ai
credentials (project ID, API key, and endpoint URL, depending on how the
notebook is configured):

```
WATSONX_APIKEY=your_key_here
WATSONX_PROJECT_ID=your_project_id_here
WATSONX_URL=your_endpoint_url_here
```

Then launch:

```bash
jupyter notebook
```

## What I'd improve

- This was written while learning the fundamentals, so prompts and template
  structures are fairly basic compared to later projects — a natural next
  step would be revisiting these prompts with few-shot examples and
  structured output parsing.
- No error handling around the watsonx API calls yet — a gap I addressed
  more thoroughly in later projects (see `langchain-math-agent-groq` and
  `aiagentdatasciencewizard`).

## Related projects

This is the earliest step in a learning path that continues with:
- [`langchain-math-agent-groq`](https://github.com/anasansari-30/langchain-math-agent-groq) — custom tools, ReAct agents, Groq integration
- [`aiagentdatasciencewizard`](https://github.com/anasansari-30/aiagentdatasciencewizard) — LangGraph, dataset caching, ML model evaluation

## Stack

Python · LangChain · IBM watsonx.ai · Jupyter
