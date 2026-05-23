# High-Frequency Market Liquidity Pipeline
### Project Scope: Intraday Microstructure Analysis across 5.7M+ High-Velocity Order Book Records


## 📊 Market Microstructure Analytical Findings

The cross-asset liquidity pipeline successfully aggregated **5,713,244 high-frequency order book records** across 11 digital assets. Sorting by the percentage cost of liquidity reveals clear structural insights into market friction:


| Asset Ticker | Total Market Ticks Logged | Average Ask Price (USD) | Average Bid Price (USD) | Absolute Bid-Ask Spread | Cost of Liquidity Friction (%) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **XLM** | 524,070 | $0.1106 | $0.1105 | $0.0001 | **0.09195%** (Highest Friction) |
| **MKR** | 523,606 | $2,136.5413 | $2,135.5389 | $1.0024 | 0.05118% |
| **AVAX** | 511,505 | $30.7638 | $30.7538 | $0.0100 | 0.03884% |
| **BNB** | 521,888 | $451.0601 | $450.9600 | $0.1001 | 0.02559% |
| **ADA** | 519,149 | $0.4528 | $0.4527 | $0.0001 | 0.02370% |
| **TRX** | 520,940 | $0.1219 | $0.1219 | $0.0000 | 0.02243% |
| **LTC** | 521,205 | $73.5478 | $73.5378 | $0.0100 | 0.01387% |
| **SOL** | 509,671 | $122.9081 | $122.8981 | $0.0101 | 0.01084% |
| **DOGE** | 513,880 | $0.1135 | $0.1135 | $0.0000 | 0.00978% |
| **ETH** | 504,717 | $2,772.8134 | $2,772.8027 | $0.0107 | 0.00041% |
| **BTC** | 507,675 | $54,746.0262 | $54,746.0014 | $0.0248 | **0.00005%** (Most Liquid) |

### 🔍 Production Risk Insights for Interview Context
1. **The Inefficiency Curve:** Low-priced retail altcoins like **XLM** present the highest relative transaction friction (0.09195%), despite an absolute cash spread of just a fraction of a cent. 
2. **Institutional Grade Liquidity:** **BTC** demonstrates elite liquidity depth. Even with a wide nominal spread of $0.0248, its relative cost of execution friction approaches zero (0.00005%), making it the safest asset for high-frequency algorithmic trade routing without triggering massive slippage.
