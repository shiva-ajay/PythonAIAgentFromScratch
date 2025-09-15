## PythonAIAgentFromScratch

### What we built

An AI research assistant agent built from scratch with LangChain. It:

- Accepts a research question from the user.
- Uses web search and Wikipedia to gather information.
- Produces a structured answer using a Pydantic schema: `topic`, `summary`, `sources`, `tools_used`.
- Saves the final output to a file (`research_output.txt`).

Model orchestration is handled via a LangChain tool-calling agent powered by Anthropic Claude 3.5 Sonnet.

### Tools and libraries used

- LangChain (agents, prompts, output parsing)
- Anthropic via `langchain-anthropic` (model: `claude-3-5-sonnet-20241022`)
- Community tools: DuckDuckGo Search and Wikipedia
- Pydantic (structured output model)
- python-dotenv (loads `.env` file)
- duckduckgo-search (search backend)
- OpenAI SDK is listed but not required for the default flow

### How to run it (Windows PowerShell)

1. Prerequisites

   - Python 3.10+ installed
   - An Anthropic API key

2. Install dependencies

   - Create and activate a virtual environment:
     - `python -m venv .venv`
     - `./.venv/Scripts/Activate.ps1`
   - Install packages:
     - `pip install -r requirements.txt`

3. Configure environment variables

   - Copy `sample.env` to `.env` in the project root.
   - Set `ANTHROPIC_API_KEY` (and `OPENAI_API_KEY` only if you plan to use OpenAI).

4. Run the agent

   - `python main.py`
   - When prompted, enter your research question.

5. View results
   - The structured response is printed to the console.
   - A copy is appended to `research_output.txt` in the project root.

Notes

- To change the model, edit `ChatAnthropic(model="claude-3-5-sonnet-20241022")` in `main.py`.
- To tweak tool behavior (e.g., Wikipedia result length), edit `tools.py`.
