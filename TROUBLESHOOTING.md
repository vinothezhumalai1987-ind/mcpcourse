# Troubleshooting Guide - MCP Course Project

This guide helps resolve common issues you might encounter while working with the MCP weather server project.

## 🚨 Common Issues & Solutions

### 1. Installation Problems

#### UV Not Found
```
Error: 'uv' is not recognized as an internal or external command
```

**Solutions:**
- Install UV package manager: `pip install uv`
- Or download from: https://docs.astral.sh/uv/getting-started/installation/
- Restart your terminal after installation

#### Python Version Issues
```
Error: Python 3.13 or higher is required
```

**Solutions:**
- Check current version: `python --version`
- Install Python 3.13+ from https://python.org
- Update `.python-version` file if needed
- Use `uv python install 3.13` to install via UV

#### Dependency Installation Fails
```
Error: Failed to resolve dependencies
```

**Solutions:**
- Clear UV cache: `uv cache clean`
- Try: `uv sync --refresh`
- Check internet connection
- Verify `pyproject.toml` is not corrupted

### 2. Environment Variable Issues

#### Missing API Key Error
```
Error: GROQ_API_KEY environment variable not found
```

**Solutions:**
1. Check `.env` file exists in `server/` directory
2. Verify format: `GROQ_API_KEY = "your_key_here"`
3. Get API key from https://console.groq.com/
4. Restart the application after adding the key

#### Invalid API Key
```
Error: 401 Unauthorized - Invalid API key
```

**Solutions:**
- Verify API key is correct and active
- Check for extra spaces in `.env` file
- Regenerate key if necessary
- Ensure quotes are properly formatted

### 3. MCP Server Issues

#### Server Won't Start
```
Error: Failed to start MCP server
```

**Solutions:**
- Check file paths in `weather.json` are correct
- Verify Python path: `C:/Users/0173657/mcp/mcpcourse/server/weather.py`
- Update paths if project moved
- Check file permissions

#### Connection Refused
```
Error: Connection refused when connecting to MCP server
```

**Solutions:**
- Restart the client application
- Check if server process is running
- Verify no firewall blocking
- Try running server manually: `uv run server/weather.py`

#### Tool Not Found
```
Error: Tool 'get_alerts' not found
```

**Solutions:**
- Restart MCP server
- Check tool registration in `weather.py`
- Verify server configuration in `weather.json`
- Check for syntax errors in server code

### 4. API Integration Problems

#### Weather API Timeout
```
Error: Request timed out
```

**Solutions:**
- Check internet connection
- Verify NWS API is accessible: https://api.weather.gov
- Increase timeout in `weather.py` (currently 30 seconds)
- Try different state codes

#### Invalid State Code
```
Error: No alerts found or invalid state
```

**Solutions:**
- Use 2-letter state codes only (CA, NY, TX, etc.)
- Check state code spelling
- Try a state known to have alerts
- Verify API endpoint: `/alerts/active/area/{state}`

#### Rate Limiting
```
Error: 429 Too Many Requests
```

**Solutions:**
- Wait before making more requests
- Implement request delays
- Check User-Agent header is set
- Respect NWS API guidelines

### 5. Chat Client Issues

#### Client Won't Start
```
Error: Failed to initialize chat
```

**Solutions:**
- Verify all dependencies installed
- Check `.env` file exists and is valid
- Restart terminal/command prompt
- Try: `uv run --verbose server/client.py`

#### Memory Issues
```
Error: Out of memory or conversation too long
```

**Solutions:**
- Use `clear` command to reset history
- Restart client application
- Reduce `max_steps` in client configuration
- Check available system memory

#### LLM Connection Failed
```
Error: Failed to connect to Groq
```

**Solutions:**
- Verify internet connection
- Check API key validity
- Try different model: change in `client.py`
- Check Groq service status

### 6. Windows-Specific Issues

#### Path Separator Problems
```
Error: Invalid path format
```

**Solutions:**
- Use forward slashes `/` in configuration files
- Update `weather.json` paths if needed
- Use raw strings in Python: `r"C:\path\to\file"`

#### Permission Denied
```
Error: Permission denied accessing files
```

**Solutions:**
- Run terminal as administrator
- Check file permissions
- Move project to user directory
- Avoid system directories

### 7. Development Issues

#### Import Errors
```
Error: ModuleNotFoundError
```

**Solutions:**
- Run `uv sync` to install dependencies
- Check virtual environment activation
- Verify package versions in `pyproject.toml`
- Clear Python cache: delete `__pycache__` folders

#### Async/Await Errors
```
Error: RuntimeError: asyncio event loop is closed
```

**Solutions:**
- Restart the application
- Check for proper async/await usage
- Verify asyncio version compatibility
- Use `asyncio.run()` for main functions

## 🔧 Debugging Tips

### Enable Verbose Logging
Add to your scripts:
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

### Test Individual Components
1. **Test API directly**: 
   ```bash
   curl "https://api.weather.gov/alerts/active/area/CA"
   ```

2. **Test MCP server standalone**:
   ```bash
   uv run --with mcp[cli] mcp run server/weather.py
   ```

3. **Test environment loading**:
   ```python
   from dotenv import load_dotenv
   import os
   load_dotenv("server/.env")
   print(os.getenv("GROQ_API_KEY"))
   ```

### Check System Requirements
- Python version: `python --version`
- UV version: `uv --version`
- Available memory: Check system resources
- Network connectivity: `ping api.weather.gov`

## 📞 Getting Help

If issues persist:

1. **Check logs**: Look for error messages in terminal output
2. **Verify setup**: Follow installation steps exactly
3. **Test components**: Isolate the failing component
4. **Check versions**: Ensure all dependencies are compatible

### Common Commands for Diagnosis
```bash
# Check Python version
python --version

# Check UV installation
uv --version

# List installed packages
uv pip list

# Check project dependencies
uv tree

# Test API connectivity
curl -I https://api.weather.gov

# Run with verbose output
uv run --verbose server/client.py
```

## 🔄 Reset Instructions

To start fresh:
```bash
# Clean UV cache
uv cache clean

# Remove lock file
rm uv.lock

# Reinstall dependencies
uv sync

# Reset environment
# (manually recreate .env file with API key)
```

---

💡 **Pro Tip**: When reporting issues, include:
- Error messages (full stack trace)
- Python version
- Operating system
- Steps to reproduce
- Contents of relevant configuration files (without API keys)

Happy debugging! 🐛✨