# MCP Multi-Tool Agent

A comprehensive Model Control Protocol (MCP) server that provides mathematical calculations, email functionality, Paint automation, and various utility tools through a unified interface.

## 🚀 Features

### 📊 Mathematical Operations
- **Basic Arithmetic**: Addition, subtraction, multiplication, division
- **Advanced Math**: Power, square root, cube root, factorial, logarithm
- **Trigonometry**: Sine, cosine, tangent functions
- **List Operations**: Sum of lists, remainder calculations
- **Special Functions**: Custom mining operation (a - b - b)

### 📧 Email Capabilities
- **Gmail Integration**: Send emails using Gmail API with OAuth2 authentication
- **Personalized Format**: Automatic greeting with receiver name and signature from Amlan
- **Rich Text Support**: Proper line break handling for formatted email content
- **Secure Authentication**: Uses OAuth2 credentials instead of app passwords

### 🎨 Paint Automation
- **Application Control**: Open Microsoft Paint and maximize on primary monitor
- **Drawing Tools**: Draw rectangles with custom coordinates
- **Text Integration**: Add text to Paint canvas
- **Combined Operations**: Draw rectangles with text in single operations

### 🔧 Utility Tools
- **String Processing**: Convert strings to ASCII values
- **Mathematical Sequences**: Generate Fibonacci numbers
- **Exponential Calculations**: Sum of exponentials from integer lists
- **Image Processing**: Create thumbnails from images
- **Resource Management**: Dynamic greeting resources

## 📁 File Structure

- `example_mcp_server.py` - Main MCP server with all tools
- `example2.py` - Alternative server configuration  
- `talk2mcp.py` - Client interface for interacting with MCP servers

## 🛠️ Installation

### Prerequisites
```bash
pip install mcp
pip install fastmcp
pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib
pip install python-dotenv
pip install pywinauto
pip install pydirectinput
pip install keyboard
pip install pillow
```

### Gmail API Setup
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing
3. Enable Gmail API
4. Create OAuth 2.0 Client ID credentials (Desktop Application)
5. Download `credentials.json` and place in project directory

### Environment Setup
Create a `.env` file (optional for Gmail API):
```
