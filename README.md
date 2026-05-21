# JackGPT Self-Hosted Stack Template

Recruiter-safe Docker Compose template inspired by a local JackGPT infrastructure stack. It shows how the services fit together without publishing private tunnel credentials, local volumes, account data, model files, or admin configuration.

## Services

- Ollama-compatible model server
- OpenWebUI-style chat surface
- Private metasearch service
- Image-generation web UI placeholder
- Optional reverse proxy edge
- Optional private ops/readiness monitor pattern, kept separate from the public homepage

## Safety Scope

This is a template, not the live production stack. It intentionally omits:

- Cloudflare tunnel tokens and account IDs
- Private ops dashboard credentials, alert topics, SMTP app passwords, and screenshots
- `.env` files and secret keys
- User databases, chats, logs, model weights, and generated images
- Private hostnames or local machine paths

## Usage

```bash
copy .env.example .env
docker compose up -d
```

## What Recruiters Should Inspect

The template shows the operational pattern: GPU/local-model service, chat UI, search utility, image generation, persistent volumes, health checks, and restart policies. The production JackGPT stack uses the same kind of Docker/Cloudflare discipline while keeping secrets, user data, and private strategy infrastructure out of public repos.
