<div align="center">
  <img src="docs/logo.svg" width="96" height="96" alt="GameAsset Forge Logo" />
  <h1>GameAsset Forge</h1>

<p align="center">
  <img src="docs/cover.png" alt="game-asset-agent cover" width="800" />
</p>
  <p><strong>Multi-agent game asset generation platform with Art Director, Prompt Engineer, and Reviewer agents.</strong></p>

  <p>
    <a href="https://github.com/wangchaozhi/game-asset-agent/releases"><img src="https://img.shields.io/github/v/release/wangchaozhi/game-asset-agent?color=007aff&label=Release" alt="Release" /></a>
    <a href="https://github.com/wangchaozhi/game-asset-agent/stargazers"><img src="https://img.shields.io/github/stars/wangchaozhi/game-asset-agent?style=flat&color=f59e0b" alt="Stars" /></a>
  </p>

  <p>
[简体中文](README.md) | **English** | [日本語](README.ja.md)
  </p>

  <p>
    <a href="https://github.com/wangchaozhi/game-asset-agent/releases/latest">Download Latest</a>
  </p>
</div>

---

GameAsset Forge is a multi-agent collaborative platform for generating production-ready game assets: **one-sentence brief → Art Director breakdown → Prompt Engineer optimization → Image Engine generation → Reviewer QA**, producing ready-to-use sprites, icons, seamless tiles, backgrounds, UI elements, and concept art.

## Features

- **Multi-Agent Pipeline** — Art Director, Prompt Engineer, and Reviewer LLM agents collaborate; the Reviewer scores outputs across dimensions via `ReviewPolicy` and automatically triggers feedback-driven retries on failures
- **Multi-Model Compatibility**
  - **Image Engines**: OpenAI Images (`gpt-image-1` / `dall-e-3`), Stability AI, Replicate (FLUX/SDXL), Tongyi Wanxiang (DashScope), local SD WebUI (A1111), local ComfyUI, built-in Mock generator
  - **Audio Engines**: ElevenLabs SFX, Stability Stable Audio, built-in Mock synthesizer (SFX / BGM)
  - **LLM Brains**: Anthropic Claude, Google Gemini, any OpenAI-compatible endpoint (OpenAI / DeepSeek / Ollama / vLLM …)
- **Advanced Generation Capabilities** — Reference-image `img2img`, transparent background removal, seamless tile edge self-check, style profile anchoring, character description cards + seed consistency, sprite sheet packing (Phaser/Unity JSON), and fixed-seed reproducibility
- **Zero-Key Out-of-the-Box** — Works without any API keys using built-in deterministic SVG / WAV generators and rule templates so you can experience the entire workflow immediately
- **Web UI** — Image & audio generation, SSE real-time progress, asset gallery (search / filter / rename / regenerate / export), job history, style profiles, cost tracking, and system status
- **Deployment & Ops** — Multi-stage Dockerfile + `docker-compose`, single-admin Token auth, cost/usage tracking, and job cancellation
- **Engineering** — npm workspaces monorepo, TypeScript strict mode, ESLint + Prettier, Vitest, GitHub Actions CI

## Quick Start

```bash
npm install
npm run dev
```

- Web UI: `http://localhost:5173`
- API Server: `http://localhost:8787`

You can test the complete pipeline right away with the built-in placeholder generator. To connect real models:

```bash
cp .env.example .env   # On Windows use: copy .env.example .env
# Edit .env with your API keys and restart
```

> Note: The server reads configuration from environment variables. On Windows PowerShell you can run
> `$env:ANTHROPIC_API_KEY='sk-...'; npm run dev`, or use any dotenv loader.

### Production Mode

```bash
npm run build   # Builds shared + web frontend and typechecks the server
npm start       # Server serves both API and static frontend on port 8787
```

## Configuration

| Environment Variable  | Description                                                                 | Default                     |
| --------------------- | --------------------------------------------------------------------------- | --------------------------- |
| `PORT` / `HOST`       | Server listen port and host                                                 | `8787` / `127.0.0.1`        |
| `DATA_DIR`            | Asset data directory (relative to `packages/server`)                        | `./data`                    |
| `QUEUE_CONCURRENCY`   | Number of concurrent generation jobs                                        | `1`                         |
| `AUTH_TOKEN`          | When set, requires Bearer auth on all `/api` routes and shows a login page  | — (disabled)                |
| `LLM_PROVIDER`        | `anthropic` / `openai` / `gemini` / `none` (auto-detected from keys by default) | auto                    |
| `ANTHROPIC_API_KEY`   | Enables Claude as the agent brain                                           | —                           |
| `OPENAI_API_KEY`      | Enables OpenAI-compatible LLM + OpenAI Images                               | —                           |
| `OPENAI_BASE_URL`     | OpenAI-compatible endpoint (DeepSeek, Ollama, etc.)                         | `https://api.openai.com/v1` |
| `GEMINI_API_KEY`      | Enables Google Gemini as the agent brain                                    | —                           |
| `LLM_MODEL`           | Model used by the agents                                                    | Provider default            |
| `STABILITY_API_KEY`   | Enables Stability AI (images + Stable Audio)                                | —                           |
| `REPLICATE_API_TOKEN` | Enables Replicate (FLUX / SDXL)                                             | —                           |
| `DASHSCOPE_API_KEY`   | Enables Tongyi Wanxiang (DashScope)                                         | —                           |
| `SD_WEBUI_URL`        | Local SD WebUI URL (requires `--api`)                                       | —                           |
| `COMFYUI_URL`         | Local ComfyUI URL                                                           | —                           |
| `ELEVENLABS_API_KEY`  | Enables ElevenLabs sound effects                                            | —                           |

### Docker Deployment

```bash
docker compose up -d --build   # Visit http://localhost:8787
```

Multi-stage Docker image (compiles `shared`/`web`, runs server with `tsx`) with persistent `gaf-data` volume. Configure API keys as needed under `environment` in `docker-compose.yml`.

## Directory Structure

```text
├── packages/
│   ├── shared/    # Shared types, zod schemas, style presets (single source of truth)
│   └── server/    # Fastify server: agent pipeline, model adapters, queue, storage, API
├── apps/
│   └── web/       # React + Vite frontend
└── docs/          # Architecture and API documentation
```

## Scripts

| Command                           | Description                                               |
| --------------------------------- | --------------------------------------------------------- |
| `npm run dev`                     | Start server (8787) and frontend dev server (5173) together |
| `npm run build`                   | Full production build                                     |
| `npm test`                        | Run all unit tests (Vitest)                               |
| `npm run lint` / `npm run format` | Lint / format codebase                                    |
| `npm run typecheck`               | Monorepo-wide TypeScript typecheck                        |

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — Layering, multi-agent pipeline, and adding new providers
- [API Reference](docs/API.md) — REST + SSE endpoints
- [Roadmap](docs/ROADMAP.md) — v0.2–v0.6 feature plan, priorities, and implementation order

## License

MIT
