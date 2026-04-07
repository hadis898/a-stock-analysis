# K线形态识别

## 一、K线基础

### 1.1 单根K线含义

| K线类型 | 特征 | 多空含义 |
|---------|------|----------|
| 大阳线 | 实体大于5%，上下影线短 | 强势买入 |
| 大阴线 | 实体大于5%，上下影线短 | 强势卖出 |
| 小阳线 | 实体较小 | 谨慎看多 |
| 小阴线 | 实体较小 | 谨慎看空 |
| 十字星 | 开盘=收盘，上下影线长 | 变盘信号 |
| T字线 | 开盘=收盘，最低价下影线 | 底部信号 |
| 倒T线 | 开盘=收盘，最高价上影线 | 顶部信号 |

## 二、常见反转形态

### 2.1 锤子线 / 上吊线

```python
def identify_hammer(df, threshold=0.6):
    """识别锤子线和上吊线"""
    results = []
    
    for i in range(1, len(df)):
        body = abs(df.iloc[i]['收盘'] - df.iloc[i]['开盘'])
        upper_shadow = df.iloc[i]['最高'] - max(df.iloc[i]['收盘'], df.iloc[i]['开盘'])
        lower_shadow = min(df.iloc[i]['收盘'], df.iloc[i]['开盘']) - df.iloc[i]['最低']
        
        # 下影线至少是实体的2倍
        if lower_shadow >= body * 2:
            # 上影线小于下影线的1/3
            if upper_shadow < lower_shadow / 3:
                # 实体在价格区间的上部60%以上
                if (max(df.iloc[i]['收盘'], df.iloc[i]['开盘']) - df.iloc[i]['最低']) / \
                   (df.iloc[i]['最高'] - df.iloc[i]['最低']) > threshold:
                    results.append({
                        'index': i,
                        'date': df.iloc[i]['日期'],
                        'type': '锤子线' if i > 20 and df.iloc[i]['收盘'] > df.iloc[i-1]['收盘'] else '上吊线',
                        'strength': lower_shadow / body
                    })
    
    return pd.DataFrame(results)
```

### 2.2 吞没形态

```python
def identify_engulfing(df):
    """识别吞没形态"""
    results = []
    
    for i in range(1, len(df) - 1):
        prev = df.iloc[i - 1]
        curr = df.iloc[i]
        
        # 前一根K线实体较小
        prev_body = abs(prev['收盘'] - prev['开盘'])
        prev_range = prev['最高'] - prev['最低']
        
        if prev_body < prev_range * 0.5:
            # 当前K线实体完全吞没前一根
            curr_body = abs(curr['收盘'] - curr['开盘'])
            
            # 阳线吞没阴线 (看涨吞没)
            if prev['收盘'] < prev['开盘'] and curr['收盘'] > curr['开盘']:
                if curr['开盘'] < prev['开盘'] and curr['收盘'] > prev['收盘']:
                    results.append({
                        'index': i,
                        'date': curr['日期'],
                        'type': '看涨吞没',
                        'color': 'green'
                    })
            
            # 阴线吞没阳线 (看跌吞没)
            elif prev['收盘'] > prev['开盘'] and curr['收盘'] < curr['开盘']:
                if curr['开盘'] > prev['开盘'] and curr['收盘'] < prev['收盘']:
                    results.append({
                        'index': i,
                        'date': curr['日期'],
                        'type': '看跌吞没',
                        'color': 'red'
                    })
    
    return pd.DataFrame(results)
```

### 2.3 启明星 / 黄昏星

```python
def identify_morning_star(df, threshold=0.3):
    """识别启明星形态"""
    results = []
    
    for i in range(2, len(df)):
        first = df.iloc[i - 2]
        second = df.iloc[i - 1]
        third = df.iloc[i]
        
        # 第一根：大阴线
        first_bearish = first['收盘'] < first['开盘']
        first_body = abs(first['收盘'] - first['开盘'])
        
        # 第二根：小实体（星线）
        second_body = abs(second['收盘'] - second['开盘'])
        second_range = second['最高'] - second['最低']
        
        # 第三根：大阳线
        third_bullish = third['收盘'] > third['开盘']
        third_body = abs(third['收盘'] - third['开盘'])
        
        # 验证形态条件
        if (first_bearish and 
            second_body < second_range * threshold and
            second['收盘'] < first['收盘'] and
            third_bullish and
            third['收盘'] > (first['开盘'] + first['收盘']) / 2):
            results.append({
                'index': i,
                'date': third['日期'],
                'type': '启明星',
                'reliability': 'high'
            })
    
    return pd.DataFrame(results)
```

## 三、持续形态

### 3.1 三角整理

