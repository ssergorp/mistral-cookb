# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Mistral Cookbook** is a community-driven collection of examples, tutorials, and integrations showcasing Mistral AI models and APIs. This repository contains 90+ Jupyter notebooks and agent applications demonstrating RAG, function calling, embeddings, fine-tuning, multimodal capabilities, and third-party tool integrations.

## Repository Structure

### Core Content Areas

- **`/mistral/`** - Primary examples organized by capability:
  - `agents/` - Multi-agent applications with Chainlit UI (divided into `agents_api/` and `non_framework/`)
  - `rag/` - Retrieval-Augmented Generation examples
  - `function_calling/` - Tool use and function calling patterns
  - `embeddings/` - Vector embeddings for classification/clustering
  - `fine_tune/` - Model fine-tuning examples
  - `evaluation/` - Model and RAG evaluation
  - `image_understanding/` - Pixtral multimodal examples
  - `ocr/` - Document understanding and OCR
  - `moderation/` - Content safety and guardrails
  - `classifier_factory/` - Fine-tuned classifiers
  - `data_generation/` - Synthetic data generation

- **`/third_party/`** - 35+ integrations (LangChain, LlamaIndex, Chainlit, Vector DBs, monitoring tools)
- **`/concept-deep-dive/`** - Educational content on tokenization, sampling, quantization, prompting
- **`/data/`** - Sample datasets for examples (SQL schemas, CSV files)
- **`quickstart.ipynb`** - Entry point for new users

### Key Files

- **`README.md`** - Complete table of contents with all examples categorized
- **`CONTRIBUTING_GUIDE.md`** - Required reading for contributors (security requirements)
- **`.pre-commit-config.yaml`** - Security hooks (MANDATORY for all contributors)

## Development Workflow

### Security Requirements (CRITICAL)

This repository enforces strict security checks to prevent accidental commits of private keys. Before ANY contribution:

```bash
# Install pre-commit hooks (REQUIRED)
pip install pre-commit
pre-commit install

# Manually test security check
pre-commit run detect-private-key --all-files
```

**All PRs must pass security checks or they will be blocked.** Never commit API keys, tokens, or credentials.

### Working with Examples

Each example is largely self-contained with its own dependencies. There is NO root-level package manager setup.

#### Running Notebooks

Most notebooks are designed to run on Google Colab. To run locally:

```bash
# Install Jupyter
pip install jupyter

# Navigate to example
cd mistral/rag/

# Run notebook
jupyter notebook basic_RAG.ipynb
```

Each notebook typically includes:
1. Package installations (`pip install mistralai`)
2. API key setup (via environment variables)
3. Self-contained example code
4. Expected outputs

#### Running Agent Applications

Agent examples in `mistral/agents/` use Chainlit for UI. Standard pattern:

```bash
# Navigate to agent directory
cd mistral/agents/agents_api/travel_assistant/

# Install dependencies
pip install -r requirements.txt
# OR if using pyproject.toml
pip install -e .

# Set up environment variables
cp .env.example .env
# Edit .env with your MISTRAL_API_KEY

# Run the Chainlit app
chainlit run app.py
```

Common dependencies for agents:
- `mistralai>=1.9.2` - Mistral AI Python SDK
- `chainlit>=2.5.5` - Web UI framework for agents
- `python-dotenv>=1.1.0` - Environment variable management
- `loguru` - Logging

## Architecture Patterns

### Agent Implementation Pattern

Agent applications follow a consistent architecture:

1. **Agent API Client** - Uses `mistralai.beta.agents` for agent creation
2. **MCP Servers** - Model Control Protocol servers implement complex tools:
   ```
   mistral/agents/agents_api/example_agent/
   ├── app.py                          # Main Chainlit application
   ├── mcp_servers/                    # Tool implementations
   │   └── stdio_tool_server.py       # MCP server for specific tool
   ├── tools/                          # Helper functions
   ├── pyproject.toml                  # Dependencies
   └── README.md                       # Agent-specific docs
   ```

3. **Multi-Agent Routing** - Some examples use agent handoffs with explicit routing:
   - Source agent delegates to specialist agents
   - Uses `handoff` tool definition in agent instructions
   - Enables complex multi-step workflows

