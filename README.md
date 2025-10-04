# MCP Introduction - Weather Server & Client

This project demonstrates the **Model Context Protocol (MCP)** by implementing a weather server and client that allows an AI assistant (Claude) to fetch real-time weather data from the National Weather Service API.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Usage Examples](#usage-examples)
- [Troubleshooting](#troubleshooting)
- [Common Issues We Experienced](#common-issues-we-experienced)

---

## 🌟 Overview

### Weather MCP Server
- **Location**: `weather/weather.py`
- **Purpose**: Provides weather-related tools via MCP protocol
- **Tools**:
  - `get_alerts`: Fetches active weather alerts for a US state
  - `get_forecast`: Gets weather forecast for a specific latitude/longitude
- **Data Source**: National Weather Service (NWS) API

### MCP Client
- **Location**: `mcp-client/client.py`
- **Purpose**: Connects to MCP servers and uses Claude AI to process natural language queries
- **Features**:
  - Connects to Python or Node.js MCP servers
  - Interactive chat loop for user queries
  - Handles tool calling and response formatting
  - Uses Anthropic's Claude API for natural language understanding

---

## 📁 Project Structure

```
mcp-introduction/
├── weather/                  # Weather MCP Server
│   ├── weather.py           # Server implementation
│   ├── pyproject.toml       # Server dependencies
│   ├── uv.lock              # Lock file
│   └── README.md            # Server documentation
│
├── mcp-client/              # MCP Client
│   ├── client.py            # Client implementation
│   ├── client_broken.py     # Backup of broken version
│   ├── .env                 # Environment variables (API keys)
│   ├── pyproject.toml       # Client dependencies
│   ├── uv.lock              # Lock file
│   └── README.md            # Client documentation
│
└── README.md                # This file
```

---

## 🔧 Prerequisites

- **Python**: 3.13 or higher
- **uv**: Fast Python package installer and runner
- **Anthropic API Key**: Required for Claude AI (paid service)
- **Operating System**: Windows (PowerShell commands provided)

---

## 📦 Installation

### 1. Install `uv` (if not already installed)

```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### 2. Add `uv` to PATH (Temporary - per session)

```powershell
$env:Path = "C:\Users\<YOUR_USERNAME>\.local\bin;$env:Path"
```

**Note**: Replace `<YOUR_USERNAME>` with your actual Windows username.

**For permanent PATH setup**, run:
```powershell
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Users\<YOUR_USERNAME>\.local\bin",
    "User"
)
```
Then restart your terminal or VS Code.

### 3. Install Dependencies

#### For Weather Server:
```powershell
cd weather
uv sync
```

#### For MCP Client:
```powershell
cd mcp-client
uv sync
```

---

## ⚙️ Configuration

### Setting up the Anthropic API Key

1. **Get your API key** from [Anthropic Console](https://console.anthropic.com/)
2. **Create a `.env` file** in the `mcp-client/` directory

**IMPORTANT**: The `.env` file must be UTF-8 encoded **without BOM**. Use this PowerShell command:

```powershell
cd mcp-client
[System.IO.File]::WriteAllText(
    (Join-Path (Get-Location) '.env'),
    "ANTHROPIC_API_KEY=your-api-key-here`n",
    [System.Text.UTF8Encoding]::new($false)
)
```

Replace `your-api-key-here` with your actual Anthropic API key.

**Example `.env` file content**:
```
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxxxxxxxxxx
```

---

## 🚀 Running the Application

### Option 1: Run with One Command (Recommended)

From the `mcp-client/` directory:

```powershell
# Make sure uv is in PATH first
$env:Path = "C:\Users\<YOUR_USERNAME>\.local\bin;$env:Path"

# Run the client with the weather server
cd mcp-client
uv run client.py ..\weather\weather.py
```

### Option 2: Run from Project Root

```powershell
# From the mcp-introduction/ directory
$env:Path = "C:\Users\<YOUR_USERNAME>\.local\bin;$env:Path"
cd mcp-client
uv run client.py ..\weather\weather.py
```

### Expected Output

```
API Key loaded: sk-ant-api...
Connected to server with tools: ['get_alerts', 'get_forecast']

MCP Client Started!
Type your queries or 'quit' to exit.

Query:
```

---

## 💬 Usage Examples

Once the client is running, you can ask natural language questions:

### Get Weather Forecast

```
Query: What's the weather forecast for San Francisco at latitude 37.7749, longitude -122.4194?
```

```
Query: Get me the weather forecast for New York City at latitude 40.7128, longitude -74.0060
```

### Get Weather Alerts

```
Query: Are there any weather alerts for California?
```

```
Query: Get weather alerts for TX
```

**Note**: For alerts, use the two-letter US state code (e.g., CA, NY, TX, FL).

### Exit the Client

```
Query: quit
```

---

## 🐛 Troubleshooting

### Common Issues We Experienced

#### 1. **`uv` Command Not Recognized**

**Problem**: 
```
uv : The term 'uv' is not recognized as the name of a cmdlet, function, script file, or operable program.
```

**Solution**:
The `uv` executable is not in your system PATH.

**Temporary fix** (current terminal session only):
```powershell
$env:Path = "C:\Users\<YOUR_USERNAME>\.local\bin;$env:Path"
```

**Permanent fix**:
```powershell
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Users\<YOUR_USERNAME>\.local\bin",
    "User"
)
```
Then restart your terminal/VS Code.

---

#### 2. **Anthropic API Authentication Error**

**Problem**:
```
Error: "Could not resolve authentication method. Expected either api_key or auth_token to be set..."
```

**Root Causes**:
- `.env` file doesn't exist
- `.env` file has wrong encoding (UTF-16 with BOM instead of UTF-8 without BOM)
- API key not loaded from `.env`

**Solution**:

1. **Create/recreate the `.env` file with correct encoding**:
```powershell
cd mcp-client
[System.IO.File]::WriteAllText(
    (Join-Path (Get-Location) '.env'),
    "ANTHROPIC_API_KEY=your-actual-api-key-here`n",
    [System.Text.UTF8Encoding]::new($false)
)
```

2. **Verify the file encoding**:
```powershell
# Check first few bytes (should NOT start with 255, 254 which indicates BOM)
Get-Content .env -Encoding byte | Select-Object -First 10
```

3. **Verify content**:
```powershell
Get-Content .env
```

**Why this happens**: PowerShell's default `Out-File` creates UTF-8 files with BOM (Byte Order Mark), which can cause Python's `dotenv` library to fail reading the file.

**Code fix applied**: Modified `client.py` to explicitly load `.env` from the script's directory:
```python
env_path = Path(__file__).parent / '.env'
load_dotenv(dotenv_path=env_path)
```

---

#### 3. **Insufficient Anthropic Credits**

**Problem**:
```
Error code: 400 - {'type': 'error', 'error': {'type': 'invalid_request_error', 
'message': 'Your credit balance is too low to access the Anthropic API...'}}
```

**Solution**:
1. Go to [Anthropic Billing](https://console.anthropic.com/settings/billing)
2. Add credits to your account ($5-10 is sufficient for learning/testing)
3. Anthropic API is pay-as-you-go and very cost-effective

**Alternative free options for learning**:
- **Ollama** (local, completely free)
- **OpenAI** (free $5 credit for new accounts)
- **GitHub Models** (free preview access)

---

#### 4. **Python Indentation Errors**

**Problem**: 
Methods inside classes had incorrect indentation, causing syntax errors.

**Solution**:
Ensure all class methods are indented by 4 spaces from the class definition:

```python
class MCPClient:
    def __init__(self):  # ← 4 spaces
        pass
    
    async def method(self):  # ← 4 spaces
        code_here  # ← 8 spaces
```

---

#### 5. **Module Not Found Errors**

**Problem**:
```
ModuleNotFoundError: No module named 'mcp'
```

**Solution**:
Install dependencies using `uv sync`:
```powershell
cd mcp-client  # or weather/
uv sync
```

Then run with `uv run` instead of plain `python`:
```powershell
uv run client.py ..\weather\weather.py
```

---

## 📚 Additional Resources

- [Model Context Protocol Documentation](https://modelcontextprotocol.io/)
- [Anthropic API Documentation](https://docs.anthropic.com/)
- [National Weather Service API](https://www.weather.gov/documentation/services-web-api)
- [FastMCP Documentation](https://github.com/anthropics/mcp)

---

## 🔑 Key Learnings

### Environment Setup
- ✅ `uv` needs to be in PATH to work
- ✅ Each terminal session needs PATH set (unless made permanent)
- ✅ Dependencies must be synced with `uv sync` before running

### File Encoding Issues
- ✅ `.env` files must be UTF-8 **without BOM**
- ✅ PowerShell's default `Out-File` adds BOM (use `[System.Text.UTF8Encoding]::new($false)`)
- ✅ Always load `.env` with explicit path to avoid working directory issues

### MCP Architecture
- ✅ Server provides tools (functions) via stdio
- ✅ Client connects to server and uses AI to understand queries
- ✅ AI decides when to call tools based on user input
- ✅ Results flow back through client to user

### API Costs
- ✅ Anthropic Claude API requires credits (not free)
- ✅ Testing costs are minimal (<$0.01 per query typically)
- ✅ Consider free alternatives like Ollama for extensive testing

---

## 📝 Notes

- The weather server uses the free National Weather Service API (US only)
- Claude API responses may vary based on model version
- For production use, implement proper error handling and logging
- Consider rate limiting when making multiple requests

---

**Happy Learning! 🎉**

If you encounter any issues not covered here, check:
1. `uv` is in PATH
2. `.env` file encoding is correct (UTF-8 without BOM)
3. Dependencies are installed (`uv sync`)
4. Anthropic account has credits
