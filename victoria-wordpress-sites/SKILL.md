---
name: Victoria WordPress Sites
description: MUST use whenever the user mentions Triptrap, Triptrap Shop, TriptrapCraft, the Victoria Portfolio, "the portfolio", "min portfolio", victoria.levahub.net, or triptrap.levahub.net, or asks about content, products, orders, WordPress plugins, or the stack behind those sites. Explains where to look, the tech stack, and safe read-before-write handling for the two live WordPress sites.
---

# Victoria WordPress Sites

Use this skill for any request about **Victoria Portfolio** or **Triptrap Shop**. They are two separate live WordPress installations on the levahub cluster; confirm which one the user means if the wording is ambiguous ("the site", "the shop", a generic "portfolio"), and never mix their tools or credentials.

## Sites at a glance

| | Victoria Portfolio | Triptrap Shop |
| --- | --- | --- |
| Site | https://victoria.levahub.net | https://triptrap.levahub.net |
| Brand | Victoria Portfolio | TriptrapCraft ("Små stole. Store hverdagsøjeblikke.") |
| Purpose | Portfolio and pages | Danish WooCommerce shop |
| WordPress | 7.2.0 | 7.2.0 |
| Commerce | None | WooCommerce 11.2.3 |
| Plugins seen publicly | Elementor 3.29.0, MetaSlider, WPForms, WP Mail SMTP | Elementor, Jetpack, Code Snippets, WooCommerce, WordPress MCP Adapter |
| MCP server | `wordpress-portfolio` | `wordpress-triptrap` |
| MCP endpoint | https://victoria.levahub.net/wp-json/mcp/mcp-adapter-default-server | https://triptrap.levahub.net/wp-json/mcp/mcp-adapter-default-server |
| Admin UI | https://victoria.levahub.net/wp-admin/ (human-operated) | https://triptrap.levahub.net/wp-admin/ (human-operated) |
| Kubernetes namespace | `victoria-portfolio` | `triptrap-shop` |
| Time/locale | Check the response/site; do not assume | Europe/Copenhagen, Danish-language store |

Both sites run the official **WordPress MCP Adapter** plugin on top of the WordPress Abilities API. Triptrap already has it; Portfolio needs it installed/active before its MCP server works. The adapter's default server exposes three meta-tools: discover abilities, get ability info, and execute an ability.

## Tech stack and where things live

- **Hosting:** Bitnami WordPress Helm chart 34.2.16 in k3s on `k8s-worker-01-oracle`, with a MariaDB 13.1.2 release and a `local-path` PVC per site. Each site is a single WordPress replica (strategy `Recreate`), behind Envoy Gateway with public and tailnet HTTPRoutes and Cloudflare DNS/TLS.
- **Platform:** Cilium network policy, Flux GitOps, Sealed Secrets, Envoy Gateway, cert-manager, Tailscale, VictoriaMetrics/VictoriaLogs, Backrest/Restic backups. Backrest schedules: `victoria-portfolio` at 03:15 UTC and `triptrap-shop` at 03:45 UTC in `k8s/services/backrest/config.json`.
- **GitOps manifests:** `achimento/levahub/k8s/services/victoria-portfolio/victoria-portfolio.yaml`, `achimento/levahub/k8s/services/triptrap-shop/triptrap-shop.yaml`, and the OpenCode wiring in `k8s/services/opencode/`. Plugins, themes, media and database data live in the site's PVC/MariaDB, not in Git.
- **Content and commerce:** Use the WordPress MCP servers. Do not try to reach `wp-admin` or call `/wp-json` from a shell; the OpenCode sandbox has no WordPress admin credentials and should use only connected MCP tools. Never ask for, read, print or expose WordPress credentials, Application Passwords, WooCommerce keys or customer PII.
- **Site health/ops:** Use the `kubernetes` MCP for pod status, events and logs in the site's namespace, `victorialogs` for cluster logs, and the monitoring dashboards for site metrics. No Kubernetes exec, secret reads, or direct database access. Propose manifest changes via a PR to `achimento/levahub`.

## How to act

1. **Identify the site and job.** Portfolio = pages/posts/media and Elementor layouts. Triptrap = WordPress pages/posts/media plus WooCommerce products, variations, orders and reports.
2. **Use the matching MCP server.** In OpenCode Code Mode the servers are exposed under their normalized names (`wordpress_portfolio` / `wordpress_triptrap`); discover the actual connected tools first. For the adapter's default server, run discover-abilities, inspect the relevant ability schema, then execute it.
3. **Read before writing.** Resolve the exact post/page/product/order ID or slug first and report what you found. Default to read-only.
4. **Confirm live changes.** Before creating, updating, publishing, deleting, changing stock/price/order status, issuing refunds, or touching customers/payments, show the exact site, object, and proposed change and ask for confirmation. Prefer drafts and previews over publishing; never create test orders or test products on the live shop — use a draft product or ask first.
5. **Respect ability coverage.** WordPress 7.2 core abilities are read-only; WooCommerce provides product/order abilities; Elementor layouts and plugin settings are usually not editable through core abilities. If the needed ability is missing, say so plainly, explain whether it needs wp-admin/manual work or a levahub/WordPress ability change, and do not claim it was changed. Never invent prices, stock, order statuses or page content; quote them from the site/MCP response.
6. **Verify.** After any permitted change, re-read the affected object through the MCP server and report the verified result. If the server is missing, disconnected or returns `401`, stop and tell the user the operator needs to check the WordPress MCP Adapter or the `victoria-opencode-wordpress-*` secrets in the `opencode` namespace; do not try to extract credentials or improvise another access path.
