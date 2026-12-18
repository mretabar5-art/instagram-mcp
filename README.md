# Instagram Public Profile MCP

Remote MCP server using Streamable HTTP, intended for Claude-compatible MCP connectors.

## Tools
- `instagram_get_public_profile`: attempts to read public Open Graph metadata for a username.
- `instagram_get_profile_link`: returns the profile URL.

Default username: `dr.ebrahimitabar`.

## Important limitations
This project does **not** use the official Instagram API. It only attempts to read public webpage metadata and may fail because Instagram can require login, rate-limit requests, block hosting IPs, or change its page structure. It cannot reliably read posts, comments, private data, messages, or Insights. Do not use it to bypass access controls or scrape at high volume.

For reliable account data, use Meta's official API and required permissions.

## Run locally
Requires Node.js 20+.

```bash
npm install
npm start
```

Health check: `http://localhost:3000/health`  
MCP endpoint: `http://localhost:3000/mcp`

## Deploy to Render
1. Push this repository to GitHub.
2. In Render, choose **New + → Blueprint** and connect the GitHub repository.
3. Render reads `render.yaml` and creates the web service.
4. After deployment, verify `https://YOUR-SERVICE.onrender.com/health`.
5. Your remote MCP endpoint is `https://YOUR-SERVICE.onrender.com/mcp`.

Keep the repository private if preferred. Never commit passwords, access tokens, or `.env` files.

## Connect to Claude
If your Claude plan/workspace supports remote MCP connectors, open Claude settings and find **Connectors** (or **Integrations**) → **Add custom connector**. Enter the HTTPS MCP endpoint ending in `/mcp`. The exact availability and UI depend on your Claude plan and workspace administrator settings.
