# openclaw-telegram-bot

Starter PyCharm-friendly project for automating and extending the OpenClaw ↔ Telegram integration. The current layout keeps Python sources under `src/` so PyCharm can treat it as a modern package.

## Layout

```
openclaw-telegram-bot/
├── pyproject.toml
├── README.md
├── src/
│   └── openclaw_telegram_bot/
│       └── __init__.py
└── tests/
    └── __init__.py
```

## Next steps

1. **Interpreter** – In PyCharm, open this folder and point the project interpreter to a new virtual environment (Python 3.11+ recommended).
2. **Dependencies** – Add runtime/test dependencies to `pyproject.toml` (or swap to `requirements.txt` if you prefer).
3. **Code** – Drop your automation modules into `src/openclaw_telegram_bot/`.
4. **Tests** – Create pytest modules under `tests/`.

As we flesh out the automation, we’ll extend the package and tests accordingly.
