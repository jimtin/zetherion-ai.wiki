# Configuration Reference

This page mirrors [`docs/technical/configuration.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/technical/configuration.md).

## Precedence

Runtime setting resolution order:

1. PostgreSQL runtime overrides (`settings` table)
2. Environment variables (`.env`, container env)
3. Code defaults (`src/zetherion_ai/config.py`)

`get_dynamic(namespace, key, default)` lookup order:

1. DB override (`namespace`, `key`)
2. Env key `<namespace>_<key>`
3. Env key `<key>`
4. Provided default

## Required Variables

| Variable | Description |
|----------|-------------|
| `DISCORD_TOKEN` | Discord bot token |
| `GEMINI_API_KEY` | Gemini API key |
| `ENCRYPTION_PASSPHRASE` | Encryption master passphrase |

## Key Runtime Variables

| Variable | Default |
|----------|---------|
| `ROUTER_BACKEND` | `gemini` |
| `SKILLS_SERVICE_URL` | `http://zetherion-ai-skills:8080` |
| `INFERENCE_BROKER_ENABLED` | `true` |
| `QUEUE_ENABLED` | `true` |
| `SECURITY_TIER2_ENABLED` | `true` |
| `SECURITY_BLOCK_THRESHOLD` | `0.6` |
| `SECURITY_FLAG_THRESHOLD` | `0.3` |
| `API_PORT` | `8443` |

## Runtime Settings Commands

Admin commands for dynamic settings:

- `/config_list`
- `/config_set`
- `/config_reset`

`/config_set` infers `bool`, `int`, `float`, `json`, then `string`.

## Source of Truth

- Full reference: [`docs/technical/configuration.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/technical/configuration.md)
- Architecture context: [`docs/technical/architecture.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/technical/architecture.md)
