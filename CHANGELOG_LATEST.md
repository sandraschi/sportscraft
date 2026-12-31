# SportsCraft v0.2.1

## What is new

- Fixed: Copy and paste work with other programs, and web links open in the browser. Before, neither did. Languages such as Japanese and Chinese show up properly.
- Fixed: race prediction ignored the distance, so 1500 m and a marathon came out at the same pace.
- Fixed: The programs start on a Windows without the Visual C++ runtime. Before, they needed `VCRUNTIME140.dll` and did not start on a fresh Windows.
- Fixed: No black console window beside the app.
- MCP server: works with clients on an older protocol version.
- New: a Windows installer and a Claude Desktop extension.

## Downloads (Windows x64)

- `sportscraft-0.2.1-setup.exe`: installer for your user account, no admin rights needed.
- `sportscraft.exe`: the desktop window.
- `sportscraft-cli.exe`: command line.
- `sportscraft-mcp.exe`: MCP server.
- `sportscraft-v0.2.1.mcpb`: extension for Claude Desktop.
- `SHA256SUMS.txt`: checksums.

The files are not code-signed. If Windows SmartScreen warns, choose More info > Run anyway.
