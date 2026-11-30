# Arivali Books plugin

A ChatGPT and Claude plugin for the Arivali bookstore (www.arivali.in): Tamil Nadu school guides and exam books in Tamil and English medium. It bundles two skills (shop rules and first-time setup) with the Arivali MCP connector, which has no sign-in and offers search, book details, policies, contact details, quotes and orders with a UPI payment link.

## Layout

- `plugin.json`, `mcp.json`: ChatGPT (portable Agent Plugins format, OpenAI extras under `extensions.com.openai`)
- `.claude-plugin/plugin.json`, `.mcp.json`: Claude
- `skills/`: shared by both

## Connector URL

Testing uses the sandbox, `https://sandbox.arivali.in/mcp/public`. For production, change the URL in both `mcp.json` and `.mcp.json` to `https://www.arivali.in/mcp/public`.

## Install for testing

- Claude: zip this folder, then Customize > Plugins > Add > Upload plugin, and connect the "arivali" connector on the plugin's Connectors tab.
- ChatGPT: install from a local folder in the ChatGPT desktop app.
