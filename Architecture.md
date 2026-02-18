# Architecture

## System Diagram

```
                          ┌─────────────────────────────────────────────┐
                          │                  ELVIS CORE                  │
                          └─────────────────────────────────────────────┘
                                              │
            ┌──────────────┬─────────────────┼──────────────────┬──────────────┐
            ▼              ▼                 ▼                  ▼              ▼
    ┌──────────────┐ ┌──────────┐  ┌────────────────┐  ┌────────────┐  ┌──────────────┐
    │  Data Layer  │ │  Models  │  │   Strategies   │  │  Executor  │  │  Monitoring  │
    └──────────────┘ └──────────┘  └────────────────┘  └────────────┘  └──────────────┘
           │                │               │                  │                │
    ┌──────┴──────┐  ┌──────┴───────┐  ┌───┴──────────┐  ┌───┴──────┐  ┌──────┴──────┐
    │ Market Feed │  │ RandomForest │  │ MeanReversion│  │  Paper   │  │  Telegram   │
    │  (CCXT)     │  │ NeuralNet    │  │  Momentum    │  │  Trader  │  │  Dashboard  │
    │  Binance    │  │ Transformer  │  │  Ensemble    │  │  (Sim)   │  │  Grafana    │
    │  (WebSocket)│  │ Ensemble     │  │              │  │          │  │  Prometheus │
    └─────────────┘  └──────────────┘  └──────────────┘  └──────────┘  └─────────────┘
                                                                │
                                              ┌─────────────────┘
                                              ▼
                                     ┌───────────────┐
                                     │  Risk Manager │
                                     │  Kill-Switch  │
                                     │  Position Mgr │
                                     └───────────────┘
                                              │
                                     ┌────────┴────────┐
                                     │    Vault (HSM)  │
                                     │    API Keys     │
                                     │    Secrets      │
                                     └─────────────────┘
```

---

## Component List

### Data Layer
| Component | Purpose |
|-----------|---------|
| `core/data/` | Market data downloading and caching |
| `trading/data/` | Real-time OHLCV and orderbook feeds |
| CCXT integration | Multi-exchange REST API abstraction |
| WebSocket feeds | Low-latency tick data for Binance |

### ML Models (`core/models/`)
| Model | Description |
|-------|-------------|
| `RandomForest` | Tabular feature-based classifier for direction prediction |
| `NeuralNetwork` | LSTM/MLP for time-series pattern recognition |
| `Transformer` | Attention-based model for sequence forecasting |
| `Ensemble` | Weighted vote/meta-learner combining all model signals |

### Strategies (`trading/strategies/`)
| Strategy | Logic |
|----------|-------|
| `MeanReversion` | Trades pullbacks to EMA; uses Bollinger Bands |
| `Momentum` | Trend-following with ADX filter |
| `Ensemble` | Combines all model signals into a single entry/exit decision |

### Execution (`trading/execution/`)
| Component | Description |
|-----------|-------------|
| `PaperTrader` | Simulated order execution (no real funds) |
| `RiskManager` | Position sizing, stop-loss, max drawdown circuit-breaker |
| `KillSwitch` | Hard stop — liquidates all positions and halts on threshold breach |

### Monitoring
| Tool | Role |
|------|------|
| Console Dashboard | Real-time P&L, position, signal table in terminal |
| Telegram Bot | Alerts on entry/exit, drawdown warnings, kill-switch events |
| Prometheus | Metrics scraping (latency, trade count, equity curve) |
| Grafana | Visual dashboards for equity, drawdown, win rate |

### Security
| Component | Purpose |
|-----------|---------|
| HashiCorp Vault | Encrypted secret storage for API keys |
| `.env` isolation | No secrets in codebase |
| Kill-switch | Auto-halt on drawdown > threshold |

---

## Data Flow

```
Market Feed → Feature Engineering → Model Inference → Signal → Strategy → Risk Check → Execution
                                                                               ↓
                                                                         Kill-Switch
                                                                         (if drawdown limit hit)
```