```python
def identify_triangle(df, lookback=50):
    """识别三角形整理形态"""
    recent = df.tail(lookback).copy()
    
    # 找到最高点和最低点
    highs = recent['最高'].values
    lows = recent['最低'].values
    
    # 收敛三角: 高点降低，低点抬高
    high_slope = np.polyfit(range(len(highs)), highs, 1)[0]
    low_slope = np.polyfit(range(len(lows)), lows, 1)[0]
    
    if high_slope < 0 and low_slope > 0:
        return '收敛三角(中性)'
    elif high_slope < 0:
        return '下降三角(偏空)'
    elif low_slope > 0:
        return '上升三角(偏多)'
    else:
        return '无明显形态'
```

### 3.2 旗形整理

```python
def identify_flag(df, pole_threshold=0.05, flag_threshold=0.02):
    """识别旗形整理"""
    results = []
    
    for i in range(20, len(df)):
        segment = df.iloc[i-20:i].copy()
        
        # 计算波动幅度
        range_pct = (segment['最高'].max() - segment['最低'].min()) / segment['最低'].min()
        
        # 旗杆: 短期大幅上涨或下跌 (>5%)
        if range_pct > pole_threshold:
            flag_start = segment['最高'].idxmax() if segment['收盘'].iloc[-1] > segment['收盘'].iloc[0] else segment['最低'].idxmin()
            flag_segment = segment.loc[flag_start:]
            
            # 旗面: 窄幅震荡 (<2%)
            flag_range = (flag_segment['最高'].max() - flag_segment['最低'].min()) / flag_segment['最低'].min()
            
            if flag_range < flag_threshold:
                direction = '上涨旗形' if segment['收盘'].iloc[0] < segment['收盘'].iloc[-1] else '下跌旗形'
                results.append({
                    'index': i,
                    'date': df.iloc[i]['日期'],
                    'type': direction,
                    'strength': range_pct
                })
    
    return pd.DataFrame(results)
```

## 四、技术指标形态

### 4.1 MACD背离

```python
def identify_macd_divergence(df, window=20):
    """识别MACD背离"""
    df = calculate_macd(df)
    results = []
    
    for i in range(window, len(df) - 1):
        # 检查最近window根K线
        segment = df.iloc[i-window:i+1].copy()
        
        # 顶背离: 价格创新高，MACD未创新高
        if segment['收盘'].max() == df.iloc[i]['收盘']:
            if df.iloc[i]['MACD'] < segment['MACD'].max():
                results.append({
                    'index': i,
                    'date': df.iloc[i]['日期'],
                    'type': '顶背离',
                    'signal': 'sell'
                })
        
        # 底背离: 价格创新低，MACD未创新低
        if segment['收盘'].min() == df.iloc[i]['收盘']:
            if df.iloc[i]['MACD'] > segment['MACD'].min():
                results.append({
                    'index': i,
                    'date': df.iloc[i]['日期'],
                    'type': '底背离',
                    'signal': 'buy'
                })
    
    return pd.DataFrame(results)
```

### 4.2 KDJ金叉死叉

```python
def identify_kdj_cross(df):
    """识别KDJ金叉死叉"""
    df = calculate_kdj(df)
    results = []
    
    for i in range(1, len(df)):
        prev = df.iloc[i - 1]
        curr = df.iloc[i]
        
        # 金叉: K线从下向上穿过D线
        if prev['K'] <= prev['D'] and curr['K'] > curr['D']:
            results.append({
                'index': i,
                'date': curr['日期'],
                'type': '金叉',
                'K': curr['K'],
                'D': curr['D'],
                'signal': 'buy'
            })
        
        # 死叉: K线从上向下穿过D线
        elif prev['K'] >= prev['D'] and curr['K'] < curr['D']:
            results.append({
                'index': i,
                'date': curr['日期'],
                'type': '死叉',
                'K': curr['K'],
                'D': curr['D'],
                'signal': 'sell'
            })
    
    return pd.DataFrame(results)
```

## 五、形态识别综合评分

```python
def pattern_confidence_score(df, index, pattern_type):
    """计算形态可信度评分"""
    score = 50  # 基础分
    
    # 基于成交量确认
    vol_avg = df.iloc[index-20:index]['成交量'].mean()
    vol_current = df.iloc[index]['成交量']
    if vol_current > vol_avg * 1.5:
        score += 20
    elif vol_current > vol_avg:
        score += 10
    
    # 基于趋势确认
    ma5 = df.iloc[index-5:index]['收盘'].mean()
    ma20 = df.iloc[index-20:index]['收盘'].mean()
    if pattern_type in ['看涨吞没', '启明星', '锤子线']:
        if ma5 > ma20:
            score += 15
    elif pattern_type in ['看跌吞没', '黄昏星', '上吊线']:
        if ma5 < ma20:
            score += 15
    
    # 基于技术指标确认
    if 'RSI' in df.columns:
        rsi = df.iloc[index]['RSI']
        if pattern_type in ['看涨吞没', '启明星'] and rsi < 30:
            score += 15
        elif pattern_type in ['看跌吞没', '黄昏星'] and rsi > 70:
            score += 15
    
    return min(score, 100)
```