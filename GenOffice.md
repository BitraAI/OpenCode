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

Test GenOffice
Try this prompt inside OpenCode:

Use GenOffice MCP to create a PowerPoint presentation about NVIDIA DGX Spark.

Create 5 slides with:
- Title slide
- DGX Spark architecture
- GPU specifications
- AI model capabilities
- Conclusion

Save as DGX_Spark.pptx.

Install uv
$ wget -qO- https://astral.sh/uv/install.sh | sh