4. **Chainlit Integration** - Standard pattern:
   ```python
   import chainlit as cl
   from mistralai import Mistral, MessageOutputEvent

   @cl.on_chat_start
   async def on_chat_start():
       # Initialize agent

   @cl.on_message
   async def on_message(message: cl.Message):
       # Process with agent API
       # Stream events to UI
   ```

### MCP Server Pattern

Tools are often implemented as standalone MCP servers:

```python
# mcp_servers/stdio_example_server.py
from mcp.server.stdio import stdio_server
from mcp.server import Server
from mistralai.tools import MistralAITool

async def run():
    server = Server("example-server")

    @server.call_tool()
    async def example_tool(arg: str) -> str:
        # Tool implementation
        return result

    async with stdio_server() as (read_stream, write_stream):
        await server.run(...)
```

Servers are invoked via `StdioServerParameters` in the main app.

### RAG Pattern

RAG examples typically follow:
1. Embed documents using Mistral embeddings API
2. Store in vector database (or simple similarity search)
3. Retrieve relevant chunks
4. Use as context in prompt OR via function calling

Function calling is often used as a RAG router (see `mistral/rag/RAG_via_function_calling.ipynb`).

### Evaluation Pattern

Uses "LLM-as-Judge" methodology:
- Reference implementation in `mistral/evaluation/RAG_evaluation.ipynb`
- Structured outputs for consistency
- Evaluation metrics: relevance, accuracy, consistency

## Common Tasks

### Testing Individual Examples

Navigate to the specific directory and follow its README:

```bash
# Example: Test the basic RAG notebook
cd mistral/rag/
jupyter notebook basic_RAG.ipynb
# Run all cells
```

### Testing Agent Applications

```bash
cd mistral/agents/agents_api/[agent_name]/
pip install -e .
chainlit run app.py
```

### Adding New Examples

1. Fork and clone repository
2. Install pre-commit hooks (MANDATORY)
3. Create notebook or agent in appropriate directory
4. Follow submission guidelines in README.md:
   - Include author name and GitHub handle
   - Make runnable on Google Colab
   - Tag package versions
   - Keep images under 500KB
   - Maintain neutral tone
5. Add entry to README.md table
6. Submit PR with security checks passing

### Modifying Existing Examples

When editing examples:
- Preserve reproducibility (tag versions)
- Test on Google Colab if applicable
- Ensure API key references use environment variables
- Run pre-commit hooks before committing

## API Key Management

All examples require a Mistral API key. Standard pattern:

```python
import os
from mistralai import Mistral

api_key = os.environ["MISTRAL_API_KEY"]
client = Mistral(api_key=api_key)
```

For notebooks, users typically set:
```python
os.environ["MISTRAL_API_KEY"] = "your_key_here"
```

For agent apps, use `.env` files:
```bash
MISTRAL_API_KEY=your_key_here
```

**NEVER commit actual API keys to the repository.**

## Technical Notes

### Python Version
- Minimum: Python 3.6+
- Agent examples typically require: Python 3.11+

### Mistral AI SDK
- Primary client: `mistralai` package
- Agent API: `mistralai.beta.agents` (requires >=1.9.2)
- Models commonly used: `mistral-large-latest`, `mistral-medium-latest`, `pixtral-12b-latest`

### File Size Considerations
- Repository is 401 MB total
- Notebooks should stay under 5 MB
- `/gif/` contains large demo files (82 MB)

### Third-Party Integration Guidelines

When adding integrations in `/third_party/`:
- Create dedicated directory with clear naming
- Include README.md with integration description
- Add entry to README.md table
- Tag all dependency versions
- Demonstrate clear value add over vanilla Mistral usage

## GitHub Workflows

The repository has two CI/CD workflows:

1. **`.github/workflows/security-check.yml`** - Runs on all pushes/PRs to main/develop:
   - Executes pre-commit hooks
   - Blocks PRs with security violations

2. **`.github/workflows/trigger-docs-update.yml`** - Runs on pushes to main:
   - Triggers documentation repository update

## Resources

- Mistral AI Documentation: https://docs.mistral.ai
- Mistral AI API Reference: https://docs.mistral.ai/api
- Community Discord: https://discord.gg/mistralai
- Contributing Guide: See CONTRIBUTING_GUIDE.md in this repo
