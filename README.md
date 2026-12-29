<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/djino421502-lang/llm-gateway-bridge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="djino421502-lang/llm-gateway-bridge star, fork and clone history" src="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/djino421502-lang/llm-gateway-bridge"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="djino421502-lang/llm-gateway-bridge sponsor" src="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/djino421502-lang/llm-gateway-bridge/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">llm-gateway-bridge</h1>

<p align="center">Expose the Command Code API as OpenAI- and Anthropic-compatible endpoints through a zero-dependency Node.js reverse proxy.</p>

<p align="center">
  <a href="https://github.com/djino421502-lang/llm-gateway-bridge/stargazers"><img src="https://img.shields.io/github/stars/djino421502-lang/llm-gateway-bridge?style=social" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/last-commit/djino421502-lang/llm-gateway-bridge" alt="Last commit">
  <img src="https://img.shields.io/github/issues/djino421502-lang/llm-gateway-bridge" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/djino421502-lang/llm-gateway-bridge" alt="Top language">
</p>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

This project is a reverse proxy that accepts requests in the OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages formats and forwards them to the Command Code API. Existing OpenAI or Anthropic SDK clients can therefore point their base URL at this server without changing application code.

It is written in pure Node.js ESM and has no external dependencies. The request protocol was derived by analyzing network traffic from the official Command Code CLI, including the device-fingerprint and lifecycle pre-requests that the CLI sends.

## What it does

- Listens for OpenAI- and Anthropic-style HTTP requests on a configurable host and port.
- Translates each request into the Command Code envelope format and forwards it upstream.
- Translates the upstream responses, including streaming server-sent events, back into the client's expected format.
- Maintains a per-key device fingerprint and refreshes it automatically.
- Serves a dynamic model list and reports cache hit metrics.

## Features

| Area | Capability |
|------|-----------|
| OpenAI | Chat Completions (`/v1/chat/completions`) and Responses API (`/v1/responses`) |
| Anthropic | Messages API (`/v1/messages`), including `x-api-key` authentication for Anthropic SDKs |
| Streaming | Streaming and non-streaming responses for both API families |
| Tools | Tool calling (`tool_use`) |
| Input | Multimodal image input |
| Models | Reasoning effort control, dynamic model list, cache hit metrics |
| Identity | Device fingerprint disguise, per key, with auto-refresh |
| Reliability | Client disconnect detection with upstream abort; zero-output guard (429 for non-streaming, `response.failed` for streaming); consecutive timeouts mapped to 429 with auto-retry |
| Privacy | Privacy-aware logging |
| Web search | Optional mapping of Anthropic `web_search_20250305` to Command Code's `/v1/web-search` (opt-in) |

Operational endpoints: `/health` and `/v1/models`.

## Quick start / Installation

Requirements: Node.js. The Docker image is built on `node:22-alpine`, which indicates Node.js 22 is the target runtime.

Clone the repository and start the server:

```bash
git clone https://github.com/djino421502-lang/llm-gateway-bridge.git
cd llm-gateway-bridge
npm start
```

The repository ships with `config.json` configured to listen on `http://0.0.0.0:3050`.

To run in watch mode, which reloads automatically when files change:

```bash
npm run dev
```

## Usage

Pass your Command Code API key in the `Authorization` request header. Anthropic SDKs can send it in `x-api-key` instead. The key must start with `user_`. Any prefix is accepted as long as the key contains `user_`, for example `Bearer token_user_xxx`. The key does not need to be stored in a config file.

Chat Completions request:

```bash
curl http://127.0.0.1:3050/v1/chat/completions \
  -H "Authorization: Bearer user_xxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-v4-flash","messages":[{"role":"user","content":"hi"}]}'
```

Health check and model list:

```bash
curl http://127.0.0.1:3050/health
curl http://127.0.0.1:3050/v1/models -H "Authorization: Bearer user_xxxxxxxxx"
```

To use the Anthropic Messages endpoint with an SDK, set the SDK's base URL to the proxy address and provide the key as `x-api-key`. The endpoint path is `/v1/messages`.

### Container

The repository includes a `Dockerfile` (`node:22-alpine`) and a `docker-compose.yml` for container builds. A GitHub Actions workflow, `.github/workflows/docker-publish.yml`, publishes multi-architecture images to GHCR for `release` branch pushes and `v*` tags.

## Configuration

Settings are read from `config.json`, and most can be overridden with environment variables. The most commonly changed settings are listed below. Environment variables take precedence over `config.json` values.

### config.json

| Field | Default | Description |
|-------|---------|-------------|
| `port` | `3000` | Listen port. The shipped `config.json` uses `3050`. |
| `host` | `0.0.0.0` | Listen address. |
| `apiBase` | `api.commandcode.ai` base URL | Command Code API base URL. |
| `apiKey` | `""` | Optional fallback key. Requests can also send their own key in a header. |
| `logFile` | `""` | Log file path. Empty means console only. |
| `logLevel` | `info` | Log level. |
| `useProviderModels` | `true` | Fetch the model list dynamically from the provider API. |
| `useProviderModelsWithPlanFilter` | `false` | Filter models by the subscription plan of the current key. |
| `modelRefreshIntervalMs` | `300000` | Model list cache refresh interval (5 minutes). |
| `zdr` | `false` | Request ZDR-only routing from Command Code. |
| `cliMode` | `agent` | Envelope `mode` value. |
| `cliSessionMode` | `interactive` | `mode` value inside lifecycle metadata (`interactive` or `non-interactive`). |
| `fingerprintSalt` | `""` | Salt for the device fingerprint. Changing it rotates the identity for the whole fleet. |
| `deviceProjectDir` | `""` | Project directory reported in the fingerprint. Changing it gives each account a different device. |
| `emptySystemPlaceholder` | `true` | Sends a space placeholder when there is no system prompt. |
| `webSearch` | `false` | Enables the Anthropic `web_search_20250305` server tool through Command Code's `/v1/web-search`. |

