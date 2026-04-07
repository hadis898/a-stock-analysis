# 量化交易策略

## 一、趋势跟踪策略

### 1.1 双均线策略

```python
def ma_cross_strategy(df, fast=5, slow=20):
    """
    双均线交叉策略
    - 金叉(买入): 快速均线上穿慢速均线
    - 死叉(卖出): 快速均线下穿慢速均线
    """
    df = df.copy()
    df[f'MA{fast}'] = df['收盘'].rolling(window=fast).mean()
    df[f'MA{slow}'] = df['收盘'].rolling(window=slow).mean()
    
    df['signal'] = 0
    df.loc[df[f'MA{fast}'] > df[f'MA{slow}'], 'signal'] = 1  # 买入
    df.loc[df[f'MA{fast}'] <= df[f'MA{slow}'], 'signal'] = -1  # 卖出
    
    # 生成交易信号
    df['position'] = df['signal'].diff()
    
    buy_signals = df[df['position'] == 2]
    sell_signals = df[df['position'] == -2]
    
    return df, buy_signals, sell_signals
```

### 1.2 动量策略

```python
def momentum_strategy(df, lookback=20, threshold=0.05):
    """
    动量策略
    - 买入: 过去N日涨幅超过阈值
    - 持有至动量反转
    """
    df = df.copy()
    df['momentum'] = df['收盘'].pct_change(lookback)
    
    df['signal'] = 0
    df.loc[df['momentum'] > threshold, 'signal'] = 1
    df.loc[df['momentum'] < -threshold, 'signal'] = -1
    
    return df
```

### 1.3 MACD策略

```python
def macd_strategy(df, fast=12, slow=26, signal=9):
    """
    MACD策略
    - 买入: MACD从负转正 或 MACD上穿Signal线
    - 卖出: MACD从正转负 或 MACD下穿Signal线
    """
    df = calculate_macd(df, fast, slow, signal)
    
    df['MACD_signal'] = 0
    df['prev_MACD'] = df['MACD'].shift(1)
    df['prev_Signal'] = df['Signal'].shift(1)
    
    # MACD从负转正
    df.loc[(df['prev_MACD'] < 0) & (df['MACD'] > 0), 'MACD_signal'] = 1
    
    # MACD金叉Signal
    df.loc[(df['prev_MACD'] <= df['prev_Signal']) & 
           (df['MACD'] > df['Signal']), 'MACD_signal'] = 1
    
    # MACD从正转负
    df.loc[(df['prev_MACD'] > 0) & (df['MACD'] < 0), 'MACD_signal'] = -1
    
    # MACD死叉Signal
    df.loc[(df['prev_MACD'] >= df['prev_Signal']) & 
           (df['MACD'] < df['Signal']), 'MACD_signal'] = -1
    
    return df
```

## 二、均值回归策略

### 2.1 布林带策略

```python
def bollinger_band_strategy(df, window=20, num_std=2):
    """
    布林带策略
    - 买入: 价格触及下轨
    - 卖出: 价格触及上轨
    """
    df = calculate_bollinger(df, window, num_std)
    
    df['signal'] = 0
    # 价格触及下轨买入
    df.loc[df['收盘'] <= df['BB_down'], 'signal'] = 1
    # 价格触及上轨卖出
    df.loc[df['收盘'] >= df['BB_up'], 'signal'] = -1
    
    return df
```

### 2.2 RSI均值回归策略

```python
def rsi_mean_reversion(df, period=14, oversold=30, overbought=70):
    """
    RSI均值回归策略
    - 买入: RSI < 30 (超卖)
    - 卖出: RSI > 70 (超买)
    """
    df = calculate_rsi(df, period)
    
    df['signal'] = 0
    df.loc[df['RSI'] < oversold, 'signal'] = 1
    df.loc[df['RSI'] > overbought, 'signal'] = -1
    
    return df
```

### 2.3 网格交易策略

