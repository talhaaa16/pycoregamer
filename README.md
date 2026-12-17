# PyCoreGamer

> **Status: early development (0.0.x).** The framework is being built and
> its API is not available yet. Do not use it in production.

PyCoreGamer is a modular, reusable Python backend framework for games.
It gives game developers ready-made backend modules, so they don't have
to rebuild the same foundations for every game. It works with game
clients built in Unity, Godot, Unreal or any engine that speaks HTTP.

> Build once, configure per game, and reuse across multiple games.

## Planned modules (v1.0)

| Module | What it provides |
|--------|------------------|
| **Core** | App lifecycle, configuration, module registry, migrations, idempotency, rate limiting, health checks |
| **Authentication** | Guest/device login, email or username + password, passwordless email, Google, Discord, Steam, custom tokens, account linking, roles, bans |
| **Players** | Profiles, stats, XP/levels, achievements, cloud save |
| **Economy** | Item catalogue, inventory, multi-currency wallet, audit ledger |
| **Matches** | Match lifecycle, validated results, match history |
| **Leaderboard** | Rankings, seasons, top-N and around-me queries |

These modules are planned after 1.0:

-   more login providers (Apple, Microsoft, Facebook, Epic, Google Play
    Games, Game Center);
-   real-time (WebSockets);
-   analytics;
-   remote config;
-   AI integration.

A Unity C# client SDK is planned alongside the framework.

## Design goals

-   **Modular:** enable only the modules your game needs.
-   **Embeddable:** create a standalone FastAPI app, or mount into your
    existing one.
-   **Game-independent:** your game keeps its own rules, content and
    custom modules.
-   **Safe by default:** server-side validation, rate limiting,
    idempotent and concurrency-safe economy operations.
-   **Self-hosted:** you own the code, the data and the infrastructure.

Stack: Python 3.12+, FastAPI, Pydantic, SQLAlchemy 2 (async),
PostgreSQL, Alembic, optional Redis.

## Installation

``` bash
pip install pycoregamer
```

The current release only contains the package skeleton. Functionality
arrives from version 0.1.0 onward.

## Links

-   GitHub: <https://github.com/talhaaa16/pycoregamer>
-   PyPI: <https://pypi.org/project/pycoregamer/>
