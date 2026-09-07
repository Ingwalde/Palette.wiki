# Palette Wiki

Full-stack colour palette app and a small **community** (v5.0): accounts own palettes, a public
feed shows what people publish, and you can fork anyone's palette or import colours from an image,
a Figma file or a Pinterest board. Solo portfolio project built to a production bar: httpOnly-cookie
auth with CSRF, an async FastAPI backend on PostgreSQL, Redis-backed rate limiting, OAuth import
tokens encrypted at rest, a dark theme, encrypted secrets, and continuous delivery to a live server.

**Live demo: [palettes-app.com](https://palettes-app.com)** · [Changelog](https://github.com/Ingwalde/Palette/blob/main/CHANGELOG.md) · [Roadmap](https://github.com/Ingwalde/Palette/blob/main/ROADMAP.md)

```text
React + TypeScript → Fetch API → FastAPI (async) → PostgreSQL
```

![Palette page — swatch grid, colour-vision simulation, fork/report, contrast matrix](https://raw.githubusercontent.com/Ingwalde/Palette/main/docs/assets/palette.png)

| Home — the community feed | Admin — colour-row editor | Export — PNG preview |
|---|---|---|
| ![Home](https://raw.githubusercontent.com/Ingwalde/Palette/main/docs/assets/home.png) | ![Admin](https://raw.githubusercontent.com/Ingwalde/Palette/main/docs/assets/admin.png) | ![Export](https://raw.githubusercontent.com/Ingwalde/Palette/main/docs/assets/export.png) |

## Start here

- **[Setup](Setup)** — run the stack locally with Docker.
- **[Architecture](Architecture)** — ER model, request path, auth flow (Mermaid diagrams).
- **[API Reference](API-Reference)** — versioned, paginated `/api/v1`.

## Topics

| Area | Page |
| --- | --- |
| System design & diagrams | [Architecture](Architecture) |
| HTTP endpoints | [API Reference](API-Reference) |
| Auth (cookies + CSRF + refresh) | [Authentication](Authentication) |
| Schema & migrations | [Database](Database) |
| Ship to the VM | [Deployment](Deployment) |
| Health, Sentry, backups | [Operations](Operations) |
| Encrypted secrets (SOPS + age) | [Secrets](Secrets) |
| Local dev setup | [Setup](Setup) |
| Common issues | [Troubleshooting](Troubleshooting) |
| Repo hygiene | [Git Cleanup](Git-Cleanup) |

## Stack

**Frontend** React 19 · TypeScript · Vite · vanilla-extract · TanStack Query · React Router (code-split) · self-hosted fonts · Vitest · Playwright · Lighthouse CI · Sentry
**Backend** FastAPI (async) · SQLAlchemy 2.0 · PostgreSQL 16 (JSONB + GIN) · Alembic · Argon2id · Redis · slowapi
**Infra** Docker Compose · nginx · GHCR · GitHub Actions CI/CD · CodeQL · Dependabot · Cloudflare + Caddy · SOPS + age

> This wiki mirrors the in-repo [`docs/`](https://github.com/Ingwalde/Palette/tree/main/docs).
> The repo docs are the source of truth; edits should land there first.
