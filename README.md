# LegendNoob Studios — Website

Source of the LegendNoob Studios storefront (`index.html`, single self-contained file).
Deployed with Cloudflare Pages over HTTPS.

## Games

- **Palm Coast** — Beta 1.0 — out now for Windows, macOS (Apple Silicon / Intel) and Linux
- **Deeper Than Us** — coming 2027
- **Gold Hunt** — coming January 15, 2027

## Downloads

Game builds are large (90–145 MB each), so they are hosted outside the repository.
Download buttons on the site point to these files (set in the `PCF` object inside `index.html`):

| Platform | File |
| --- | --- |
| Windows 10/11 (64-bit) | `Palm-Coast-Windows.exe` |
| macOS — Apple Silicon (M1–M4) | `Palm-Coast-Mac-AppleSilicon.zip` |
| macOS — Intel | `Palm-Coast-Mac-Intel.zip` |
| Linux (64-bit) | `Palm-Coast-Linux.tar.xz` |

> This repository intentionally contains only the website source. Do not commit the
> build files here — Cloudflare Pages rejects files over 25 MB and GitHub blocks
> files over 100 MB in regular commits.
