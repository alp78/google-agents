# AI agents with Google ADK

Notebooks that explore the [Agent Development Kit](https://google.github.io/adk-docs/) (ADK) of Google in Python, from a single agent to agents that keep a memory. The examples use the Gemini 2.5 models.

## Notebooks

**[`single_agent.ipynb`](single_agent.ipynb)**

- One agent that can search with Google
- Creation of a sample agent and launch of the ADK web interface

**[`agent_tools.ipynb`](agent_tools.ipynb)**

- Python functions as tools, with a currency converter as the example
- A second agent that writes and runs code for the calculations

**[`multi_agent.ipynb`](multi_agent.ipynb)**

- Sequence: outline, writing and editing of a blog post
- Parallel work: three researchers and one agent that combines their results
- Loop: a story improved by a critic until it is approved

**[`agent_sessions.ipynb`](agent_sessions.ipynb)**

- Sessions stored in a database
- Compaction of long conversations
- State shared between tools and sessions

**[`agent_memory.ipynb`](agent_memory.ipynb)**

- Transfer of a session into a memory service
- Search in the memory, by the agent or from code
- Automatic storage after each exchange

**[`agent_mcp.ipynb`](agent_mcp.ipynb)**

- Tools from an MCP server
- A shipping order that waits for human approval before it continues

## Other files

- `sample-agent/`: the smallest ADK agent, created by the ADK command line
- `test.py`: a call to Gemini that checks the API key

## Installation

You need Python and a Gemini API key.

```bash
git clone https://github.com/alp78/google-agents
cd google-agents
pip install google-adk google-genai jupyter
export GOOGLE_API_KEY=YOUR_KEY
jupyter notebook
```

The script `test.py` reads the key from `GEMINI_API_KEY` instead.
