# LangChain Learning Repository

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-1.x-1C3C3C)](https://python.langchain.com/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

A practical workspace for learning LangChain and agentic AI development with Python. The repository includes guided Jupyter notebooks covering LangChain fundamentals and chat model integrations for OpenAI, Google Gemini, and GROQ.

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Notebooks](#notebooks)
- [Dependencies](#dependencies)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Overview

This project is designed as a hands-on LangChain learning environment. It demonstrates how to:

- Initialize and invoke LangChain chat models
- Connect applications to OpenAI, Google Gemini, and GROQ
- Load provider credentials securely with `python-dotenv`
- Explore LangChain agents and core concepts in Jupyter notebooks
- Experiment with model integrations using a consistent Python environment

> [!NOTE]
> This repository is intended for educational and experimentation purposes. Model availability, pricing, and provider APIs may change independently of this project.

## Repository Structure

```text
LangChain/
├── updatedlangchain/
│   ├── 1-langchainintro.ipynb
│   └── 2-modelintegration.ipynb
├── src/
│   └── agentic_ai_learning/
├── pyproject.toml
├── requirements.txt
└── uv.lock
```

## Prerequisites

Before getting started, install:

- [Python 3.12 or newer](https://www.python.org/downloads/)
- [Jupyter Notebook or JupyterLab](https://jupyter.org/install)
- [Git](https://git-scm.com/)
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip`

An API key is required for each model provider you intend to use.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Shivangi-121/LangChain.git
cd LangChain
```

### 2. Create the environment

Using `uv`:

```bash
uv sync
```

Using Python and `pip`:

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name langchain-learning
```

## Configuration

Create a `.env` file in the repository root.

```env
OPENAI_API_KEY=your_openai_api_key
GOOGLE_API_KEY=your_google_api_key
GROQ_API_KEY=your_groq_api_key
```

Add only the credentials required for the providers used in a particular notebook. The notebooks use `python-dotenv` to load these values at runtime.

## Usage

Launch Jupyter from the repository root:

```bash
jupyter notebook
```

If a named kernel was installed with the `pip` setup, select **langchain-learning** in the notebook's kernel menu.

Open a notebook from `updatedlangchain/`, then run its cells in order. Some cells may make external API calls and require valid credentials and an active network connection.

## Notebooks

| Notebook | Description |
| --- | --- |
| [1-langchainintro.ipynb](updatedlangchain/1-langchainintro.ipynb) | Introduces LangChain concepts, chat models, and agent usage. |
| [2-modelintegration.ipynb](updatedlangchain/2-modelintegration.ipynb) | Demonstrates model integration with OpenAI, Google Gemini, and GROQ. |

## Dependencies

Core project dependencies are managed in [`pyproject.toml`](pyproject.toml):

- `langchain`
- `langchain-community`
- `langchain-openai`
- `langchain-google-genai`
- `langchain-groq`
- `python-dotenv`
- `ipykernel`

Dependency versions are reproducible through [`uv.lock`](uv.lock).

## Security

- Never commit API keys or `.env` files.
- Remove secrets from notebook output before sharing or committing notebooks.
- Use separate API keys for development and production workloads.
- Revoke exposed credentials immediately and replace them with new keys.

## Contributing

Contributions are welcome.

1. Create a focused branch for your change.
2. Add or update a notebook with clear setup and usage instructions.
3. Keep credentials, secrets, and generated outputs out of the commit.
4. Use Markdown headings and concise explanations to keep examples easy to follow.
5. Submit a pull request describing the change and motivation.

## License

No license has been specified for this repository. Copyright terms should be clarified before reuse or redistribution.
