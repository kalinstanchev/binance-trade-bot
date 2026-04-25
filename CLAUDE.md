# CLAUDE.md

Guidance for Claude Code working in this repository.

## Overview

Automated cryptocurrency trading bot for Binance. The strategy is to "jump between oscillating coins" through a bridge currency (default `USDT`): when another supported coin's price ratio relative to the currently held coin exceeds a configured threshold, the bot sells through the bridge and buys the new coin, aiming to accumulate more of the original coin over time. Trading runs as a long-lived loop driven by a scheduler with live websocket prices.

## Run the bot

1. Install dependencies: `pip install -r requirements.txt`
2. Configure: `cp .user.cfg.example user.cfg`, then fill in Binance API keys and tweak settings. Optionally `cp config/apprise_example.yml config/apprise.yml` to enable Apprise notifications (Telegram, Discord, Slack, etc.).
3. Edit `supported_coin_list` (one symbol per line, sorted) to choose which coins the bot considers.
4. Run: `python -m binance_trade_bot` (entry: `binance_trade_bot/__main__.py` → `binance_trade_bot/crypto_trading.py`).

Docker alternative: `docker-compose up`. The compose file also exposes a SQLite browser at http://localhost:3000 via `docker-compose up -d sqlitebrowser`.

**Use paper trading when developing.** Set `enable_paper_trading=True` in `user.cfg` so trades hit a virtual wallet rather than a real Binance account.

## Auxiliary scripts

- Backtest: `python backtest.py` (uses `binance_trade_bot/backtest.py`).
- Database warmup (preload historical klines): `python database_warmup.py` — supports `-d data/warmup.db` and `-c 'ADA BTC ETH LTC'`.
- Standalone API/UI server: `gunicorn binance_trade_bot.api_server:app -k eventlet -w 1 --threads 1 -b 0.0.0.0:5123`.

## Tests

There is **no automated test suite**. Validate changes via:

- The backtesting framework (`binance_trade_bot/backtest.py`) for strategy-level changes.
- Paper-trading mode (`enable_paper_trading=True`) for end-to-end behavior against the live Binance API without real funds.

If you add behavior, exercise it through one of these and describe what you did.

## Lint & format

Pre-commit drives all formatting and linting.

```bash
pip install pre-commit
pre-commit install                # one-time, installs git hooks
pre-commit run --all-files        # run everything
pylint --rcfile=.pylintrc binance_trade_bot/   # pylint directly
```

Configured tools (`.pre-commit-config.yaml`):

- **Black** (line length 120)
- **isort** (profile=black, line length 120)
- **pyupgrade**
- **pylint** with `.pylintrc` — `fail_under=10.0`, so the gate is strict
- Custom hook `.pre-commit-hooks/sort-coins-file.py` keeps `supported_coin_list` sorted

Run `pre-commit run --all-files` before declaring work done.

## Configuration

- File: `user.cfg` (INI), section `[binance_user_config]`.
- Environment variables override file values (e.g. `API_KEY`, `API_SECRET_KEY`, `BRIDGE_SYMBOL`, `SUPPORTED_COIN_LIST`, `STRATEGY`).
- Strategies: `default`, `multiple_coins`, `ratio_adjust`, `db_reset` — selected via `strategy=` in `user.cfg`.
- Threshold tuning: `use_margin=true` + `scout_margin` (preferred) or `scout_multiplier`.
- Order tuning: `buy_order_type` / `sell_order_type` (`limit` or `market`), `buy_timeout` / `sell_timeout` minutes, `buy_max_price_change` / `sell_max_price_change` tolerance.
- Notifications: `config/apprise.yml` (template at `config/apprise_example.yml`).

Never commit `user.cfg` or live API keys. The example template is `.user.cfg.example`.

## Architecture / where to look

- **Entry & loop** — `binance_trade_bot/crypto_trading.py`: wires up config, database, Binance manager, logger, strategy, then schedules `scout`, `update_values`, and history-pruning jobs via `SafeScheduler`.
- **Strategies** — `binance_trade_bot/strategies/`. Each subclasses `binance_trade_bot.auto_trader.AutoTrader` and overrides `scout()`. Add new strategies as a module here and reference by name in `user.cfg`.
- **Trading core** — `binance_trade_bot/auto_trader.py`: `scout`, `jump_to_best_coin`, `transaction_through_bridge`.
- **Binance integration** — `binance_trade_bot/binance_api_manager.py` (REST + paper-trading) and `binance_trade_bot/binance_stream_manager.py` (websockets via `unicorn-binance-websocket-api`).
- **Persistence** — `binance_trade_bot/database.py` + `binance_trade_bot/models/` (SQLAlchemy 1.4). DB file: `data/crypto_trading.db`. **No Alembic** — schema is created on first run via `db.create_database()`; schema changes need manual handling for existing users.
- **Config loader** — `binance_trade_bot/config.py` (validates strategy + order types).
- **Web UI / API** — `binance_trade_bot/api_server.py` (Flask + Flask-SocketIO; live updates pushed from `database.py`).
- **Scheduling** — `binance_trade_bot/scheduler.py`: `SafeScheduler` swallows job exceptions and logs them so the loop survives transient errors.
- **Logging** — `binance_trade_bot/logger.py`: writes `logs/crypto_trading.log` and forwards to Apprise.

### Models

In `binance_trade_bot/models/`: `Coin`, `Pair`, `CoinValue`, `CurrentCoin`, `ScoutHistory`, `Trade`. `Trade` is a state machine: `STARTING` → `ORDERED` → `COMPLETE`.

## Conventions & gotchas

- Python 3.7+ (Docker pins 3.8). Match existing style — Black 120 cols, isort with black profile.
- Real trading uses real money. Default to `enable_paper_trading=True` for any in-process verification.
- The websocket stream is set up once at startup and is shared — don't open ad-hoc Binance clients in new code paths; reuse the existing manager.
- `SafeScheduler` swallows job exceptions: surface failures via the logger rather than relying on the process to crash.
- Pre-commit's pylint gate is strict (`fail_under=10.0`). Run `pre-commit run --all-files` before finishing.
- Do not commit `user.cfg`, `config/apprise.yml`, anything under `data/`, or anything under `logs/`.
