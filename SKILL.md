---
name: a-stock-analysis
description: >
  A股股票分析技能。提供股票数据获取、技术指标计算、基本面分析、选股策略、行情监控等服务。当用户询问A股股票、分析股票走势、计算技术指标、筛选股票或进行投资分析时使用。
---

# A股股票分析

## 核心能力

1. **数据获取**: 通过 Tushare、AKShare、BaoStock 等接口获取A股实时和历史数据
2. **技术分析**: 计算MA、MACD、KDJ、RSI、布林带等技术指标
3. **基本面分析**: 分析财务数据、估值指标、盈利能力等
4. **选股策略**: 实现基于条件的股票筛选和策略回测
5. **数据可视化**: 生成K线图、技术指标图等可视化图表

## 常用股票代码格式

- 上证股票: `600519` (贵州茅台)
- 深证股票: `000858` (五粮液)
- 创业板: `300750` (宁德时代)
- 科创板: `688981` (中芯国际)

## 数据获取示例

```python
import akshare as ak
import pandas as pd

# 获取实时行情
df = ak.stock_zh_a_spot_em()

# 获取历史K线
df = ak.stock_zh_a_hist(symbol="600519", period="daily", start_date="20230101", end_date="20240101")

# 获取分时数据
df = ak.stock_zh_a_minute(symbol="600519", period="5", adjust="qfq")

# 获取财务数据
df = ak.stock_financial_analysis_indicator(symbol="600519")
```

## 技术指标计算

```python
import numpy as np

def calculate_ma(df, windows=[5, 10, 20, 60]):
    """计算移动平均线"""
    for w in windows:
        df[f'MA{w}'] = df['收盘'].rolling(window=w).mean()
    return df

def calculate_macd(df, fast=12, slow=26, signal=9):
    """计算MACD指标"""
    exp1 = df['收盘'].ewm(span=fast, adjust=False).mean()
    exp2 = df['收盘'].ewm(span=slow, adjust=False).mean()
    df['MACD'] = exp1 - exp2
    df['Signal'] = df['MACD'].ewm(span=signal, adjust=False).mean()
    df['Histogram'] = df['MACD'] - df['Signal']
    return df

def calculate_kdj(df, n=9, m1=3, m2=3):
    """计算KDJ指标"""
    low_list = df['最低'].rolling(window=n, center=False).min()
    high_list = df['最高'].rolling(window=n, center=False).max()
    rsv = (df['收盘'] - low_list) / (high_list - low_list) * 100
    df['K'] = rsv.ewm(com=m1-1, adjust=False).mean()
    df['D'] = df['K'].ewm(com=m2-1, adjust=False).mean()
    df['J'] = 3 * df['K'] - 2 * df['D']
    return df

def calculate_rsi(df, period=14):
    """计算RSI指标"""
    delta = df['收盘'].diff()
    gain = (delta.where(delta > 0, 0)).rolling(window=period).mean()
    loss = (-delta.where(delta < 0, 0)).rolling(window=period).mean()
    rs = gain / loss
    df['RSI'] = 100 - (100 / (1 + rs))
    return df

def calculate_bollinger(df, window=20, num_std=2):
    """计算布林带"""
    df['MA20'] = df['收盘'].rolling(window=window).mean()
    df['BB_up'] = df['MA20'] + num_std * df['收盘'].rolling(window=window).std()
    df['BB_down'] = df['MA20'] - num_std * df['收盘'].rolling(window=window).std()
    return df
```

## K线图绘制

```python
import mplfinance as mpf

def plot_candlestick(df, title="K线图"):
    """绘制K线图"""
    df_plot = df.set_index('日期')
    df_plot.index = pd.DatetimeIndex(df_plot.index)
    df_plot.columns = ['Open', 'High', 'Low', 'Close', 'Volume']
    
    mpf.plot(df_plot, type='candle', title=title, style='charles',
             volume=True, mav=(5, 10, 20))
```

## 选股策略示例

```python
def stock_filter_by_conditions(df, conditions):
    """
    基础选股过滤
    conditions: dict，包含筛选条件如 {'pe': '<20', 'pb': '<3', 'roe': '>10'}
    """
    result = df.copy()
    
    if 'pe' in conditions:
        if '<' in conditions['pe']:
            threshold = float(conditions['pe'].replace('<', ''))
            result = result[result['市盈率'] < threshold]
        elif '>' in conditions['pe']:
            threshold = float(conditions['pe'].replace('>', ''))
            result = result[result['市盈率'] > threshold]
    
    return result

# 筛选低估值股票
low_pe_stocks = stock_filter_by_conditions(df, {'pe': '<15', 'roe': '>10'})
```

## 财务指标解读

| 指标 | 说明 | 优质值参考 |
|------|------|------------|
| 市盈率(PE) | 股价/每股收益 | <15 为低估 |
| 市净率(PB) | 股价/每股净资产 | <2 为低估 |
| 净资产收益率(ROE) | 净利润/净资产 | >15% 为优质 |
| 毛利率 | 毛利/营业收入 | >30% 为优质 |
| 净利润率 | 净利润/营业收入 | >15% 为优质 |
| 资产负债率 | 总负债/总资产 | <50% 较稳健 |

## 数据保存与导出

```python
# 保存为CSV
df.to_csv('stock_data.csv', index=False, encoding='utf-8-sig')

# 保存为Excel
df.to_excel('stock_data.xlsx', index=False)

# 保存为JSON
df.to_json('stock_data.json', force_ascii=False, orient='records')
```

## 注意事项

1. **交易时间**: A股交易时间为工作日 9:30-11:30、13:00-15:00
2. **数据延迟**: 实时数据可能有15分钟延迟
3. **停牌处理**: 停牌股票无交易数据，需特殊处理
4. **涨跌停**: 主板涨跌停10%，创业板/科创板20%
5. **风险提示**: 投资有风险，分析结果仅供参考

## 更多信息

- 获取详细财务指标，参见 [financial.md](financial.md)
- 获取K线形态识别，参见 [patterns.md](patterns.md)
- 获取量化策略示例，参见 [strategies.md](strategies.md)
- 获取实战代码示例，参见 [examples.md](examples.md)
- GitHub 项目文档，参见 [README.md](README.md)
