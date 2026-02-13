# Auto-Update

## Overview

Zetherion AI updates from GitHub Releases and performs blue/green hot swaps for:

- `skills` (`zetherion-ai-skills-blue/green`)
- `api` (`zetherion-ai-api-blue/green`)

The bot remains single-active and reconnects gracefully.

## Rollout Sequence

1. Fetch tags and checkout target release tag
2. Build inactive color from source
3. Health-check inactive services
4. Flip Traefik route file (`config/traefik/dynamic/updater-routes.yml`)
5. Validate routed health
6. Restart bot
7. Stop old color

## Failure Policy

On failed rollout:

- Auto-rollback to previous SHA
- Route back to last healthy color
- Pause future auto-rollouts

Use `/update/unpause` (or `resume updates`) to resume.

## Common Issues

### 401/403 from updater

- Secret mismatch between skills and updater.
- Use shared secret file via `UPDATER_SECRET_PATH`.

### 423 Locked

- Updater is paused after failed rollout.
- Inspect `/status`, resolve root cause, then unpause.

### Update checks not finding releases

- Verify `AUTO_UPDATE_REPO`
- Configure `GITHUB_TOKEN` to avoid API rate limits
