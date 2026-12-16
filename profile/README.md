[![Maskbreak — fraud checks for signups, logins and checkouts](https://raw.githubusercontent.com/sentinelsup/.github/main/profile/maskbreak.svg)](https://maskbreak.com)

[**Try the Next.js sandbox**](https://github.com/sentinelsup/maskbreak-nextjs) · [Documentation](https://docs.maskbreak.com/) · [API reference](https://maskbreak.com/api) · [Service status](https://maskbreak.com/status)

Maskbreak checks a browser visit and returns a recommendation with reasons. Your app decides whether to continue, ask for verification or stop the action.

## Try a signup

Start with the [Next.js sandbox](https://github.com/sentinelsup/maskbreak-nextjs). Run three sample signups and inspect the response for **allow**, **review** and **block**. The examples use synthetic data and need no account or API key.

Already have a signup form?

- **[Supabase Auth](https://github.com/sentinelsup/maskbreak-supabase)** — Check a signup in a signed Before User Created hook.
- **[Cloudflare Workers](https://github.com/sentinelsup/maskbreak-cloudflare-worker)** — Check form submissions at the edge before they reach your server.

## Connect your backend

| SDK | Install | Working example |
| --- | --- | --- |
| [Node.js and TypeScript](https://github.com/sentinelsup/maskbreak-node) | `npm install @sentinelsup/sdk` | [Repeat signups](https://github.com/sentinelsup/maskbreak-node/blob/main/examples/signup-guard.js) |
| [Python](https://github.com/sentinelsup/maskbreak-python) | `pip install sentinelsup` | [Django middleware](https://github.com/sentinelsup/maskbreak-python/blob/main/examples/django_middleware.py) |
| [PHP](https://github.com/sentinelsup/maskbreak-php) | `composer require sentinelsup/sdk` | [WooCommerce checkout](https://github.com/sentinelsup/maskbreak-php/blob/main/examples/woocommerce-checkout.php) |

Keep your API key on the server. Start in **watch mode** to see how the recommendations apply to real traffic while signups continue. [Read the integration guide →](https://maskbreak.com/integrate.md)

## Look up an IP address

Connect the [Maskbreak MCP server](https://github.com/sentinelsup/maskbreak-mcp#setup) to a developer tool to check an IP against public Tor and cloud-hosting lists. VPN, proxy and device checks need a live browser visit.

---

[Plans and usage](https://maskbreak.com/pricing) · [Support](https://maskbreak.com/contact) · [Report a vulnerability privately](https://maskbreak.com/responsible-disclosure) · [Maintainer](https://github.com/kaspartomson20-alt)
