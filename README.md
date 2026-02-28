# Simple Wikipedia MCP

This is a small example MCP project built in Python. It includes:

It is written to feel as conversational as ChatGPT and as structured as an Educative lesson.

- An MCP server that exposes Wikipedia tools, a prompt, and a local resource
- A client that connects to the server over `stdio`
- A LangGraph + OpenAI chat loop that can call MCP tools automatically

## Files

- `mcp_server.py`: MCP server with tools for Wikipedia search, section listing, and section content lookup
- `mcp_client.py`: Interactive client that starts the server, loads MCP tools, and routes questions through a LangGraph agent
- `suggested_titles.txt`: Local resource file with sample Wikipedia topics

## Features

- `fetch_wikipedia_info(query)`: Search Wikipedia and return the best match summary and URL
- `list_wikipedia_sections(topic)`: Return section titles for a topic
- `get_section_content(topic, section_title)`: Return the content of one section
- `highlight_sections_prompt(topic)`: Prompt template for selecting the most useful article sections
- `file://suggested_titles`: Resource that reads topic ideas from `suggested_titles.txt`

## Requirements

- Python 3.10+
- An OpenAI API key in the `OPENAI_API_KEY` environment variable

Install the main dependencies:

```bash
pip install mcp wikipedia langgraph langchain-core langchain-openai langchain-mcp-adapters typing-extensions
```

## Run

Set your API key:

```bash
export OPENAI_API_KEY="your-api-key"
```

Start the client:

```bash
python3 mcp_client.py
```

The client will launch the MCP server automatically.

If you want to run the server by itself:

```bash
python3 mcp_server.py
```

## Client Commands

Inside the interactive client:

- Type a normal question to let the agent use Wikipedia tools
- `/prompts` to list available MCP prompts
- `/prompt <name> "arg1"` to run a prompt
- `/resources` to list available resources
- `/resource <name>` to read a resource by name or numeric index
- `exit`, `quit`, or `q` to leave

## Example

```text
You: Tell me about photosynthesis
You: /resources
You: /resource 1
You: /prompt highlight_sections_prompt "python language"
```

## Notes

- The server uses the `wikipedia` package, so it needs internet access to fetch article data.
- `suggested_titles.txt` is optional, but the resource will return `File not found` if it is missing.
