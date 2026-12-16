# dfaber.dev

Personal site. Plain HTML + one CSS file, no build step, hosted on GitHub Pages.

```
index.html        home page
404.html          GitHub Pages serves this for unknown paths
assets/style.css  all styling (light + dark via prefers-color-scheme)
favicon.svg
CNAME             tells GitHub Pages the custom domain (dfaber.dev)
.nojekyll         skip Jekyll processing
```

## Deploy

1. Create a public repo, e.g. `DF1229/dfaber.dev` (or `DF1229/DF1229.github.io`), and push this folder to `main`.
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `(root)`.
3. Custom domain: `dfaber.dev` (already set by the `CNAME` file). Save.
4. Once DNS resolves and the certificate is issued, tick **Enforce HTTPS**.
   `.dev` is on the HSTS preload list, so browsers only load it over HTTPS: the site
   won't open until GitHub's certificate is issued (usually minutes, up to ~24h).

## DNS (at your registrar)

Apex `dfaber.dev`:

| Type  | Name | Value             |
|-------|------|-------------------|
| A     | @    | 185.199.108.153   |
| A     | @    | 185.199.109.153   |
| A     | @    | 185.199.110.153   |
| A     | @    | 185.199.111.153   |
| AAAA  | @    | 2606:50c0:8000::153 |
| AAAA  | @    | 2606:50c0:8001::153 |
| AAAA  | @    | 2606:50c0:8002::153 |
| AAAA  | @    | 2606:50c0:8003::153 |
| CNAME | www  | DF1229.github.io  |

Recommended: verify the domain under your GitHub account (**Settings → Pages → Add a domain**),
which adds a TXT record and stops anyone else claiming `dfaber.dev` on Pages.

Check with:

```powershell
Resolve-DnsName dfaber.dev -Type A
```

## Local preview

```powershell
python -m http.server 8000
```

Then open http://localhost:8000. (Opening `index.html` directly works too, but root-relative
paths like `/assets/style.css` need a server.)
