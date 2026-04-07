# A股分析实战示例

## 一、快速获取股票数据

### 示例1: 获取贵州茅台历史K线

```python
import akshare as ak
import pandas as pd
import mplfinance as mpf

# 获取日K线数据
stock_code = "600519"
df = ak.stock_zh_a_hist(
    symbol=stock_code, 
    period="daily", 
    start_date="20230101", 
    end_date="20240101",
    adjust="qfq"  # 前复权
)

print(f"数据形状: {df.shape}")
print(df.head())
```

### 示例2: 批量获取多只股票

```python
def get_multiple_stocks(codes, start_date, end_date):
    """批量获取多只股票数据"""
    all_data = {}
    
    for code in codes:
        try:
            df = ak.stock_zh_a_hist(
                symbol=code,
                period="daily",
                start_date=start_date,
                end_date=end_date,
                adjust="qfq"
            )
            all_data[code] = df
            print(f"✓ {code} 获取成功")
        except Exception as e:
            print(f"✗ {code} 获取失败: {e}")
    
    return all_data

# 使用
stocks = get_multiple_stocks(
    codes=["600519", "000858", "300750"],
    start_date="20230101",
    end_date="20240101"
)
```

## 二、技术分析实战

### 示例3: 完整技术指标分析

```python
def technical_analysis(df):
    """完整技术分析"""
    result = df.copy()
    
    # 均线系统
    for period in [5, 10, 20, 60, 120, 250]:
        result[f'MA{period}'] = result['收盘'].rolling(window=period).mean()
    
    # MACD
    exp1 = result['收盘'].ewm(span=12, adjust=False).mean()
    exp2 = result['收盘'].ewm(span=26, adjust=False).mean()
    result['MACD'] = exp1 - exp2
    result['Signal'] = result['MACD'].ewm(span=9, adjust=False).mean()
    result['Histogram'] = result['MACD'] - result['Signal']
    
    # KDJ
    low9 = result['最低'].rolling(window=9).min()
    high9 = result['最高'].rolling(window=9).max()
    rsv = (result['收盘'] - low9) / (high9 - low9) * 100
    result['K'] = rsv.ewm(com=2, adjust=False).mean()
    result['D'] = result['K'].ewm(com=2, adjust=False).mean()
    result['J'] = 3 * result['K'] - 2 * result['D']
    
    # RSI
    delta = result['收盘'].diff()
    gain = delta.where(delta > 0, 0).rolling(window=14).mean()
    loss = (-delta.where(delta < 0, 0)).rolling(window=14).mean()
    rs = gain / loss
    result['RSI'] = 100 - (100 / (1 + rs))
    
    # 布林带
    result['MA20'] = result['收盘'].rolling(window=20).mean()
    result['BB_std'] = result['收盘'].rolling(window=20).std()
    result['BB_upper'] = result['MA20'] + 2 * result['BB_std']
    result['BB_lower'] = result['MA20'] - 2 * result['BB_std']
    
    return result

# 使用
df_analyzed = technical_analysis(df)
print(df_analyzed[['日期', '收盘', 'MA5', 'MA20', 'MACD', 'RSI', 'K', 'D']].tail())
```

### 示例4: 绘制K线图

```python
def plot_stock_chart(df, title="股票K线图", save_path=None):
    """绘制K线图"""
    df_plot = df.set_index('日期')
    df_plot.index = pd.DatetimeIndex(df_plot.index)
    df_plot.columns = ['Open', 'High', 'Low', 'Close', 'Volume']
    
    # 添加均线
    mav = (5, 10, 20)
    
    # 自定义样式
    mc = mpf.make_marketcolors(
        up='red', down='green',
        edge='inherit',
        wick='inherit',
        volume='in'
    )
    style = mpf.make_mpf_style(
        marketcolors=mc,
        gridstyle='-',
        gridcolor='#e0e0e0'
    )
    
    fig, axes = mpf.plot(
        df_plot,
        type='candle',
        title=title,
        style=style,
        volume=True,
        mav=mav,
        figsize=(14, 8),
        returnfig=True
    )
    
    if save_path:
        fig.savefig(save_path)
    
    return fig

# 使用
plot_stock_chart(df, title="贵州茅台K线图", save_path="kline.png")
```

## 三、财务分析实战

### 示例5: 财务筛选

```python
import akshare as ak

def screen_value_stocks():
    """筛选低估价值股"""
    # 获取实时行情
    df = ak.stock_zh_a_spot_em()
    
    # 基本筛选条件
    filters = {
        '市盈率(动态)': {'min': 0, 'max': 15},  # 低PE
        '市净率': {'min': 0, 'max': 2},          # 低PB
        '总市值': {'min': 100e8, 'max': 500e8}  # 100-500亿
    }
    
    result = df.copy()
    
    for col, rule in filters.items():
        if col in result.columns:
            result = result[
                (result[col] >= rule['min']) & 
                (result[col] <= rule['max'])
            ]
    
    # 排序
    result = result.sort_values('市盈率(动态)')
    
    return result[['代码', '名称', '最新价', '涨跌幅', '市盈率(动态)', '市净率', '总市值']]

# 使用
value_stocks = screen_value_stocks()
print(value_stocks.head(20))
```

### 示例6: 成长股筛选