```python
def grid_trading_strategy(df, grid_count=10, position_pct=0.1):
    """
    网格交易策略
    - 在价格区间设置网格
    - 每触及网格线进行买卖
    """
    # 计算价格区间
    high_price = df['最高'].max()
    low_price = df['最低'].min()
    price_range = high_price - low_price
    
    # 计算网格间距
    grid_size = price_range / grid_count
    
    # 初始化网格
    grids = [low_price + i * grid_size for i in range(grid_count + 1)]
    
    # 生成交易信号
    signals = []
    position = 0
    
    for i, row in df.iterrows():
        price = row['收盘']
        
        # 计算当前价格所属网格
        grid_level = int((price - low_price) / grid_size)
        grid_level = max(0, min(grid_level, grid_count))
        
        # 买入信号: 价格下跌到更低网格
        if grid_level < len(signals) and position == 0:
            signals.append({'date': row['日期'], 'price': price, 'action': 'buy', 'position': position_pct})
            position = position_pct
        
        # 卖出信号: 价格上升到更高网格
        elif grid_level > len(signals) and position > 0:
            signals.append({'date': row['日期'], 'price': price, 'action': 'sell', 'position': -position_pct})
            position = 0
    
    return signals
```

## 三、选股策略

### 3.1 价值选股

```python
def value_stock_screener(df, criteria):
    """
    价值投资选股
    criteria: dict, 筛选条件
    """
    result = df.copy()
    
    if 'pe_max' in criteria:
        result = result[result['市盈率'] <= criteria['pe_max']]
    
    if 'pe_min' in criteria:
        result = result[result['市盈率'] >= criteria['pe_min']]
    
    if 'pb_max' in criteria:
        result = result[result['市净率'] <= criteria['pb_max']]
    
    if 'roe_min' in criteria:
        result = result[result['ROE'] >= criteria['roe_min']]
    
    if 'dividend_yield_min' in criteria:
        result = result[result['股息率'] >= criteria['dividend_yield_min']]
    
    if 'debt_ratio_max' in criteria:
        result = result[result['资产负债率'] <= criteria['debt_ratio_max']]
    
    return result

# 使用示例
criteria = {
    'pe_max': 20,
    'pb_max': 2,
    'roe_min': 15,
    'dividend_yield_min': 2,
    'debt_ratio_max': 50
}
value_stocks = value_stock_screener(stock_df, criteria)
```

### 3.2 成长选股

```python
def growth_stock_screener(df, criteria):
    """
    成长股选股
    criteria: dict, 筛选条件
    """
    result = df.copy()
    
    if 'revenue_growth_min' in criteria:
        result = result[result['营收增长率'] >= criteria['revenue_growth_min']]
    
    if 'profit_growth_min' in criteria:
        result = result[result['净利润增长率'] >= criteria['profit_growth_min']]
    
    if 'gross_margin_min' in criteria:
        result = result[result['毛利率'] >= criteria['gross_margin_min']]
    
    if 'market_cap_max' in criteria:
        result = result[result['总市值'] <= criteria['market_cap_max']]
    
    return result

# 使用示例
criteria = {
    'revenue_growth_min': 20,
    'profit_growth_min': 25,
    'gross_margin_min': 30,
    'market_cap_max': 500e8  # 500亿以下
}
growth_stocks = growth_stock_screener(stock_df, criteria)
```

### 3.3 技术面选股

```python
def technical_stock_screener(df, criteria):
    """
    技术面选股
    """
    result = df.copy()
    
    # 计算技术指标
    result = calculate_ma(result)
    result = calculate_macd(result)
    result = calculate_rsi(result)
    
    if 'ma_cross' in criteria and criteria['ma_cross'] == True:
        # 均线多头排列
        result = result[
            (result['MA5'] > result['MA20']) & 
            (result['MA20'] > result['MA60'])
        ]
    
    if 'macd_bullish' in criteria and criteria['macd_bullish'] == True:
        # MACD多头
        result = result[result['MACD'] > 0]
    
    if 'rsi_range' in criteria:
        rsi_min, rsi_max = criteria['rsi_range']
        result = result[(result['RSI'] >= rsi_min) & (result['RSI'] <= rsi_max)]
    
    if 'volume_ratio_min' in criteria:
        result['vol_ratio'] = result['成交量'] / result['成交量'].rolling(20).mean()
        result = result[result['vol_ratio'] >= criteria['volume_ratio_min']]
    
    return result
```

