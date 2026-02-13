# CI/CD Guide

This page mirrors [`docs/development/ci-cd.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/development/ci-cd.md).

## Quality Gates

### 1) Pre-commit

Runs via `.pre-commit-config.yaml`:

- Ruff lint/format
- File hygiene checks
- Bandit
- Gitleaks
- Hadolint
- Mypy

### 2) Local Push/Merge Gates

Two local paths are maintained:

- Lightweight git hook: `.git-hooks/pre-push`
- Full production-parity script: `scripts/pre-push-tests.sh`

Run full gate:

```bash
bash scripts/pre-push-tests.sh
```

This script runs static analysis, unit tests with coverage gate, type/dependency checks,
integration tests, Docker rebuild/start, Docker E2E, and Discord E2E.

### 3) GitHub Actions

Pipeline source: `.github/workflows/ci.yml`.

Typical jobs include linting, type-checking, security scans, dependency audit,
license checks, test matrix, and Docker build/security outputs.

## Setup Commands

```bash
# Install hooks
./scripts/setup-git-hooks.sh

# Manual fallback
pip install pre-commit
pre-commit install --hook-type pre-commit --hook-type pre-push
ln -sf ../../.git-hooks/pre-push .git/hooks/pre-push
```

## Coverage Policy

- Enforced by pytest: `--cov-fail-under=90`
- Unit tests must keep total coverage at or above 90%

## Source of Truth

- Full CI/CD doc: [`docs/development/ci-cd.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/development/ci-cd.md)
- Test execution details: [`docs/development/testing.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/development/testing.md)