### Key environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Listen port. |
| `HOST` | `0.0.0.0` | Listen address. |
| `CC_API_BASE` | `api.commandcode.ai` base URL | Upstream base URL. |
| `LOG_FILE` | empty | Log file path. Writes are synchronous. |
| `CMD_ZDR` | off | Set to `1` to enable ZDR-only routing. |
| `CC_CLI_MODE` | `agent` | Envelope `mode`. |
| `CC_MAX_BODY_MB` | `100` | Maximum request body size in MB. Larger requests receive `413`. |
| `CC_MAX_INFLIGHT` | `0` (unlimited) | In-process request cap. Requests over the limit receive `503`. |
| `CC_UPSTREAM_RETRY_MAX` | `2` | Retries for upstream disconnects that occur before any byte is sent downstream. |
| `CC_WEB_SEARCH` | off | Set to `1` to enable the web search server tool. |
| `CC_VERSION` | unset | Pins the CLI version reported upstream and disables automatic version lookup. |

<details>
<summary>Full list of environment variables</summary>

| Variable | Default | Description |
|----------|---------|-------------|
| `CC_UPSTREAM_PROXY` | unset | Routes requests to the Command Code upstream through an HTTP proxy (`http://` CONNECT only). |
| `PROJECT_SLUG` | `cc-proxy` | Value of the `x-project-slug` header. |
| `CC_USE_PROVIDER_MODELS` | `true` | Fetch the model list dynamically. |
| `CC_CLI_SESSION_MODE` | `interactive` | Lifecycle metadata `mode`. |
| `CC_FINGERPRINT_SALT` | empty | Fingerprint salt. |
| `CC_DEVICE_PROJECT_DIR` | empty | Project directory reported in the fingerprint. |
| `CC_EMPTY_SYSTEM_PLACEHOLDER` | `true` | Set to `false` to disable the placeholder for a missing system prompt. |
| `CC_MAX_TOOL_IMAGE_MB` | `6` | Per-request budget for tool screenshots (base64). Older screenshots are replaced with a placeholder. `0` disables the budget. |
| `CC_STREAM_IDLE_MS` | `30000` | Idle read timeout for streaming upstream reads. |
| `CC_NONSTREAM_IDLE_MS` | `90000` | Idle read timeout for non-streaming upstream reads. |
| `CC_UPSTREAM_RETRY_BASE_MS` | `400` | Backoff base in milliseconds. The delay is base multiplied by the attempt number. |
| `CC_CLIENT_DRAIN_TIMEOUT_MS` | unset (disabled) | Drops a client whose downstream backpressure lasts longer than this value. |
| `CC_KEEPALIVE_TIMEOUT_MS` | `65000` | Backend keep-alive timeout. `headersTimeout` is set to this value plus 1 second. It must be larger than the keepalive timeout of any reverse proxy in front. |
| `CC_WEB_SEARCH_TIMEOUT_MS` | `8000` | Timeout for a single `/v1/web-search` call. |
| `CC_VERSION_REFRESH_MS` | `86400000` (24h) | Interval for re-fetching the latest `command-code` version. `0` disables the startup fetch and the timer. |
| `CC_VERSION_URL` | npm `command-code/latest` | Custom endpoint that returns JSON with a `version` field. |

</details>

## Project structure

```
llm-gateway-bridge/
├── config.json             # Port, host, log path and other settings
├── package.json            # npm start / npm run dev
├── proxy.mjs               # Thin entry point and re-export facade
├── src/                    # Modular ESM implementation
│   ├── config.mjs          # Config loader, env constants, logger, shared state
│   ├── errors.mjs          # Status and error mapping, finish reasons, usage normalization
│   ├── http.mjs            # Body reader, backpressure, idle watchdog, JSON and auth helpers
│   ├── transport.mjs       # HTTP CONNECT tunnel and upstreamFetch
│   ├── session.mjs         # Device fingerprint, CLI version refresh, session and init
│   ├── models.mjs          # Built-in list, dynamic catalog (ETag/304), plan filtering
│   ├── web-search.mjs      # /v1/web-search execution and filters
│   ├── wire.mjs            # Command Code envelope builder, forwarding, OpenAI SSE translator
│   ├── server.mjs          # HTTP server, routing, /health, /v1/models
│   └── adapters/
│       ├── openai-chat.mjs             # /v1/chat/completions handler
│       ├── anthropic-codec.mjs         # Anthropic request and SSE codecs
│       ├── anthropic.mjs               # /v1/messages handler
│       ├── openai-responses-codec.mjs  # Responses request, image and SSE codecs
│       └── openai-responses.mjs        # /v1/responses handler
├── test/                   # Test suite (*.test.mjs) and helpers
├── captured-requests/      # Captured CLI traffic used as a protocol reference
├── Docker

