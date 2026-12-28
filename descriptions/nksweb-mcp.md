The separate npm package is retired. Websites on NKS-Web have an MCP server built in, so the AI assistant connects straight to the address of the website and nothing is installed on the computer. The server has the same 49 tools the package had.

## How to connect

```json
{
  "mcpServers": {
    "nksweb": {
      "type": "http",
      "url": "https://your-site.example/api/v1/mcp",
      "headers": { "X-Api-Key": "${NKSWEB_API_KEY}" }
    }
  }
}
```

Replace `your-site.example` with your own website. Every website on NKS-Web has an address of its own. A client that supports OAuth 2.1 sign-in needs only the `url`: it opens a browser, where you sign in with your account on that website and approve the permissions.

## Moving from the package

Remove the entry with `npx @nks-hub/nksweb-mcp` and use the one above. The address from `NKSWEB_URL` moves to `url`, and the API key stays the same.

If you still run the package over HTTP, use 0.3.7 or newer. In versions 0.3.5 and 0.3.6 that mode listened on all network interfaces and did not check who was calling ([GHSA-qww2-w986-gp4w](https://github.com/nks-hub/nksweb-mcp/security/advisories/GHSA-qww2-w986-gp4w)). Stdio mode is not affected.

## What the assistant can do

- Write and edit pages, articles, categories, news and redirects.
- Change a single block of a page and leave the rest alone.
- Read messages from the contact form and mark them as handled.
- Report traffic, the most visited pages and traffic sources.
- Manage users, files and settings.

The permissions of the key or the account decide. With a key for reading statistics the assistant can neither change nor delete anything.
