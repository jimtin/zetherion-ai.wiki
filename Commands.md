# Command Reference

This page mirrors [`docs/user/commands.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/user/commands.md).

## Core Slash Commands

| Command | Purpose |
|---------|---------|
| `/ask` | Ask a question or request help |
| `/remember` | Store memory for future context |
| `/search` | Semantic memory search |
| `/ping` | Bot health/latency check |
| `/channels` | Show channels visible to the bot |

## Admin Slash Commands (RBAC: admin/owner)

| Command | Purpose |
|---------|---------|
| `/allow` | Add user to allowlist and assign role |
| `/deny` | Remove user from allowlist |
| `/role` | Change user role |
| `/allowlist` | List allowed users (optional role filter) |
| `/audit` | Show recent audit log entries |
| `/config_list` | List runtime DB-backed settings overrides |
| `/config_set` | Set runtime setting with type inference |
| `/config_reset` | Remove runtime override and fall back to env/default |

`/config_set` type inference:

- boolean: `true`, `false`, `yes`, `no`
- integer: `42`, `-7`
- float: `0.6`, `1e-3`
- json: `{"k":"v"}`, `[1,2,3]`
- string fallback

## Natural Language Intents

Works in DM and via mention in server channels.

- Q&A and general assistant prompts
- Memory store/recall/search
- Gmail actions (status, unread, digest, search)
- GitHub actions (issues, PRs, workflows, autonomy)
- Tasks and profile management

## Security and Limits

- Allowlist/RBAC enforced before processing
- Per-user rate limits applied
- Prompt-injection security pipeline runs on message content

## Source of Truth

- Full command guide: [`docs/user/commands.md`](https://github.com/jimtin/zetherion-ai/blob/main/docs/user/commands.md)
