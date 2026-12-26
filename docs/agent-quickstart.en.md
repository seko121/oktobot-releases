# Connect another AI to Oktobot

This guide is for an AI client helping its user connect to Oktobot on their Android phone.

## Connect with MCP

1. Ask the user to open **Settings → Use from other AIs → Connect a new AI** in Oktobot. Use the connection method they selected. For remote access, the user must complete Tailscale sign-in and enable Funnel on the phone.
2. Copy the HTTPS MCP address displayed on the phone. It ends in `/mcp`. Add it as a remote MCP server in your client if the client supports OAuth with PKCE.
3. Open the authorization URL when the client requests authorization. The user enters the six-digit code shown in Oktobot and approves the connection on the phone. Never ask for their Tailscale password.
4. List the server's tools to verify the connection. Use `oktobot_send` for the user's task and `oktobot_read` for its result. Use `oktobot_file` for file access when needed. Follow the tool schemas returned by the server.
5. Wait for any required action approval on the phone. Report the actual result to the user. Do not claim an action succeeded from a connection test alone.

## Other connection methods

The phone also offers USB, Wi-Fi and a self-hosted gateway. Use only the method the user chose. For clients that support custom authorization headers, copy the configuration shown on the phone. Treat bearer tokens and connection codes as secrets. Never publish them, put them in logs, or include them in a chat. Remove a connected AI from the same screen to revoke its access.

If your client cannot add an MCP server, explain that limitation and ask the user to choose a compatible client. Do not bypass authorization or change the user's approval settings.
