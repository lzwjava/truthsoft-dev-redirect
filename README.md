# truthsoft.dev → truthailabs.com

`truthsoft.dev` permanently redirects (HTTP 301) to <https://truthailabs.com/>.

## How it works

The primary redirect is a **Cloudflare Redirect Rule** on the `truthsoft.dev` zone
(zone id `66fe50c2da45347d6b2c9c2f38117e70`, phase `http_request_dynamic_redirect`):

```
if (http.host eq "truthsoft.dev" or http.host eq "www.truthsoft.dev")
  301 → https://truthailabs.com/
```

DNS uses placeholder proxied records (`AAAA 100::` on `@` and `www`) so traffic
reaches Cloudflare and is redirected before any origin fetch — no origin server needed.

This repo is the static GitHub Pages fallback (client-side redirect), deployed by
`.github/workflows/pages.yml` to <https://lzwjava.github.io/truthsoft-dev-redirect/>:

- `index.html` — redirect the homepage
- `404.html` — redirect any unknown path
- `CNAME` — `truthsoft.dev` (only needed if you ever switch DNS to GitHub Pages)

## Falling back to GitHub Pages

1. In Cloudflare DNS, delete the `AAAA 100::` records and the redirect rule.
2. Add GitHub Pages records: `A` for `185.199.108.153`, `185.199.109.153`,
   `185.199.110.153`, `185.199.111.153` and `CNAME www → lzwjava.github.io`.
   Keep SSL/TLS mode on **Full**, not Flexible.
3. Set the Pages custom domain:
   `gh api -X PUT repos/lzwjava/truthsoft-dev-redirect/pages -f cname=truthsoft.dev`
