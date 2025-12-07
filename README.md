# AGENTIC-AI

pip install -q langchain==1.0.5 langchain-core==1.0.4 langchain-community==0.4.1 pydantic==2.12.4 duckduckgo-search==8.1.1 langchain_experimental==0.0.42 ddgs==9.9.0

!pip show langchain langchain-core langchain-community pydantic duckduckgo-search langchain_experimental ddgs

from langchain_community.tools import DuckDuckGoSearchRun
search_tool = DuckDuckGoSearchRun()
results = search_tool.invoke('top news in india today')
print(results)

print(search_tool.name)
print(search_tool.description)
print(search_tool.args)

from langchain_community.tools import ShellTool

shell_tool = ShellTool()
results = shell_tool.invoke('ls')
print(results)
