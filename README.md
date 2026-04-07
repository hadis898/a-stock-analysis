# A股股票分析技能

用于 Cursor IDE 的 A股股票智能分析工具，提供数据获取、技术分析、K线形态识别、财务分析、量化策略等完整功能。

[English](README_EN.md) | 简体中文

---

## 功能特性

| 模块 | 功能 |
|------|------|
| **数据获取** | 实时行情、历史K线、分时数据、财务报表 |
| **技术分析** | MA、MACD、KDJ、RSI、布林带等技术指标 |
| **形态识别** | 锤子线、吞没形态、启明星、三角整理等 |
| **财务分析** | PE/PB估值、盈利能力、杜邦分析、财务筛选 |
| **量化策略** | 双均线、动量、均值回归、网格交易等 |
| **回测框架** | 完整策略回测、收益统计、风险评估 |
| **数据可视化** | K线图、技术指标图、组合图表 |

---

## 安装

### 前置要求

```bash
# Python 3.8+
python --version

# 安装依赖
pip install akshare mplfinance pandas numpy
```

### 安装技能

**方式一：个人全局使用（推荐）**
```powershell
# 创建技能目录
New-Item -ItemType Directory -Path "$env:USERPROFILE\.cursor\skills\a-stock-analysis" -Force

# 复制文件
Copy-Item -Path ".\a-stock-analysis\*" -Destination "$env:USERPROFILE\.cursor\skills\a-stock-analysis\" -Recurse -Force
```

**方式二：项目内使用**
```powershell
New-Item -ItemType Directory -Path ".\.cursor\skills\a-stock-analysis" -Force
Copy-Item -Path ".\a-stock-analysis\*" -Destination ".\.cursor\skills\a-stock-analysis\" -Recurse -Force
```

---

## 快速开始

### 1. 获取股票数据

```python
import akshare as ak
import pandas as pd

# 获取日K线数据
df = ak.stock_zh_a_hist(
    symbol="600519",  # 贵州茅台
    period="daily",
    start_date="20230101",
    end_date="20240101",
    adjust="qfq"  # 前复权
)

print(df.head())
```

### 2. 技术指标计算

```python
import numpy as np

def calculate_indicators(df):
    # 均线
    for w in [5, 10, 20, 60]:
        df[f'MA{w}'] = df['收盘'].rolling(window=w).mean()

    # MACD
    exp1 = df['收盘'].ewm(span=12, adjust=False).mean()
    exp2 = df['收盘'].ewm(span=26, adjust=False).mean()
    df['MACD'] = exp1 - exp2
    df['Signal'] = df['MACD'].ewm(span=9, adjust=False).mean()

    # KDJ
    low9 = df['最低'].rolling(window=9).min()
    high9 = df['最高'].rolling(window=9).max()
    rsv = (df['收盘'] - low9) / (high9 - low9) * 100
    df['K'] = rsv.ewm(com=2, adjust=False).mean()
    df['D'] = df['K'].ewm(com=2, adjust=False).mean()
    df['J'] = 3 * df['K'] - 2 * df['D']

    # RSI
    delta = df['收盘'].diff()
    gain = delta.where(delta > 0, 0).rolling(window=14).mean()
    loss = (-delta.where(delta < 0, 0)).rolling(window=14).mean()
    df['RSI'] = 100 - (100 / (1 + gain / loss))

    return df

df = calculate_indicators(df)
```

### 3. 绘制K线图

```python
import mplfinance as mpf

def plot_candlestick(df, title="K线图"):
    df_plot = df.set_index('日期')
    df_plot.index = pd.DatetimeIndex(df_plot.index)
    df_plot.columns = ['Open', 'High', 'Low', 'Close', 'Volume']

    mpf.plot(df_plot, type='candle', title=title,
             volume=True, mav=(5, 10, 20), style='charles')

plot_candlestick(df, title="贵州茅台K线图")
```

---

## 技能文件结构

```
a-stock-analysis/
├── SKILL.md           # 主技能文件
├── financial.md       # 财务分析详解
├── patterns.md        # K线形态识别
├── strategies.md      # 量化交易策略
└── examples.md        # 实战示例
```

| 文件 | 说明 |
|------|------|
| `SKILL.md` | 核心指令和快速参考 |
| `financial.md` | 财务指标详解、筛选标准 |
| `patterns.md` | K线形态识别代码和逻辑 |
| `strategies.md` | 量化策略实现和回测框架 |
| `examples.md` | 完整实战案例代码 |

---

## 常用股票代码

| 类型 | 代码示例 | 说明 |
|------|----------|------|
| 上证主板 | `600519` | 贵州茅台 |
| 上证主板 | `600036` | 招商银行 |
| 深证主板 | `000858` | 五粮液 |
| 创业板 | `300750` | 宁德时代 |
| 科创板 | `688981` | 中芯国际 |

---

## 量化策略示例

### 双均线策略

```python
def ma_cross_strategy(df, fast=5, slow=20):
    df['MA_fast'] = df['收盘'].rolling(window=fast).mean()
    df['MA_slow'] = df['收盘'].rolling(window=slow).mean()

    df['signal'] = 0
    df.loc[df['MA_fast'] > df['MA_slow'], 'signal'] = 1
    df.loc[df['MA_fast'] <= df['MA_slow'], 'signal'] = -1
    df['position'] = df['signal'].diff()

    return df

# 金叉买入，死叉卖出
```

### RSI均值回归

```python
def rsi_strategy(df, period=14, oversold=30, overbought=70):
    df = calculate_rsi(df, period)

    df['signal'] = 0
    df.loc[df['RSI'] < oversold, 'signal'] = 1   # 超卖买入
    df.loc[df['RSI'] > overbought, 'signal'] = -1 # 超买卖出

    return df
```

---

## 财务筛选标准

### 价值投资

| 指标 | 筛选条件 | 说明 |
|------|----------|------|
| 市盈率(PE) | < 15 | 低估值 |
| 市净率(PB) | < 2 | 低估值 |
| 净资产收益率(ROE) | > 15% | 高盈利 |
| 资产负债率 | < 50% | 财务稳健 |

### 成长股

| 指标 | 筛选条件 | 说明 |
|------|----------|------|
| 营收增长率 | > 20% | 高成长 |
| 净利润增长率 | > 25% | 高成长 |
| 毛利率 | > 30% | 护城河 |

---

## 注意事项

- **交易时间**: A股交易时间为工作日 9:30-11:30、13:00-15:00
- **数据延迟**: 实时数据可能有15分钟延迟
- **涨跌停**: 主板 ±10%，创业板/科创板 ±20%
- **风险提示**: 投资有风险，分析结果仅供参考

---

## 相关资源

- [AKShare 文档](https://akshare.akfamily.xyz/) - 数据源
- [mplfinance 文档](https://github.com/matplotlib/mplfinance) - K线图绘制
- [Tushare 文档](https://tushare.pro/) - 金融数据接口

---

## 许可证

MIT License
