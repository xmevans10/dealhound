# DealHound

DealHound is an account-free MCP link formatter. Its live tool, `purchase_link`, takes a direct Amazon.com product URL you or your agent already found and returns a tagged product URL and affiliate disclosure. Show the disclosure alongside the link. The tool does not search for products, verify prices or inventory, or place orders. Search pages, carts, checkout pages, other merchants, and URLs carrying another publisher’s affiliate tag are not supported.

The hosted MCP endpoint is `https://dealhound.xmevans10.workers.dev/mcp`. The TypeScript worker in `worker/` runs on Cloudflare Workers and does not require OAuth or a user account. The legacy Python files in `chatgpt-plugin/` are historical prototypes and must not be deployed.

## Check and build
```sh
npm ci --prefix worker
npm run check --prefix worker
npm test --prefix worker
node scripts/build-site.mjs
npm run build --prefix worker
```

See [deployment](docs/DEPLOYMENT.md), [launch plan](docs/LAUNCH_PLAN.md), [source review](docs/SOURCE_REVIEW.md) and [submission](docs/SUBMISSION.md).

The public [ChatGPT listing](https://chatgpt.com/plugins/plugin_asdk_app_6abfc859e82c81919d9b55f5dc92232a) and [MCPServers.org listing](https://mcpservers.org/servers/xmevans10/dealhound) describe the hosted service. A directory listing does not establish eligibility for Amazon commissions in ChatGPT or another MCP client. Retailer search and feeds are not part of the live tool. See [data-source activation](docs/DATA_SOURCES.md).
