# mario.dev.br

Personal linkbio page for Mario Rinaldi, built as a zero-build static site published from `docs/` via GitHub Pages behind Cloudflare.

## Local Development

```bash
npm install
npm start
```

This starts `http-server` serving `docs/` with caching disabled and gzip/brotli enabled.

## Themes

Themes are configured via CSS custom properties on `<html data-theme="...">` in `docs/index.html`:

- `minhocao` — Bike on Minhocão (São Paulo) background *(default)*
- `saothome` — São Thomé das Letras (MG) background
- `default` — Minimal solid white background without photo

## Deployment & Cloudflare Cache Purge

Pushes to `main` are deployed by GitHub Pages (`pages-build-deployment`). Once deployment succeeds, `.github/workflows/purge-cache.yml` automatically purges the Cloudflare zone cache (and can also be triggered manually via **Actions → Purge Cloudflare Cache → Run workflow**).

Required repository secrets:

- `CLOUDFLARE_ZONE_ID`
- `CLOUDFLARE_API_TOKEN` (with *Zone → Cache Purge* permission)

## License

See [LICENSE](./LICENSE). Based on [linkbio](https://github.com/angelod1as/linkbio) by Angelo Dias.