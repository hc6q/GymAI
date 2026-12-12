# GymAI

Self-hosted workout journal for planning weekly routines, logging sets and tracking training history. Includes an optional AI assistant powered by Groq.

Built with FastAPI, SQLite and vanilla JavaScript.

[![License: MIT](https://img.shields.io/badge/license-MIT-8fd6a3)](LICENSE) [![Tests](https://github.com/hc6q/GymAI/actions/workflows/tests.yml/badge.svg)](https://github.com/hc6q/GymAI/actions/workflows/tests.yml)

## Features

- Weekly training plans and rest days.
- Exercise library and custom exercises.
- Set-by-set logging, weights, repetitions and notes.
- Training history and progression charts.
- Optional AI assistant with context preview and response caching.
- Single-user authentication and JSON backup support.
- Responsive interface without a frontend build step.

Training data is stored locally. Groq receives training context only when you explicitly request an AI response.

## Quick start

Requires Docker and Docker Compose.

```bash
git clone https://github.com/hc6q/GymAI.git
cd GymAI
cp .env.example .env
python3 -c 'import secrets; print(secrets.token_urlsafe(48))' # copy to SECRET_KEY in .env
nano .env
mkdir -p data
sudo chown -R 10001:10001 data
docker compose up -d --build
```

Open **http://YOUR_SERVER_IP:8085**. Run `docker compose logs -f gymai` if startup fails. On older installations, `docker-compose` may replace `docker compose`.

## Configuration

Edit `.env` before starting the container:

| Variable | Purpose |
| --- | --- |
| `GROQ_API_KEY` | Optional Groq key. AI requests require it. Never commit your `.env`. |
| `GROQ_MODEL` | Default: `openai/gpt-oss-120b`. Change it if the model is unavailable to your account. |
| `GROQ_MAX_TOKENS` | Token limit for **Normal** responses. Default: `400`. |
| `APP_USERNAME`, `APP_PASSWORD` | Optional login; set both to enable it. |
| `SECRET_KEY` | Random secret for signed login cookies. Required when login is enabled. |
| `DATABASE_PATH` | Default: `/app/data/gym.db`. |

Port `8085` on your host maps to `8000` in the container. Change the left side of `8085:8000` in `docker-compose.yml` if needed. The bind-mounted `./data` folder survives container recreation.

**Public access:** Enable login and put the app behind HTTPS before exposing it to the internet. Plain HTTP does not protect login credentials in transit. If both login variables are empty, anyone who can reach the app can change its data. Limit network access accordingly.

## AI assistant

Configure a Groq API key to enable the assistant. Select a weekly routine, day or exercise history, review the context and submit a question. You can choose the response length and request a fresh answer instead of using the cache.

The assistant is optional and is not a substitute for professional medical advice.

## Backups

**Export data** downloads a JSON backup of exercises, schedules, and workout history. **Import backup** replaces those records after confirmation; it does not include Groq keys or AI usage logs.

For a consistent, complete SQLite backup while the service is running:

```bash
docker compose exec gymai python -c 'import sqlite3; c=sqlite3.connect("/app/data/gym.db"); b=sqlite3.connect("/app/data/gym-backup.db"); c.backup(b); b.close(); c.close()'
cp data/gym-backup.db ~/gym-backup.db
```

Restore with the service stopped:

```bash
docker compose down
cp ~/gym-backup.db data/gym.db
sudo chown 10001:10001 data/gym.db
docker compose up -d
```

Keep `.env` separately. You can also copy the entire `data/` folder while the service is stopped.

## Update

```bash
git pull
docker compose up -d --build
```

Back up `data/` before updating.

## Notes

GymAI is designed for a single user. Unfinished training sessions are kept in browser memory until saved.

## License

[MIT](LICENSE).
