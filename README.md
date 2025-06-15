# LangChain ReAct Agent: Search & Weather Assistant

A intelligent AI agent built with LangChain that combines web search capabilities with real-time weather data retrieval. The agent uses the ReAct (Reasoning and Acting) framework to break down complex queries and execute appropriate tools to provide comprehensive answers.

## 🚀 Features

- **Web Search**: Utilizes DuckDuckGo search to find information on the internet
- **Weather Data**: Fetches real-time weather conditions for any city using WeatherStack API
- **ReAct Framework**: Implements reasoning and acting patterns for intelligent query processing
- **Chain of Thought**: Agent explains its reasoning process while solving queries
- **Multi-step Problem Solving**: Can handle complex queries requiring multiple tool interactions

## 🛠️ Technologies Used

- **LangChain**: Framework for developing applications with large language models
- **OpenAI GPT**: Large language model for reasoning and text generation
- **DuckDuckGo Search**: Web search functionality
- **WeatherStack API**: Real-time weather data provider
- **Python**: Programming language


## 💡 How It Works

The agent follows the ReAct (Reasoning and Acting) pattern:

1. **Reasoning**: The agent analyzes the input query and determines what information is needed
2. **Acting**: It selects and executes appropriate tools (search or weather)
3. **Observation**: It processes the results from the tools
4. **Iteration**: It continues reasoning and acting until the query is fully answered

### Available Tools

- **`DuckDuckGoSearchRun`**: Searches the web for information
- **`get_weather_data`**: Fetches current weather conditions for a specified city

## 📁 Project Structure

```
langchain-react-agent/
│
├── agents_in_langchain.ipynb    # Main notebook with agent implementation
├── README.md                    # Project documentation
└── requirements.txt             # Python dependencies (optional)
```

## 🔍 Example Interaction

**User Query**: "Find the capital of Madhya Pradesh, then find its current weather condition"

**Agent Process**:
1. **Thought**: I need to find the capital of Madhya Pradesh
2. **Action**: Use DuckDuckGo search tool
3. **Observation**: Found that Bhopal is the capital
4. **Thought**: Now I need to get weather data for Bhopal
5. **Action**: Use weather tool for Bhopal
6. **Observation**: Retrieved current weather conditions
7. **Final Answer**: Provides comprehensive response with both pieces of information

