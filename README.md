<a href="https://vectali.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-dark.svg#gh-dark-mode-only">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg#gh-light-mode-only">
    <img alt="Vectali" width="240" src="https://raw.githubusercontent.com/vectali/.github/main/assets/vectali-logo-light.svg">
  </picture>
</a>

# Vectali CLI

Convert raster images to SVG and download SVG, PDF, EPS, or DXF from your terminal. The CLI has no external runtime dependencies.

[Docs](https://vectali.com/docs/) · [API Keys](https://app.vectali.com/api) · [Pricing](https://vectali.com/pricing/#api)

## Quickstart

Use Node.js 20+ and set `VECTALI_API_KEY` in your environment to convert images or access your account. Run directly with `npx` or install globally:

```sh
npx @vectali/cli convert logo.png -o logo.svg
npm i -g @vectali/cli
```

## Commands

| Command | Description |
| --- | --- |
| `health` | Calls public `GET /health` without an API key. |
| `allowance` | Shows monthly allowance, granted credits, and remaining free trial conversions. |
| `convert <file> [-o path] [--idempotency-key key]` | Saves SVG beside the input by default. Use `-o -` for SVG on stdout and metadata on stderr. |
| `download <id> --format <format> -o <path>` | Downloads SVG, PDF, EPS, or DXF from a saved conversion without using a credit. |

## Pricing

Every verified account includes **3 free lifetime hosted trial conversions**. No credit card required.

[Monthly API plans](https://vectali.com/pricing/#api) range from **$19/month for 500 conversions** (about $0.038 per image) to **$1,199/month for 100,000 conversions** (about $0.012 per image). These rates assume you use the full monthly allowance. The REST API, SDKs, CLI, and MCP share one allowance.

One credit covers one successful new conversion. Failed conversions use no credits. Stored conversions include **SVG, PDF, EPS, and DXF** downloads. With `store=false`, you get the SVG immediately and cannot download any format later.

## Image limits

The hosted API and remote MCP accept PNG, JPG, GIF, BMP, and WebP files up to **10 MiB**, **36 MP**, and **8,192 px per side**. If an image exceeds **4 MP** or **4,096 px per side**, the service automatically resizes it to fit both limits before tracing.

## Storage and retries

Use `vectali convert logo.png --no-store` to save the SVG locally without storing the conversion on Vectali.

The CLI prints the `Idempotency-Key` before uploading. For stored conversions, retry an interrupted upload with `--idempotency-key` using the same key, image bytes, and cleanup options.

Licensed under [Apache-2.0](./LICENSE).
