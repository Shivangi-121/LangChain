# LangChain Learning Repository

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-1.x-1C3C3C)](https://python.langchain.com/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

This repository is for learning and exploring LangChain and agentic AI development in Python. I use these notebooks to study the concepts, experiment with practical implementations, and dive deeper into building AI agents. The examples progress from LangChain fundamentals and model provider integrations to tool calling, message handling, structured output, agents, and middleware.

## Learning Objectives

By working through the notebooks, you will learn how to:

- Initialize chat models and invoke them consistently with LangChain
- Integrate OpenAI, Google Gemini, and GROQ models
- Build agents that can use external tools
- Design and execute tool-calling loops
- Work with human, AI, system, and tool messages
- Generate validated Pydantic, TypedDict, and dataclass outputs
- Add summarization, approval, and human-in-the-loop middleware
- Apply streaming and batch model execution

## Repository Structure

```text
LangChain/
├── updatedlangchain/
│   ├── 1-langchainintro.ipynb       # LangChain and agent fundamentals
│   ├── 2-modelintegration.ipynb     # OpenAI, Gemini, and GROQ
│   ├── 3-tools.ipynb                # Tool definitions and execution loops
│   ├── 4-messages.ipynb             # LangChain message types
│   ├── 5-structuredoutput.ipynb     # Schemas and parsed responses
│   └── 6-middleware.ipynb           # Agent middleware patterns
├── src/
│   └── agentic_ai_learning/
├── pyproject.toml
├── requirements.txt
└── uv.lock
```

## Prerequisites

- Python 3.12 or newer
- Jupyter Notebook or JupyterLab
- Git
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip`
- API credentials for the providers used in the selected notebook

## Installation

### Clone the Repository

```bash
git clone https://github.com/Shivangi-121/LangChain.git
cd LangChain
```

### Recommended Setup with uv

```bash
uv sync
uv run --with jupyter jupyter notebook
```

### Alternative Setup with pip

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS or Linux
# source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install jupyter
python -m ipykernel install --user --name langchain-learning
python -m jupyter notebook
```

## API Configuration

Create a `.env` file in the repository root. The notebooks use `python-dotenv` to load credentials at runtime.

```env
OPENAI_API_KEY=your_openai_api_key
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
```

Configure only the provider credentials required for the notebook you are running. Do not commit the `.env` file or notebook output containing secrets.

## Running the Notebooks

1. Start Jupyter from the repository root.
2. Open a notebook in `updatedlangchain/`.
3. Select the project environment as the notebook kernel.
4. Run cells in numerical and top-to-bottom order.
5. Review the provider-specific setup before executing model calls.

Model calls may incur provider usage costs and require internet access.

## Notebook Guide

| Notebook | Topic | Key Concepts |
| --- | --- | --- |
| [1-langchainintro.ipynb](updatedlangchain/1-langchainintro.ipynb) | LangChain foundations | LangChain V1, chat models, agents, basic tool use |
| [2-modelintegration.ipynb](updatedlangchain/2-modelintegration.ipynb) | Model providers | OpenAI, Google Gemini, GROQ, streaming, batching |
| [3-tools.ipynb](updatedlangchain/3-tools.ipynb) | Tool calling | `@tool`, tool binding, tool calls, tool execution loops |
| [4-messages.ipynb](updatedlangchain/4-messages.ipynb) | Message handling | System, human, AI, and tool messages |
| [5-structuredoutput.ipynb](updatedlangchain/5-structuredoutput.ipynb) | Structured output | Pydantic, TypedDict, dataclasses, parsed responses |
| [6-middleware.ipynb](updatedlangchain/6-middleware.ipynb) | Agent middleware | Summarization, human approval, edit, reject, and context control |

## Dependencies

The project dependencies are declared in [`pyproject.toml`](pyproject.toml):

- `langchain`
- `langchain-community`
- `langchain-openai`
- `langchain-google-genai`
- `langchain-groq`
- `python-dotenv`
- `ipykernel`

Use [`uv.lock`](uv.lock) for a reproducible `uv` environment. [`requirements.txt`](requirements.txt) provides a pip-compatible dependency list.

## Security and Data Handling

- Never commit API keys, `.env` files, or credentials.
- Review notebook outputs before committing them.
- Use provider API quotas and model access controls appropriately.
- Remove secrets from generated notebooks or logs before sharing.
- Rotate any credential that may have been exposed.

