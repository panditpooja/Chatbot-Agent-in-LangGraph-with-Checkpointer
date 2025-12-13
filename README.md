# Chatbot AI Agent Using LangGraph

A sophisticated chatbot agent built with LangGraph that can answer questions by searching the web, use custom tools, and maintain conversation state across multiple interactions.

## Features

- **Web Search Integration**: Uses Tavily Search to fetch relevant information from the web
- **Custom Tools**: Includes a current date/time tool for time-based queries
- **Conversation Memory**: Maintains conversation state across calls using LangGraph's checkpointing system
- **Multi-thread Support**: Supports separate conversation threads for different users
- **Streaming Responses**: Provides real-time streaming of chatbot responses

## Architecture

The chatbot is built using:
- **LangGraph**: For building stateful, multi-actor applications with LLMs
- **LangChain**: For LLM integration and tool management
- **OpenRouter**: For accessing OpenAI models (using `gpt-oss-120b:free`)
- **Tavily**: For web search capabilities
- **Memory Checkpointing**: For maintaining conversation history

## Workflow

The chatbot follows this workflow:
1. User sends a message
2. Chatbot node processes the message
3. Conditional edge determines if tools are needed
4. If tools are needed, tool node executes them
5. Chatbot processes tool results and generates a response
6. Response is streamed back to the user

## Prerequisites

- Python 3.8 or higher
- OpenRouter API key
- Tavily API key (optional, but recommended for web search)

## Installation

1. Clone this repository:
```bash
git clone https://github.com/panditpooja/Chatbot-Agent-in-LangGraph-with-Checkpointer.git
cd Chatbot-AI-Agent-Using-LangGraph
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

3. Set up your environment variables:
   - Copy `env.example` to `.env` (or create `.env` manually)
   - Fill in your API keys in the `.env` file

## Configuration

Create a `.env` file in the root directory with the following variables:

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

## Usage

### Running the Notebook

1. Open the Jupyter notebook:
```bash
jupyter notebook building_chatbot_agent_in_langgraph.ipynb
```

2. Execute the cells in order to:
   - Set up the chatbot agent
   - Test basic queries
   - Test queries requiring tools
   - Test conversation memory

### Example Queries

- **Basic greeting**: "Hello! What can you do?"
- **Time-based query**: "What is the current date?"
- **Web search query**: "What is LangGraph?"
- **Event query**: "When is the next olympics?"
- **Memory test**: 
  - "Hi. My name is Pooja. Who are you?"
  - "What is my name?" (should remember the name from previous message)

### Using Different Threads

The chatbot supports multiple conversation threads. Use different `thread_id` values to maintain separate conversations:

```python
config_user_1 = {"thread_id": "user_1"}
process_query("Hi. My name is Pooja.", config=config_user_1)
process_query("What is my name?", config=config_user_1)  # Will remember the name
```

## Project Structure

```
Chatbot-AI-Agent-Using-LangGraph/
├── building_chatbot_agent_in_langgraph.ipynb  # Main notebook
├── README.md                                   # This file
├── env.example                                 # Environment variables template
├── .gitignore                                  # Git ignore rules
└── requirements.txt                            # Python dependencies
```

## Key Components

### State Definition
The chatbot uses a `State` class that maintains a list of messages for conversation history.

### Tools
1. **Tavily Search**: Searches the web for relevant information
2. **Current Date Tool**: Returns the current date and time

### Graph Nodes
- **Chatbot Node**: Processes user messages and generates responses
- **Tool Node**: Executes tools when needed

### Memory System
Uses `MemorySaver` checkpointer to maintain conversation state across calls, allowing the chatbot to remember previous interactions within the same thread.

## Dependencies

- `langchain-openai`: For OpenAI model integration via OpenRouter
- `langchain-tavily`: For Tavily web search integration
- `langgraph`: For building the agent graph
- `langchain-core`: Core LangChain functionality
- `python-dotenv`: For loading environment variables
- `jupyter`: For running the notebook
- `ipython`: For notebook display features

## Notes

- The chatbot uses OpenRouter's free model `gpt-oss-120b:free` by default
- Web search results are limited to 2 results per query (configurable)
- Memory is stored in-memory and will be lost when the notebook is restarted
- For production use, consider using a persistent checkpointing backend

## License

This project is open source and available for educational purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Acknowledgments

- Built with [LangGraph](https://github.com/langchain-ai/langgraph)
- Powered by [LangChain](https://github.com/langchain-ai/langchain)
- Model access via [OpenRouter](https://openrouter.ai/)
- Web search via [Tavily](https://tavily.com/)

## ✍️ Author

**Pooja Pandit**  
Master's in Information Science (Machine Learning)  
The University of Arizona

[![GitHub](https://img.shields.io/badge/GitHub-panditpooja-black?logo=github)](https://github.com/panditpooja)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-pooja--pandit-blue?logo=linkedin)](https://www.linkedin.com/in/pooja-pandit-177978135/)