<div align="center">
  <img src="docs/logo.svg" width="96" height="96" alt="GameAsset Forge Logo" />
  <h1>GameAsset Forge</h1>

<p align="center">
  <img src="docs/cover.png" alt="game-asset-agent cover" width="800" />
</p>
  <p><strong>アートディレクター・プロンプトエンジニア・レビュアーが協働するマルチエージェント・ゲーム素材生成プラットフォーム</strong></p>

  <p>
    <a href="https://github.com/wangchaozhi/game-asset-agent/releases"><img src="https://img.shields.io/github/v/release/wangchaozhi/game-asset-agent?color=007aff&label=Release" alt="Release" /></a>
    <a href="https://github.com/wangchaozhi/game-asset-agent/stargazers"><img src="https://img.shields.io/github/stars/wangchaozhi/game-asset-agent?style=flat&color=f59e0b" alt="Stars" /></a>
  </p>

  <p>
[简体中文](README.md) | [English](README.en.md) | **日本語**
  </p>

  <p>
    <a href="https://github.com/wangchaozhi/game-asset-agent/releases/latest">最新版をダウンロード</a>
  </p>
</div>

---

GameAsset Forge は、マルチエージェントが協働するゲーム素材生成プラットフォームです。**一言の要件 → アートディレクターによる分解 → プロンプトエンジニアの最適化 → 画像エンジンでの生成 → レビュアーによる品質検査**という流れで、ゲームにすぐ使える素材（スプライト、アイコン、シームレスタイル、背景、UI、コンセプトアート）を生成します。

## 主な機能

- **マルチエージェントパイプライン** — アートディレクター／プロンプトエンジニア／レビュアーの 3 つの LLM エージェントが連携。レビュアーが `ReviewPolicy` に沿って多角的に採点し、基準未満の場合はフィードバック付きで自動リトライ
- **マルチモデル対応**
  - **画像エンジン**：OpenAI Images（`gpt-image-1` / `dall-e-3`）、Stability AI、Replicate（FLUX/SDXL）、通義万相（DashScope）、ローカル SD WebUI（A1111）、ローカル ComfyUI、内蔵 Mock ジェネレーター
  - **音声エンジン**：ElevenLabs 効果音、Stability Stable Audio、内蔵 Mock シンセサイザー（効果音 / BGM）
  - **LLM ブレイン**：Anthropic Claude、Google Gemini、任意の OpenAI 互換エンドポイント（OpenAI / DeepSeek / Ollama / vLLM など）
- **高度な生成機能** — 参照画像 `img2img`、透過背景切り抜き、シームレスタイルの継ぎ目自動チェック、スタイルプロファイル固定、キャラクター設定カード + シード一貫性、スプライトシート合成（Phaser/Unity JSON）、固定シード再現
- **API キー不要で体験可能** — キー未設定時でも内蔵の決定論的 SVG / WAV ジェネレーターとルールテンプレートで全フローを動作確認可能
- **Web UI** — 画像／音声生成、SSE リアルタイム進捗、アセットギャラリー（検索／絞り込み／リネーム／再生成／エクスポート）、ジョブ履歴、スタイルプロファイル、コスト集計、システム状態
- **デプロイと運用** — マルチステージ Dockerfile + `docker-compose`、単一管理者トークン認証、コスト／使用量トラッキング、ジョブキャンセル
- **エンジニアリング** — npm workspaces モノレポ、TypeScript strict、ESLint + Prettier、Vitest、GitHub Actions CI

## クイックスタート

```bash
npm install
npm run dev
```

- Web UI：`http://localhost:5173`
- API サーバー：`http://localhost:8787`

設定なしで内蔵プレースホルダージェネレーターによる一連のフローを体験できます。実際のモデルを接続する場合：

```bash
cp .env.example .env   # Windows の場合は copy .env.example .env
# .env に必要な API キーを記入して再起動
```

> 注：サーバーは環境変数から設定を読み込みます。Windows PowerShell では
> `$env:ANTHROPIC_API_KEY='sk-...'; npm run dev` と直接指定するか、任意の dotenv ローダーを使用してください。

