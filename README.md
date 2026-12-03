<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali CLI

Convert raster images to SVG, PDF, EPS, and DXF straight from your terminal or CI scripts. Requires Node.js 20+.

[Documentation](https://vectali.com/docs/) · [Code Examples](https://vectali.com/docs/code-examples/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api)

## Install

```bash
git clone --branch v0.3.1 https://github.com/vectali/vectali-cli.git
cd vectali-cli && npm install && npm run build
```

> Every Vectali account includes **3 free hosted API trial conversions** so you can test immediately.

## Quickstart

```bash
export VECTALI_API_KEY="your_server_api_key"

# Check remaining credits and free trial conversions
node dist/cli.js allowance

# Vectorize an image to SVG
node dist/cli.js convert logo.png -o logo.svg

# Download PDF, EPS, or DXF from a saved conversion ID (no extra credit)
node dist/cli.js download CONVERSION_UUID --format pdf -o logo.pdf
```

## Commands & Behavior

| Command | Description |
| --- | --- |
| `health` | Public API health check (no `VECTALI_API_KEY` required). |
| `allowance` | Prints monthly plan, granted credits, and remaining free trial conversions. |
| `convert <file> [-o path] [--idempotency-key key]` | Vectorizes an image. Defaults to `<basename>.svg`; pass `-o -` to write SVG to stdout and metadata to stderr. |
| `download <id> --format <svg|pdf|eps|dxf> -o <path>` | Downloads any vector format from an existing conversion without spending another credit. |

- Prints the `Idempotency-Key` before uploading so you can safely retry the exact same key and bytes after an interrupted upload.
- Reserves output destinations before uploading and never overwrites existing files.

## Limits & Billing

| Limit | Value |
| --- | --- |
| Input formats | PNG, JPG, GIF, BMP, WebP |
| Output formats | SVG, PDF, EPS, DXF |
| Max file size | 10 MiB |
| Max resolution | 4,000,000 pixels (4096 px max per side) |
| Billing | 3 free hosted trial conversions included; 1 credit per successful conversion, downloads are free |

- **Idempotent retries:** Every conversion accepts an `Idempotency-Key` (auto-generated UUID v4 if omitted). Reuse the same key and image bytes after an uncertain network error to avoid double-charging.
- **No automatic retries:** Failed requests raise a structured error with HTTP status, `X-Vectali-Request-Id`, and `Retry-After`.
- **Server-side only:** Keep `VECTALI_API_KEY` in server environment variables, never in browser code, prompts, or Git.
- **Safe transport defaults:** 260-second timeout, redirects disabled, and cookies ignored.

---

Apache-2.0 · Source & tests in [vectali/api-tooling](https://github.com/vectali/api-tooling) (`v0.3.1`).
