## Usage

1. Run your MCP server using streamable HTTP transport (not SSE or stdio).
2. Set the URL in the environment variable `MCP_SERVER_URL`.
3. Run Collmbo.
4. Send a message in Slack that triggers tool execution.

```sh
$ cat env
SLACK_APP_TOKEN=xapp-1-...
SLACK_BOT_TOKEN=xoxb-...
OPENAI_API_KEY=sk-...
LITELLM_MODEL=gpt-4o
MCP_SERVER_URL=https://example.com/mcp

$ docker run -it --env-file ./env ghcr.io/iwamot/collmbo:latest-slim
```