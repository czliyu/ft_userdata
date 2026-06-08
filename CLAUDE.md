# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Overview

This is a **Freqtrade** user data repository - a free and open source crypto trading bot written in Python. This repository contains user strategies, configuration, and data for the bot.

The main freqtrade codebase runs via Docker (from `freqtradeorg/freqtrade:stable` image), this repo contains only user customizations (`user_data/` directory).

## Commands

All commands use docker-compose:

### Start the bot
```bash
docker compose up -d
```

### View logs
```bash
docker compose logs -f freqtrade
```

### Stop the bot
```bash
docker compose down
```

### Restart the bot after configuration/strategy changes
```bash
docker compose restart
```

### Run backtesting (replace `YourStrategy` with your strategy name)
```bash
docker compose run --rm freqtrade backtesting --config user_data/config.json --strategy YourStrategy --timerange 20230101-20240101
```

### Run hyperopt
```bash
docker compose run --rm freqtrade hyperopt --config user_data/config.json --strategy YourStrategy --hyperopt-loss SharpeHyperOptLoss --epochs 500
```

### List available strategies
```bash
docker compose run --rm freqtrade list-strategies --config user_data/config.json
```

### Test pairlist configuration
```bash
docker compose run --rm freqtrade test-pairlist --config user_data/config.json
```

### Download historical data
```bash
docker compose run --rm freqtrade download-data --config user_data/config.json --timerange 20200101-
```

### Create a new strategy
```bash
docker compose run --rm freqtrade new-strategy --strategy MyNewStrategy
```

### Show backtest results
```bash
docker compose run --rm freqtrade backtesting-show
```

## Code Architecture

### Directory Structure
```
ft_userdata/
├── docker-compose.yml          # Docker composition configuration
├── user_data/
│   ├── config.json             # Main bot configuration
│   ├── strategies/             # Trading strategies (.py files)
│   ├── hyperopts/              # Custom hyperopt loss functions
│   ├── freqaimodels/           # FreqAI models
│   ├── data/                   # Downloaded OHLCV data (exchange-specific)
│   ├── backtest_results/       # Backtesting result exports
│   ├── hyperopt_results/       # Hyperopt result exports
│   ├── logs/                   # Bot logs
│   ├── plot/                   # Generated profit plots
│   ├── notebooks/              # Jupyter notebooks for analysis
│   └── tradesv3.sqlite         # SQLite database for trade persistence
```

### Strategy Structure

All strategies inherit from `freqtrade.strategy.IStrategy` and must implement:

1. **Required Attributes**:
   - `INTERFACE_VERSION` = 3 (current version)
   - `minimal_roi` - Return on Investment targets by time in trade
   - `stoploss` - Maximum loss percentage (negative number)
   - `timeframe` - Candle timeframe (e.g., "5m", "1h", "4h")
   - `can_short` - Enable/disable short trading (futures mode)

2. **Required Methods**:
   - `populate_indicators(dataframe, metadata)` - Add technical indicators to the OHLCV dataframe
   - `populate_entry_trend(dataframe, metadata)` - Set `enter_long` / `enter_short` entry signals
   - `populate_exit_trend(dataframe, metadata)` - Set `exit_long` / `exit_short` exit signals

3. **Optional Methods**:
   - `informative_pairs()` - Define additional informative timeframes/pairs
   - Custom entry/exit logic can be implemented using the full strategy API

### Hyperopt Parameters

Parameters can be optimized via hyperopt using these parameter types:
- `IntParameter` - Integer range
- `DecimalParameter` - Decimal range
- `RealParameter` - Real number range
- `CategoricalParameter` - Discrete categories
- `BooleanParameter` - True/False

Parameters must be tagged with `optimize=True` to be included in hyperopt.

## Configuration

- **Current mode**: Futures trading, isolated margin, Binance exchange
- **Stake currency**: USDT
- **Max open trades**: 3
- **Dry run**: Enabled by default (`dry_run: true`)
- **API server**: Enabled on `localhost:8080` with authentication
- **Telegram**: Enabled for bot control
- **Pairlist**: Uses `VolumePairList` with top 20 assets by volume

## Key Conventions for Development

1. **Strategies** go in `user_data/strategies/<StrategyName>.py`
   - Class name must match filename (PascalCase)
   - Use `populate_indicators` to compute TA indicators once per candle
   - Entry/exit signals are set in `enter_long`/`exit_long` columns (1 = signal)

2. **Technical Analysis** uses TA-Lib via `talib.abstract` or `qtpylib` helpers

3. **Always restart** the container after changing strategy or configuration:
   ```bash
docker compose restart
   ```

4. **Always backtest** and hyperopt a strategy before live trading

## External Documentation

- Official docs: https://www.freqtrade.io
- GitHub: https://github.com/freqtrade/freqtrade