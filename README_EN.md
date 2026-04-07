# A-Stock Analysis Skill

A comprehensive A-share (China) stock analysis toolkit for Cursor IDE, featuring data acquisition, technical analysis, candlestick pattern recognition, financial analysis, and quantitative strategies.

[English](README.md) | [简体中文](README_ZH.md)

---

## Features

| Module | Description |
|--------|-------------|
| **Data Acquisition** | Real-time quotes, historical K-line, intraday data, financial statements |
| **Technical Analysis** | MA, MACD, KDJ, RSI, Bollinger Bands indicators |
| **Pattern Recognition** | Hammer, Engulfing, Morning Star, Triangle patterns |
| **Financial Analysis** | PE/PB valuation, profitability, DuPont analysis, screening |
| **Quantitative Strategies** | MA Cross, Momentum, Mean Reversion, Grid Trading |
| **Backtesting** | Complete strategy backtesting, performance metrics, risk assessment |
| **Visualization** | Candlestick charts, technical indicator charts |

---

## Installation

### Prerequisites

```bash
# Python 3.8+
python --version

# Install dependencies
pip install akshare mplfinance pandas numpy
```

### Install Skill

**Option 1: Global (Recommended)**
```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\.cursor\skills\a-stock-analysis" -Force
Copy-Item -Path ".\a-stock-analysis\*" -Destination "$env:USERPROFILE\.cursor\skills\a-stock-analysis\" -Recurse -Force
```

**Option 2: Project-level**
```powershell
New-Item -ItemType Directory -Path ".\.cursor\skills\a-stock-analysis" -Force
Copy-Item -Path ".\a-stock-analysis\*" -Destination ".\.cursor\skills\a-stock-analysis\" -Recurse -Force
```

---

## Quick Start

### 1. Get Stock Data

```python
import akshare as ak

df = ak.stock_zh_a_hist(
    symbol="600519",  # Kweichow Moutai
    period="daily",
    start_date="20230101",
    end_date="20240101",
    adjust="qfq"
)
```

### 2. Calculate Indicators

```python
def calculate_macd(df, fast=12, slow=26, signal=9):
    exp1 = df['收盘'].ewm(span=fast, adjust=False).mean()
    exp2 = df['收盘'].ewm(span=slow, adjust=False).mean()
    df['MACD'] = exp1 - exp2
    df['Signal'] = df['MACD'].ewm(span=signal, adjust=False).mean()
    return df
```

### 3. Plot Candlestick

```python
import mplfinance as mpf

df_plot = df.set_index('日期')
df_plot.columns = ['Open', 'High', 'Low', 'Close', 'Volume']

mpf.plot(df_plot, type='candle', volume=True, mav=(5, 10, 20))
```

---

## File Structure

```
a-stock-analysis/
├── SKILL.md           # Main skill file
├── financial.md       # Financial analysis details
├── patterns.md        # Candlestick pattern recognition
├── strategies.md      # Quantitative trading strategies
└── examples.md       # Practical examples
```

---

## Common Stock Codes

| Type | Code | Company |
|------|------|---------|
| Shanghai | `600519` | Kweichow Moutai |
| Shanghai | `600036` | China Merchants Bank |
| Shenzhen | `000858` | Wuliangye Yibin |
| ChiNext | `300750` | CATL |
| STAR | `688981` | SMIC |

---

## License

MIT License
