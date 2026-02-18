# Paper Trading

> ⚠️ All ELVIS trading is conducted in **paper mode** (simulated) only. No real funds are used or risked.

## Sprint 1 Results

| Metric | Value | Notes |
|--------|-------|-------|
| Sharpe Ratio | **0.69** | Annualized, BTC/USDT 1H |
| Max Drawdown | **0.009%** | Over full backtest period |
| Win Rate | **70%** | Trades with positive P&L |
| Mode | Paper trading | Binance testnet |
| Period | Sprint 1 run | ~2 weeks of live paper data |

### Interpretation

- **Sharpe 0.69**: Positive risk-adjusted return but below the typical 1.0 threshold for "good" live strategies. Acceptable for a first sprint.
- **Max Drawdown 0.009%**: Very low — reflects conservative position sizing in the current configuration.
- **Win Rate 70%**: High win rate. Important to verify this is not due to extremely small wins vs. large rare losses (check Profit Factor separately).

---

## How to Run Paper Trading

### 1. Prerequisites

```bash
# Install Python dependencies
pip install -r requirements.txt

# Ensure Vault is running and API keys are set
export VAULT_ADDR='http://127.0.0.1:8200'
export VAULT_TOKEN=<your-token>

# Or set via .env (never commit .env)
cp .env.example .env
# Fill in BINANCE_TESTNET_API_KEY and BINANCE_TESTNET_SECRET
```

### 2. Start Paper Trading

```bash
# Run in paper trading mode (default)
python main.py --mode paper

# With specific strategy
python main.py --mode paper --strategy ensemble

# With Telegram alerts enabled
python main.py --mode paper --telegram
```

### 3. Monitor Results

```bash
# Console dashboard (real-time)
python main.py --mode paper --dashboard

# View logs
tail -f logs/trading.log

# Grafana (if running)
open http://localhost:3000
```

### 4. Run Backtest

```bash
# Backtest on historical data
python main.py --mode backtest --start 2024-01-01 --end 2024-12-31 --strategy ensemble

# Output: logs/backtest_results.json + equity curve plot
```

---

## Configuration

Key paper trading parameters in `config/config.yaml` (or `.env`):

```yaml
trading:
  mode: paper                    # paper | live (live not recommended)
  symbol: BTC/USDT
  timeframe: 1h
  paper_initial_balance: 10000   # USDT equivalent for paper trading

risk:
  max_position_size: 0.10        # Max 10% of portfolio per trade
  max_drawdown_pct: 0.05         # Kill-switch triggers at 5% drawdown
  stop_loss_pct: 0.02            # 2% stop-loss per trade
```

---

## Known Limitations

- Results are from a short paper-trading window — not statistically significant for live deployment
- No slippage or fee simulation in current version (underestimates real costs)
- Model overfitting risk: backtest results may not generalize
- **Do not deploy live** without extensive out-of-sample validation
