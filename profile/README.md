# Maskbreak for developers

Use a server SDK to check a visit before signup or checkout. Use the MCP server to look up an IP address from a developer tool.

| Project | Install | Start with |
| --- | --- | --- |
| [Node.js SDK](https://github.com/sentinelsup/maskbreak-node) | `npm install @sentinelsup/sdk` | [Express signup guard](https://github.com/sentinelsup/maskbreak-node/blob/main/examples/signup-guard.js) |
| [Python SDK](https://github.com/sentinelsup/maskbreak-python) | `pip install sentinelsup` | [Django middleware](https://github.com/sentinelsup/maskbreak-python/blob/main/examples/django_middleware.py) |
| [PHP SDK](https://github.com/sentinelsup/maskbreak-php) | `composer require sentinelsup/sdk` | [WooCommerce checkout](https://github.com/sentinelsup/maskbreak-php/blob/main/examples/woocommerce-checkout.php) |
| [MCP server](https://github.com/sentinelsup/maskbreak-mcp) | `npx @sentinelsup/mcp` | [Claude and Cursor setup](https://github.com/sentinelsup/maskbreak-mcp#setup) |

### Your first visitor check

1. Add the browser script to the form you want to check.
2. Pass the network token and browser event ID to your backend. Keep the API key on the server.
3. Log the decision and its reasons in watch mode while you assess how it behaves on your traffic.

[Integration guide](https://maskbreak.com/integrate.md) · [API reference](https://maskbreak.com/api) · [Plans and usage limits](https://maskbreak.com/pricing) · [Service status](https://maskbreak.com/status)

[Support](https://maskbreak.com/contact) · [Report a vulnerability privately](https://maskbreak.com/responsible-disclosure) · [Kaspar Tomson](https://github.com/kaspartomson20-alt)