### 本番モード

```bash
npm run build   # shared + フロントエンドをビルドし、サーバーを型チェック
npm start       # ポート 8787 で API とフロントエンド静的ファイルを同時配信
```

## 設定

| 環境変数              | 説明                                                             | デフォルト                  |
| --------------------- | ---------------------------------------------------------------- | --------------------------- |
| `PORT` / `HOST`       | サーバーのリッスンポート／ホスト                                 | `8787` / `127.0.0.1`        |
| `DATA_DIR`            | 素材データディレクトリ（`packages/server` からの相対パス）       | `./data`                    |
| `QUEUE_CONCURRENCY`   | 同時実行する生成ジョブ数                                         | `1`                         |
| `AUTH_TOKEN`          | 設定すると全 `/api` に Bearer 認証が必要になりログイン画面を表示 | —（無効）                   |
| `LLM_PROVIDER`        | `anthropic` / `openai` / `gemini` / `none`（省略時はキーから自動判定） | 自動                  |
| `ANTHROPIC_API_KEY`   | エージェントブレインとして Claude を有効化                       | —                           |
| `OPENAI_API_KEY`      | OpenAI 互換 LLM + OpenAI Images を有効化                         | —                           |
| `OPENAI_BASE_URL`     | OpenAI 互換エンドポイント（DeepSeek / Ollama 等）                | `https://api.openai.com/v1` |
| `GEMINI_API_KEY`      | エージェントブレインとして Google Gemini を有効化                | —                           |
| `LLM_MODEL`           | エージェントが使用するモデル                                     | プロバイダ既定              |
| `STABILITY_API_KEY`   | Stability AI（画像 + Stable Audio）を有効化                      | —                           |
| `REPLICATE_API_TOKEN` | Replicate（FLUX / SDXL）を有効化                                 | —                           |
| `DASHSCOPE_API_KEY`   | 通義万相（DashScope）を有効化                                    | —                           |
| `SD_WEBUI_URL`        | ローカル SD WebUI アドレス（`--api` 必須）                       | —                           |
| `COMFYUI_URL`         | ローカル ComfyUI アドレス                                        | —                           |
| `ELEVENLABS_API_KEY`  | ElevenLabs 効果音を有効化                                        | —                           |

### Docker デプロイ

```bash
docker compose up -d --build   # http://localhost:8787 にアクセス
```

マルチステージビルド（`shared`/`web` をコンパイルし、`tsx` でサーバーを実行）で、データは `gaf-data` ボリュームに永続化されます。API キーは `docker-compose.yml` の `environment` に適宜設定してください。

## ディレクトリ構成

```text
├── packages/
│   ├── shared/    # 共有型、zod スキーマ、スタイルプリセット（契約の単一ソース）
│   └── server/    # Fastify サーバー：エージェントパイプライン、モデルアダプタ、キュー、保存、API
├── apps/
│   └── web/       # React + Vite フロントエンド
└── docs/          # アーキテクチャおよび API ドキュメント
```

## 主なスクリプト

| コマンド                          | 説明                                                     |
| --------------------------------- | -------------------------------------------------------- |
| `npm run dev`                     | サーバー（8787）とフロントエンド開発サーバー（5173）を同時起動 |
| `npm run build`                   | フルビルド                                               |
| `npm test`                        | 全ユニットテストを実行（Vitest）                         |
| `npm run lint` / `npm run format` | リント／フォーマット                                     |
| `npm run typecheck`               | リポジトリ全体の型チェック                               |

## ドキュメント

- [アーキテクチャ設計](docs/ARCHITECTURE.md) — レイヤー設計、マルチエージェントパイプライン、新規プロバイダの拡張方法
- [API リファレンス](docs/API.md) — REST + SSE エンドポイント
- [ロードマップ](docs/ROADMAP.md) — v0.2–v0.6 の機能計画、優先度、実装順序

## ライセンス

MIT
