# Installing the Clerkfield MCP server

Clerkfield verifies U.S. businesses against official state records and searches UCC lien filings. The server is hosted, so there is nothing to install.

## Recommended: remote server with sign-in (no key)

Add this server entry. The `type` must be `streamableHttp`; the server does not offer the older SSE transport.

```json
{
  "mcpServers": {
    "clerkfield": {
      "type": "streamableHttp",
      "url": "https://clerkfield.com/mcp"
    }
  }
}
```

Do not add an `Authorization` header. On first use the client opens the Clerkfield sign-in page (OAuth); the user signs in or creates a free account there.

## Alternative: API key

If the user prefers a key, they create one at https://clerkfield.com/app (profile, API keys) and the entry gets a header:

```json
{
  "mcpServers": {
    "clerkfield": {
      "type": "streamableHttp",
      "url": "https://clerkfield.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

Never write a key into the file without the user providing it.

## Check that it works

List the server's tools. Ask it to check the coverage for a state, or to verify a business, for example "Is Publix Super Markets active in Florida?".
