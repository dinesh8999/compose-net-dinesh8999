# Campus Events: Compose Network Starter

The Campus Events API and PostgreSQL run together with Docker Compose. The stack starts, but the app cannot read any events.

Your job is to find out why, fix it, and remove a database port that should not be open on your laptop.

## What you need

- Docker Desktop with Compose v2 (`docker compose version`)
- Git, Bash and curl. On Windows, use Git Bash or WSL.

## Set up

```bash
cp .env.example .env
mkdir -p secrets
printf 'DUMMY_PRACTICE_ONLY\n' > secrets/db_password.txt
docker compose -p campus-net up -d --build
```

Follow the lesson for the three tasks. Use a dummy password only. Never run `docker compose down -v` or `docker system prune`.

## Files to read

| File | What it shows |
| --- | --- |
| `compose.yaml` | The two services and how they connect |
| `src/config.js` | How the app reads `DB_HOST` and `DB_PORT` |
