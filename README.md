# MCP Course - Weather Server Implementation

A comprehensive Model Context Protocol (MCP) learning project that demonstrates how to build and interact with MCP servers using weather data from the National Weather Service API.

## 🌟 Project Overview

This project is designed as a learning resource for understanding MCP (Model Context Protocol) implementation. It includes:

- **Weather MCP Server**: A FastMCP server that provides weather alerts and resources
- **Interactive Client**: A chat-based client using LangChain and Groq LLM
- **Echo Resources**: Demonstration of MCP resource handling
- **Greeting Prompts**: Example of MCP prompt functionality

## 🏗️ Project Structure

```
mcpcourse/
├── main.py                 # Simple hello world entry point
├── pyproject.toml          # Project configuration and dependencies
├── README.md               # This file
├── uv.lock                 # UV package manager lock file
├── .python-version         # Python version specification
└── server/
    ├── weather.py          # MCP weather server implementation
    ├── client.py           # Interactive chat client
    ├── weather.json        # MCP server configuration
    └── .env                # Environment variables (API keys)
```

## 🚀 Features

### Weather Server (weather.py)
- **Weather Alerts**: Get active weather alerts for US states via NWS API
- **Echo Resource**: Simple resource demonstration
- **Greeting Prompts**: Customizable greeting generation
- **Async Support**: Full asynchronous operation with proper error handling

### Interactive Client (client.py)
- **Memory-Enabled Chat**: Persistent conversation history
- **LLM Integration**: Uses Groq's Llama model for responses
- **Command Support**: Built-in commands for clearing history and exiting
- **MCP Integration**: Seamless interaction with MCP servers

## 📋 Prerequisites

- **Python**: Version 3.13 or higher
- **UV Package Manager**: For dependency management
- **Groq API Key**: For LLM functionality

## ⚙️ Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd mcpcourse
   ```

2. **Install dependencies using UV**:
   ```bash
   uv sync
   ```

3. **Set up environment variables**:
   - Copy your Groq API key to `server/.env`
   - Format: `GROQ_API_KEY = "your_api_key_here"`

## 🎯 Usage

### Running the Basic Hello World
```bash
uv run main.py
```

### Running the Interactive Weather Client
```bash
uv run server/client.py
```

### Available Chat Commands
- Type your weather-related questions naturally
- `clear` - Clear conversation history
- `exit` or `quit` - End the conversation

### Example Queries
- "What are the current weather alerts in California?"
- "Show me weather warnings for Texas"
- "Any severe weather in Florida?"

## 🔧 Key Dependencies

- **mcp[cli]** (≥1.27.0): Core MCP functionality
- **mcp-use** (≥1.7.0): MCP client utilities
- **langchain-groq** (≥1.1.2): Groq LLM integration
- **python-dotenv** (≥1.2.2): Environment variable management

## 🌐 API Integration

### National Weather Service API
- **Base URL**: https://api.weather.gov
- **Endpoints Used**: `/alerts/active/area/{state}`
- **Rate Limits**: Respectful usage with proper User-Agent headers
- **Data Format**: GeoJSON responses

## 🏃‍♂️ Quick Start Example

1. **Start the client**:
   ```bash
   uv run server/client.py
   ```

2. **Ask about weather**:
   ```
   You: What weather alerts are active in California?
   Assistant: [Weather alerts and information will be displayed]
   ```

3. **Continue the conversation** - the system remembers context!

## 🔄 MCP Server Configuration

The weather server is configured in `server/weather.json`:
- Uses UV to run the MCP server
- Points to the weather.py implementation
- Configured for the specific project path

## 🎓 Learning Objectives

This project demonstrates:
- **MCP Server Creation**: How to build servers with FastMCP
- **Tool Implementation**: Creating callable functions with proper typing
- **Resource Handling**: Dynamic resource creation and management
- **Prompt Systems**: Implementing reusable prompt templates
- **Client Integration**: Connecting to and using MCP servers
- **Error Handling**: Robust async error management
- **API Integration**: Working with external REST APIs

## 🤝 Contributing

This is an educational project. Feel free to:
- Add new weather-related tools
- Improve error handling
- Add more resource types
- Enhance the client interface

## 📄 License

Educational project - see project guidelines for usage terms.

---

Built with ❤️ for learning MCP development