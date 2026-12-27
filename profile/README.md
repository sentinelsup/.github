[![Maskbreak — fraud checks for signups, logins and checkouts](https://raw.githubusercontent.com/maskbreak-labs/.github/main/profile/maskbreak.svg)](https://maskbreak.com)

[**Try the Next.js sandbox**](https://github.com/maskbreak-labs/maskbreak-nextjs) · [Documentation](https://docs.maskbreak.com/) · [API reference](https://maskbreak.com/api) · [Service status](https://maskbreak.com/status)

Maskbreak checks a browser visit and returns a recommendation with reasons. Your app decides whether to continue, ask for verification or stop the action.

## Try a signup

Start with the [Next.js sandbox](https://github.com/maskbreak-labs/maskbreak-nextjs). Run three sample signups and inspect the response for **allow**, **review** and **block**. The examples use synthetic data and need no account or API key.

Already have a signup form?

- **[Supabase Auth](https://github.com/maskbreak-labs/maskbreak-supabase)** — Check a signup in a signed Before User Created hook.
- **[Cloudflare Workers](https://github.com/maskbreak-labs/maskbreak-cloudflare-worker)** — Check form submissions at the edge before they reach your server.

## Connect your backend

| SDK | Install | Working example |
| --- | --- | --- |
| [Node.js and TypeScript](https://github.com/maskbreak-labs/maskbreak-node) | `npm install @sentinelsup/sdk` | [Repeat signups](https://github.com/maskbreak-labs/maskbreak-node/blob/main/examples/signup-guard.js) |
| [Python](https://github.com/maskbreak-labs/maskbreak-python) | `pip install maskbreak` | [Django middleware](https://github.com/maskbreak-labs/maskbreak-python/blob/main/examples/django_middleware.py) |
| [PHP](https://github.com/maskbreak-labs/maskbreak-php) | `composer require sentinelsup/sdk` | [WooCommerce checkout](https://github.com/maskbreak-labs/maskbreak-php/blob/main/examples/woocommerce-checkout.php) |

Keep your API key on the server. Start in **watch mode** to see how the recommendations apply to real traffic while signups continue. [Read the integration guide →](https://maskbreak.com/integrate.md)

## Check service status

Connect the [Maskbreak MCP server](https://github.com/maskbreak-labs/maskbreak-mcp#setup) to your developer tool to check API health and uptime. No API key is required.

---

[Plans and usage](https://maskbreak.com/pricing) · [Support](https://maskbreak.com/contact) · [Report a vulnerability privately](https://maskbreak.com/responsible-disclosure) · [Maintainer](https://github.com/kaspartomson20-alt)
