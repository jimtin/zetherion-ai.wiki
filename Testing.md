# Testing Guide

This page mirrors [`docs/development/testing.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/development/testing.md).

## Test Pyramid

1. Unit tests (`tests/unit/`, `tests/test_*.py`)
2. Integration tests (`tests/integration/`, marker: `integration`)
3. Discord E2E (`tests/integration/test_discord_e2e.py`, marker: `discord_e2e`)

The repository enforces a coverage gate of `>=90%` via pytest addopts.

## Recommended Commands

```bash
# Production-parity validation (recommended before merge)
bash scripts/pre-push-tests.sh

# Unit tests only
pytest tests/ -m "not integration and not discord_e2e" -q

# Integration tests only
pytest tests/integration/ -m integration -q --no-cov

# Discord E2E only
pytest tests/integration/test_discord_e2e.py -m discord_e2e -v -s --no-cov
```

## What `scripts/pre-push-tests.sh` Covers

1. Static checks (`ruff`, `bandit`, `gitleaks`, `hadolint`, license checks)
2. Unit tests + coverage gate, `mypy`, and `pip-audit`
3. In-process integration test suite
4. Docker environment build/rebuild with `docker-compose.test.yml`
5. Docker E2E suites and Discord E2E suite

## Markers

- `integration`: service-level and end-to-end integration tests
- `discord_e2e`: tests that hit real Discord API
- `slow`: long-running tests

## Environment Notes

- Docker must be running for integration and E2E suites.
- Discord E2E needs test bot credentials (see `scripts/run-discord-e2e-tests.sh`).
- `ALLOW_BOT_MESSAGES=true` is required for bot-to-bot Discord E2E scenarios.

## Troubleshooting

```bash
# Inspect docker test services
docker compose -f docker-compose.test.yml -p zetherion-ai-test ps

# View logs
docker compose -f docker-compose.test.yml -p zetherion-ai-test logs --tail=200

# Clean slate
docker compose -f docker-compose.test.yml -p zetherion-ai-test down -v
```

## Source of Truth

- Full guide: [`docs/development/testing.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/development/testing.md)
- CI details: [`docs/development/ci-cd.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/development/ci-cd.md)