```python
def screen_growth_stocks():
    """筛选高成长股票"""
    df = ak.stock_zh_a_spot_em()
    
    # 成长股条件
    filters = {
        '换手率': {'min': 3},                    # 活跃度高
        'PE': {'min': 0, 'max': 50},            # 估值不能太高
    }
    
    result = df.copy()
    
    for col, rule in filters.items():
        if col in result.columns:
            if 'min' in rule:
                result = result[result[col] >= rule['min']]
            if 'max' in rule:
                result = result[result[col] <= rule['max']]
    
    # 按涨幅排序
    result = result.sort_values('涨跌幅', ascending=False)
    
    return result[['代码', '名称', '最新价', '涨跌幅', '换手率', 'PE']].head(20)

# 使用
growth_stocks = screen_growth_stocks()
print(growth_stocks)
```

## 四、量化策略实战

### 示例7: 均线金叉策略

```python
def ma_cross_backtest(df, fast=5, slow=20, initial_capital=100000):
    """均线金叉回测"""
    df = df.copy()
    df['MA_fast'] = df['收盘'].rolling(window=fast).mean()
    df['MA_slow'] = df['收盘'].rolling(window=slow).mean()
    
    # 生成信号
    df['signal'] = 0
    df.loc[df['MA_fast'] > df['MA_slow'], 'signal'] = 1
    df.loc[df['MA_fast'] <= df['MA_slow'], 'signal'] = -1
    df['position'] = df['signal'].diff()
    
    # 回测
    cash = initial_capital
    position = 0
    trades = []
    
    for i, row in df.iterrows():
        # 买入
        if row['position'] == 2 and cash > 0:
            shares = int(cash / row['收盘'] / 100) * 100
            if shares > 0:
                cash -= shares * row['收盘']
                position += shares
                trades.append({'date': row['日期'], 'type': 'buy', 'price': row['收盘'], 'shares': shares})
        
        # 卖出
        elif row['position'] == -2 and position > 0:
            cash += position * row['收盘']
            trades.append({'date': row['日期'], 'type': 'sell', 'price': row['收盘'], 'shares': position})
            position = 0
    
    # 计算收益
    final_value = cash + position * df.iloc[-1]['收盘']
    total_return = (final_value - initial_capital) / initial_capital * 100
    
    return {
        'final_value': final_value,
        'total_return': f"{total_return:.2f}%",
        'num_trades': len(trades),
        'trades': trades
    }

# 使用
result = ma_cross_backtest(df, fast=5, slow=20)
print(f"最终资金: {result['final_value']:.2f}")
print(f"总收益率: {result['total_return']}")
print(f"交易次数: {result['num_trades']}")
```

## 五、数据导出

### 示例8: 导出分析结果

```python
def export_analysis(df, filename="stock_analysis.xlsx"):
    """导出分析结果到Excel"""
    with pd.ExcelWriter(filename, engine='openpyxl') as writer:
        # K线数据
        df.to_excel(writer, sheet_name='K线数据', index=False)
        
        # 技术指标
        df_analyzed = technical_analysis(df)
        df_analyzed.to_excel(writer, sheet_name='技术指标', index=False)
        
        # 统计摘要
        summary = {
            '指标': ['最新价', '涨跌幅', '成交量', '成交额', '换手率'],
            '数值': [
                f"{df['收盘'].iloc[-1]:.2f}",
                f"{((df['收盘'].iloc[-1] - df['收盘'].iloc[-2]) / df['收盘'].iloc[-2] * 100):.2f}%",
                f"{df['成交量'].iloc[-1]:.0f}",
                f"{df['成交额'].iloc[-1]:.2f}",
                f"{(df['成交量'].iloc[-1] / df['成交量'].mean() * 100):.2f}%"
            ]
        }
        pd.DataFrame(summary).to_excel(writer, sheet_name='统计摘要', index=False)
    
    print(f"✓ 已导出到 {filename}")

# 使用
export_analysis(df, "贵州茅台分析.xlsx")
```

## 六、实时监控模板

### 示例9: 股票监控脚本

```python
import time
import akshare as ak

def monitor_stock(symbol, interval=60):
    """实时监控股票"""
    print(f"开始监控 {symbol}，间隔 {interval} 秒")
    print("-" * 50)
    
    while True:
        try:
            df = ak.stock_zh_a_spot()
            stock = df[df['代码'] == symbol].iloc[0]
            
            print(f"\n时间: {time.strftime('%Y-%m-%d %H:%M:%S')}")
            print(f"名称: {stock['名称']}")
            print(f"最新价: {stock['最新价']}")
            print(f"涨跌幅: {stock['涨跌幅']}%")
            print(f"涨跌额: {stock['涨跌额']}")
            print(f"成交量: {stock['成交量']}")
            print(f"成交额: {stock['成交额']}")
            print("-" * 50)
            
            time.sleep(interval)
            
        except KeyboardInterrupt:
            print("\n监控已停止")
            break
        except Exception as e:
            print(f"获取数据失败: {e}")
            time.sleep(interval)

# 使用 (监控茅台)
# monitor_stock("600519", interval=60)
```

## 七、常见问题处理

### 问题1: 数据获取失败

```python
def get_stock_data_safe(symbol, retries=3):
    """安全获取股票数据"""
    for i in range(retries):
        try:
            df = ak.stock_zh_a_hist(symbol=symbol, period="daily", adjust="qfq")
            return df
        except Exception as e:
            print(f"第 {i+1} 次尝试失败: {e}")
            time.sleep(2)
    return None
```

### 问题2: 停牌日期处理

```python
def handle_suspended_days(df):
    """处理停牌日期"""
    # 移除连续交易日相同的记录
    df = df[df['成交量'] > 0].reset_index(drop=True)
    return df
```