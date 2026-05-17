# worker profile

Single Software Factory worker profile distribution.

Install from a local checkout for testing:

```bash
hermes profile install /path/to/software-factory-profiles/profiles/worker --name worker --yes
```

Install after publication:

```bash
hermes profile install https://github.com/jack-michaud/software-factory-worker-profile.git --name worker
```

Update after publication:

```bash
hermes profile update worker --yes
```

## Included workflow

This profile includes `software-factory-kanban-workflow`, `kanban-worker`, `remote-sprite-development`, and `hermes-agent` skills. Use the Kanban workflow skill for durable task creation, retry/escalation behavior, reminder propagation, shortcut/tech-debt handling, and structured completion evidence.

Public/private boundary: credentials, runtime state, logs, memories, sessions, Kanban DB/workspaces, sprite credentials, SSH keys, OAuth tokens, API keys, private Obsidian notes, and user-owned `.env` files are not included.
