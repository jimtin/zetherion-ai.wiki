# Zetherion AI Wiki

This wiki mirrors the project documentation in `docs/`.

Primary docs index:
- [`docs/index.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/index.md)

## Quick Facts

- 6-service Docker architecture (`bot`, `skills`, `postgres`, `qdrant`, `ollama`, `ollama-router`)
- 3,000+ tests across unit, integration, Docker E2E, and Discord E2E
- Coverage gate enforced at `>=90%` (`--cov-fail-under=90`)
- Runtime settings via PostgreSQL + env cascade (`/config_list`, `/config_set`, `/config_reset`)

## Wiki Navigation

### User Docs

- [Commands](Commands)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
- [Profiles](Profiles)
- [Skills](Skills)

### Technical Docs

- [Architecture](Architecture)
- [Configuration](Configuration)
- [Docker Architecture](Docker-Architecture)
- [Security](Security)
- [Cost Tracking](Cost-Tracking)

### Development Docs

- [Development](Development)
- [Testing](Testing)
- [CI/CD](CI-CD)
- [Contributing](Contributing)
- [GitHub Secrets](GitHub-Secrets)

## Canonical Docs Mapping

- Testing details: [`docs/development/testing.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/development/testing.md)
- CI/CD and quality gates: [`docs/development/ci-cd.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/development/ci-cd.md)
- Command reference: [`docs/user/commands.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/user/commands.md)
- Configuration reference: [`docs/technical/configuration.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/technical/configuration.md)
- Architecture: [`docs/technical/architecture.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/technical/architecture.md)
