# A股财务分析详解

## 一、获取财务数据

### 1.1 主要财务指标

```python
import akshare as ak

# 获取股票财务指标
def get_financial_indicators(stock_code):
    """获取财务指标"""
    # 盈利能力
    profit_df = ak.stock_financial_analysis_indicator(symbol=stock_code, start_date="20230101")
    
    # 杜邦分析
    dupont_df = ak.stock_zzyz()
    
    return profit_df, dupont_df

# 获取年报数据
annual_df = ak.stock_financial_report_sina_by_year(stock="600519", symbol="年报")
```

### 1.2 财务报表

```python
# 资产负债表
balance_df = ak.stock_zcfz_em(symbol="600519")

# 利润表
profit_df = ak.stock_lrb_em(symbol="600519")

# 现金流量表
cashflow_df = ak.stock_xjll_em(symbol="600519")
```

## 二、关键财务指标计算

### 2.1 估值指标

```python
def calculate_valuation_metrics(df):
    """计算估值指标"""
    # 市盈率 (PE)
    df['PE'] = df['总市值'] / df['净利润']
    
    # 市净率 (PB)
    df['PB'] = df['总市值'] / df['净资产']
    
    # 市销率 (PS)
    df['PS'] = df['总市值'] / df['营业收入']
    
    # PEG (市盈率相对盈利增长比率)
    df['PEG'] = df['PE'] / (df['净利润增长率'] * 100)
    
    return df
```

### 2.2 盈利能力指标

```python
def calculate_profitability_metrics(df):
    """计算盈利能力指标"""
    # 净资产收益率 (ROE)
    df['ROE'] = (df['净利润'] / df['净资产']) * 100
    
    # 资产收益率 (ROA)
    df['ROA'] = (df['净利润'] / df['总资产']) * 100
    
    # 毛利率
    df['Gross_Margin'] = ((df['营业收入'] - df['营业成本']) / df['营业收入']) * 100
    
    # 净利率
    df['Net_Margin'] = (df['净利润'] / df['营业收入']) * 100
    
    return df
```

### 2.3 成长性指标

```python
def calculate_growth_metrics(df):
    """计算成长性指标"""
    # 营收增长率
    df['Revenue_Growth'] = df['营业收入'].pct_change() * 100
    
    # 净利润增长率
    df['Profit_Growth'] = df['净利润'].pct_change() * 100
    
    # 净资产增长率
    df['Equity_Growth'] = df['净资产'].pct_change() * 100
    
    return df
```

### 2.4 偿债能力指标

```python
def calculate_leverage_metrics(df):
    """计算偿债能力指标"""
    # 资产负债率
    df['Debt_Ratio'] = (df['总负债'] / df['总资产']) * 100
    
    # 流动比率
    df['Current_Ratio'] = df['流动资产'] / df['流动负债']
    
    # 速动比率
    df['Quick_Ratio'] = (df['流动资产'] - df['存货']) / df['流动负债']
    
    return df
```

## 三、财务筛选标准

### 3.1 价值投资筛选

| 指标 | 筛选条件 | 说明 |
|------|----------|------|
| PE | < 20 | 低估值 |
| PB | < 2 | 低估值 |
| ROE | > 15% | 高盈利 |
| 净利润增速 | > 10% | 成长性好 |
| 资产负债率 | < 50% | 财务稳健 |

### 3.2 成长股筛选

| 指标 | 筛选条件 | 说明 |
|------|----------|------|
| 营收增速 | > 20% | 高成长 |
| 净利润增速 | > 25% | 高成长 |
| 毛利率 | > 30% | 护城河 |
| 研发投入占比 | > 5% | 创新能力强 |

### 3.3 优质蓝筹筛选

| 指标 | 筛选条件 | 说明 |
|------|----------|------|
| 总市值 | > 500亿 | 大盘股 |
| ROE | > 15% | 稳定盈利 |
| 分红率 | > 30% | 回报股东 |
| 现金流 | 正向 | 经营健康 |

## 四、财务分析方法

### 4.1 杜邦分析

```python
def dupont_analysis(df):
    """杜邦分析"""
    # 净资产收益率 = 销售净利率 × 资产周转率 × 权益乘数
    df['Net_Margin'] = df['净利润'] / df['营业收入']
    df['Asset_Turnover'] = df['营业收入'] / df['总资产']
    df['Equity_Multiplier'] = df['总资产'] / df['净资产']
    df['ROE'] = df['Net_Margin'] * df['Asset_Turnover'] * df['Equity_Multiplier']
    return df
```

### 4.2 趋势分析

```python
def trend_analysis(df, period=4):
    """趋势分析"""
    # 计算同比数据
    for col in ['营业收入', '净利润', '净资产']:
        df[f'{col}_YoY'] = df[col].pct_change(periods=period) * 100
    
    return df
```

### 4.3 同行业对比

```python
def industry_compare(stock_df, industry_avg_df):
    """行业对比"""
    comparison = pd.DataFrame({
        '指标': ['PE', 'PB', 'ROE', '毛利率'],
        '个股': [stock_df['PE'].mean(), stock_df['PB'].mean(), 
                 stock_df['ROE'].mean(), stock_df['毛利率'].mean()],
        '行业平均': [industry_avg_df['PE'].mean(), industry_avg_df['PB'].mean(),
                     industry_avg_df['ROE'].mean(), industry_avg_df['毛利率'].mean()]
    })
    comparison['偏离度'] = ((comparison['个股'] - comparison['行业平均']) / 
                          comparison['行业平均'] * 100).round(2)
    return comparison
```

## 五、财务风险识别

### 5.1 风险信号

- 应收账款大幅增加 → 回款困难
- 存货异常增长 → 滞销风险
- 经营活动现金流为负 → 经营恶化
- 关联交易频繁 → 利益输送嫌疑
- 商誉占比过高 → 减值风险

### 5.2 财务健康度评分

```python
def financial_health_score(df):
    """财务健康度评分 (0-100分)"""
    score = 0
    
    # 盈利能力 (30分)
    if df['ROE'] > 15: score += 30
    elif df['ROE'] > 10: score += 20
    elif df['ROE'] > 5: score += 10
    
    # 偿债能力 (25分)
    if df['资产负债率'] < 50: score += 25
    elif df['资产负债率'] < 70: score += 15
    else: score += 5
    
    # 成长性 (25分)
    if df['净利润增速'] > 20: score += 25
    elif df['净利润增速'] > 10: score += 15
    elif df['净利润增速'] > 0: score += 10
    
    # 现金流 (20分)
    if df['经营现金流'] > 0: score += 20
    else: score += 0
    
    return score
```