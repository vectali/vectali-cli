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

Use Node.js 20+ and set `VECTALI_API_KEY` in your environment to convert images or access your account.

```sh
npx github:vectali/vectali-cli convert logo.png -o logo.svg
```

Once the package is published to npm, run it directly or install it globally as `vectali`.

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

## Limits and idempotency

- Each account includes **3 free hosted API trial conversions**. Images can be up to **10 MiB** and **4 MP** (4,096 pixels per side).
- The CLI prints the `Idempotency-Key` before uploading. After an interrupted upload, retry with `--idempotency-key` using that same key and the same image bytes.

Licensed under [Apache-2.0](./LICENSE).
