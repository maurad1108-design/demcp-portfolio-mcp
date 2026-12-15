# demcp-portfolio-mcp

Serveur MCP d'agrégation portefeuille crypto + signaux de stratégie (DCA, swap, alertes).

## Outils exposés

| Outil | Description |
|-------|-------------|
| `get_portfolio_overview()` | Vue d'ensemble : prix, RSI, PnL, poids par token |
| `get_strategy_signals(dca_threshold_rsi, swap_threshold_pnl)` | Signaux DCA (RSI < seuil), swap (PnL < seuil), alertes surachat (RSI > 70) |
| `get_portfolio_news(limit)` | News récentes sur les tokens du portefeuille |
| `get_onchain_summary()` | Soldes on-chain (BTC, EVM, Solana, Cosmos) |
| `health()` | État des connexions aux autres MCP |

## Variables d'environnement

- `HOURLY_PRICES_URL` : URL du MCP hourly-prices
- `ONCHAIN_URL` : URL du MCP onchain
- `CRYPTO_NEWS_URL` : URL du MCP crypto-news
- `PORTFOLIO_JSON` : portefeuille au format `{"BTC": {"amount": 0.5, "avg_price": 50000}, ...}`

## Déploiement Render

Même patron que les autres demcp-* : Docker, région Frankfort, instance gratuite.
