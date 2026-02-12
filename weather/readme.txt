1、mcp server 配置
{
    "mcpServers": {
        "weather": {
        "disabled": false,
        "timeout": 60,
        "command": "uv",
        "args": [
          "--directory",
          "/Users/hongming/mywork/mcp-study/weather",
          "run",
          "weather.py"
        ],
        "transportType": "stdio"
      }
    }
}

2、加中间层的配置

{
    "mcpServers": {
        "weather": {
        "disabled": false,
        "timeout": 60,
        "command": "python",
        "args": [
          "/Users/hongming/mywork/mcp-study/weather/mcp_logger.py",
          "uv",
          "--directory",
          "/Users/hongming/mywork/mcp-study/weather",
          "run",
          "weather.py"
        ],
        "transportType": "stdio"
      }
    }
}
