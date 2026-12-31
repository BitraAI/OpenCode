Update .config/opencode/opencode.json to add GenOffice MCP

{
  "mcp": {
    "genoffice": {
      "type": "local",
      "command": [
        "C:\\Program Files\\GenOffice\\GenOffice.exe",
	"C:\\Program Files\\GenOffice\\resources\\cli\\genoffice.cjs",
        "mcp"
      ],
      "environment": {
        "ELECTRON_RUN_AS_NODE": "1"
      },
      "enabled": true
    }
  }
}