## 四、策略回测框架

### 4.1 简单回测引擎

```python
class Backtest:
    def __init__(self, initial_capital=1000000):
        self.initial_capital = initial_capital
        self.cash = initial_capital
        self.position = 0
        self.trades = []
        self.portfolio_value = []
    
    def buy(self, date, price, quantity):
        cost = price * quantity * (1 + 0.0003)  # 手续费
        if self.cash >= cost:
            self.cash -= cost
            self.position += quantity
            self.trades.append({
                'date': date, 'action': 'buy', 
                'price': price, 'quantity': quantity
            })
    
    def sell(self, date, price, quantity):
        if self.position >= quantity:
            revenue = price * quantity * (1 - 0.0003 - 0.001)  # 手续费+印花税
            self.cash += revenue
            self.position -= quantity
            self.trades.append({
                'date': date, 'action': 'sell',
                'price': price, 'quantity': quantity
            })
    
    def run(self, df, strategy_func):
        df = strategy_func(df)
        
        for i, row in df.iterrows():
            signal = row.get('signal', 0)
            
            if signal == 1 and self.position == 0:
                quantity = int(self.cash / row['收盘'] / 100) * 100
                if quantity > 0:
                    self.buy(row['日期'], row['收盘'], quantity)
            
            elif signal == -1 and self.position > 0:
                self.sell(row['日期'], row['收盘'], self.position)
            
            # 计算当前组合价值
            portfolio_value = self.cash + self.position * row['收盘']
            self.portfolio_value.append({
                'date': row['日期'],
                'value': portfolio_value
            })
        
        return self.get_results()
    
    def get_results(self):
        total_return = (self.portfolio_value[-1]['value'] - self.initial_capital) / self.initial_capital
        
        # 计算年化收益率
        num_days = len(self.portfolio_value)
        annual_return = (1 + total_return) ** (250 / num_days) - 1
        
        # 计算最大回撤
        df = pd.DataFrame(self.portfolio_value)
        df['peak'] = df['value'].cummax()
        df['drawdown'] = (df['peak'] - df['value']) / df['peak']
        max_drawdown = df['drawdown'].max()
        
        return {
            'total_return': total_return,
            'annual_return': annual_return,
            'max_drawdown': max_drawdown,
            'num_trades': len(self.trades),
            'final_value': self.portfolio_value[-1]['value']
        }
```

### 4.2 回测示例

```python
# 回测双均线策略
backtest = Backtest(initial_capital=1000000)
results = backtest.run(historical_data, ma_cross_strategy)

print(f"总收益率: {results['total_return']*100:.2f}%")
print(f"年化收益率: {results['annual_return']*100:.2f}%")
print(f"最大回撤: {results['max_drawdown']*100:.2f}%")
print(f"交易次数: {results['num_trades']}")
```

## 五、风险管理

### 5.1 止损策略

```python
def stop_loss_strategy(df, stop_loss_pct=0.05, trailing_stop=False):
    """
    止损策略
    """
    df = df.copy()
    df['stop_loss'] = 0
    df['highest'] = df['收盘'].cummax()
    
    for i in range(1, len(df)):
        if df.iloc[i]['signal'] == 1:
            entry_price = df.iloc[i]['收盘']
            df.iloc[i, df.columns.get_loc('stop_loss')] = entry_price * (1 - stop_loss_pct)
    
    return df
```

### 5.2 仓位管理

```python
def position_sizing(capital, risk_per_trade, stop_loss_pct, entry_price):
    """
    仓位管理
    - 根据风险承受能力确定仓位
    """
    risk_amount = capital * risk_per_trade
    max_loss_per_share = entry_price * stop_loss_pct
    position_size = int(risk_amount / max_loss_per_share / 100) * 100
    return position_size
```