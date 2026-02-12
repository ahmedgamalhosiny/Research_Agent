# AI Agent

A simple AI research assistant built with LangChain and Anthropic's Claude model. This agent uses various tools to gather information and generate structured research responses.

## Features

- Web search using DuckDuckGo
- Wikipedia lookups
- Saving research results
- Structured output with topic, summary, sources, and tools used

## Installation

1. Ensure you have Python 3.12 or higher installed.
2. Install UV package manager: `pip install uv`
3. Clone this repository and navigate to the project directory.
4. Install dependencies: `uv sync`
5. Copy `src/sample.env` to `src/.env` and fill in your API keys (Anthropic, OpenAI if needed).

## Usage

Run the agent with: `uv run python src/main.py`

Enter your research query when prompted.

## Project Structure

- `src/main.py`: Main application file
- `src/tools.py`: Tool definitions
- `src/sample.env`: Sample environment file
- `pyproject.toml`: Project configuration and dependencies
- `requirements.txt`: Alternative dependency file
