## Usage

1. Run your MCP server(s) using streamable HTTP transport (not SSE or stdio).
2. Set the server name(s) and URL(s) in the `MCP_NO_AUTH_SERVERS` environment variable.
   - Single server: `name:url`
   - Multiple servers: pipe-separated (`name1:url1|name2:url2|...`)
3. Run Collmbo.
4. Send a message in Slack that triggers tool execution.
5. Check the Home tab in Slack to view configured MCP servers.

```sh
$ cat env
SLACK_APP_TOKEN=xapp-1-...
SLACK_BOT_TOKEN=xoxb-...
OPENAI_API_KEY=sk-...
LITELLM_MODEL=gpt-4o
MCP_NO_AUTH_SERVERS=MCP1:https://example.com/mcp|MCP2:https://example.org/servers/A/mcp|MCP3:https://example.org/servers/B/mcp

$ docker run -it --env-file ./env ghcr.io/iwamot/collmbo:latest
```

## Note

Currently only supports MCP servers without authentication. OAuth support is planned for future releases.