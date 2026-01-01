# Trader Performance vs Market Sentiment Analysis

A comprehensive analysis exploring the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance using historical trading data from Hyperliquid.

## 📋 Overview

This project analyzes how different market sentiment regimes affect trader behavior, performance metrics, and risk management strategies. By combining historical trading data with market sentiment indicators, we uncover hidden patterns and generate actionable insights for smarter trading strategies.

## 📊 Dataset Information

### Trading Data (`historical_data_final.csv`)
- **Columns**: `account`, `symbol`, `execution price`, `size`, `side`, `time`, `start position`, `event`, `closedPnL`, `leverage`, etc.
- **Source**: Hyperliquid historical trading records
- **Time Range**: Timestamps in milliseconds
- **Key Metrics**: PnL, position sizes, leverage usage, trading sides

### Market Sentiment Data (`fear_greed_indexs.csv`)
- **Columns**: `Date`, `Fear_Greed_Index`, `Classification`
- **Source**: Fear & Greed Index historical data
- **Classifications**: `extreme fear`, `fear`, `neutral`, `greed`, `extreme greed`
- **Index Range**: 0-100 (0 = Extreme Fear, 100 = Extreme Greed)

## 🔍 Analysis Components

### 1. Data Exploration & Quality Assessment
- **Data Structure Analysis**: Complete examination of available columns and data types
- **Missing Value Assessment**: Identification and handling of incomplete records
- **Coverage Analysis**: Percentage of trades with corresponding sentiment data
- **Statistical Summaries**: Descriptive statistics for all key metrics

### 2. Sentiment Distribution Analysis
- **Sentiment Classification Distribution**: Frequency of each market sentiment regime
- **Timeline Analysis**: Sentiment changes over time
- **Fear & Greed Index Distribution**: Statistical properties of the sentiment index
- **Date Range Alignment**: Ensuring proper temporal coverage between datasets

### 3. Performance Metrics by Sentiment
- **Average PnL Analysis**: Profit/loss performance across sentiment regimes
- **Win Rate Calculation**: Success rates by market condition
- **Leverage Usage Patterns**: How traders adjust leverage based on sentiment
- **Position Size Analysis**: Trading volume variations by sentiment

### 4. Risk & Volatility Analysis
- **PnL Volatility**: Standard deviation of returns by sentiment
- **Leverage Statistics**: Mean, maximum, and distribution analysis
- **Trade Frequency**: Activity levels across different market conditions
- **Risk-Adjusted Returns**: Sharpe ratio calculations for each sentiment regime

### 5. Advanced Pattern Discovery
- **Account-Level Performance**: Top performing accounts by sentiment
- **Trading Side Analysis**: Buy vs sell effectiveness by market condition
- **Symbol Performance**: Which assets perform best in different sentiments
- **Correlation Analysis**: Relationships between Fear & Greed Index and trading metrics
- **Hourly Trading Patterns**: Time-based performance variations

## 📈 Key Insights & Findings

### Performance Patterns
- **Best Performing Sentiment**: Identification of most profitable market conditions
- **Worst Performing Sentiment**: Recognition of challenging market environments
- **Performance Gap**: Quantitative difference between best and worst regimes
- **Risk-Adjusted Rankings**: Sentiment regimes with optimal risk/reward profiles

### Risk Management Insights
- **Leverage Optimization**: Optimal leverage levels by sentiment regime
- **Position Sizing Strategies**: Recommended position adjustments based on market conditions
- **Volatility Patterns**: How market sentiment affects return volatility
- **Drawdown Analysis**: Risk exposure during different sentiment phases

### Trading Behavior Patterns
- **Account Consistency**: Which traders perform well across all sentiment regimes
- **Symbol Selection**: Assets that thrive in specific market conditions
- **Timing Optimization**: Best trading hours by sentiment category
- **Side Bias**: Effectiveness of long vs short positions by market sentiment

## 🎯 Strategic Recommendations

### 1. Sentiment-Based Position Sizing
- **Increase Position Size**: During high-probability sentiment regimes with favorable risk/reward
- **Decrease Position Size**: During low-probability or high-volatility periods
- **Maintain Current Size**: For neutral sentiment periods with balanced characteristics

### 2. Dynamic Leverage Adjustment
- **Higher Leverage**: When risk-adjusted returns justify increased exposure
- **Lower Leverage**: During periods of high volatility or poor performance
- **Leverage Optimization**: Finding the sweet spot for each sentiment regime

### 3. Timing Optimization
- **Best Trading Hours**: Identification of optimal time windows by sentiment
- **Worst Trading Hours**: Periods to avoid or reduce activity
- **Session-Based Strategies**: Adapting approaches to different market sessions

## 📊 Visualization Components

### Performance Charts
- **Bar Charts**: Average metrics by sentiment classification
- **Line Charts**: Timeline analysis and hourly patterns
- **Heatmaps**: Correlation matrices and cross-tabulations
- **Distribution Plots**: Statistical properties visualization

### Risk Analysis Charts
- **Volatility Comparisons**: Standard deviation across sentiment regimes
- **Leverage Ranges**: Mean and maximum leverage by market condition
- **Trade Frequency**: Activity level visualizations
- **Position Size Analysis**: Volume distribution by sentiment

## 🔧 Technical Implementation

### Data Processing
- **Time Zone Handling**: Proper conversion of timestamps
- **Data Cleaning**: Missing value handling and outlier detection
- **Merging Strategy**: Left join ensuring trade data preservation
- **Categorization**: Sentiment grouping for analysis (fear-based, greed-based, neutral)

### Statistical Methods
- **Descriptive Statistics**: Mean, median, standard deviation calculations
- **Risk-Adjusted Metrics**: Sharpe ratio and volatility analysis
- **Correlation Analysis**: Pearson correlation coefficients
- **Cross-Tabulation**: Multi-dimensional analysis

## 📈 Business Impact

### Trading Strategy Enhancement
- **Improved Entry/Exit Timing**: Sentiment-driven decision making
- **Risk Management**: Dynamic position sizing based on market conditions
- **Performance Optimization**: Focusing on high-probability setups
- **Drawdown Reduction**: Avoiding poor-performing sentiment regimes

### Portfolio Management
- **Asset Allocation**: Symbol selection based on sentiment performance
- **Risk Budgeting**: Appropriate leverage usage by market condition
- **Diversification Strategy**: Understanding correlation patterns
- **Performance Attribution**: Identifying sources of returns and losses

## 🚀 Next Steps & Extensions

### Immediate Actions
1. **Real-Time Integration**: Implement live sentiment data feeds
2. **Strategy Backtesting**: Validate recommendations with historical data
3. **Risk Management System**: Build automated sentiment-based controls
4. **Dashboard Development**: Create real-time monitoring tools

### Advanced Analysis
1. **Machine Learning Models**: Predictive modeling using sentiment features
2. **Sector Analysis**: Industry-specific sentiment impacts
3. **Macro Correlations**: Broader market factor relationships
4. **Behavioral Analysis**: Trader psychology during different sentiment phases

### Implementation Roadmap
1. **Phase 1**: Strategy validation and backtesting
2. **Phase 2**: Real-time integration and monitoring
3. **Phase 3**: Automated execution and risk management
4. **Phase 4**: Continuous optimization and learning

## 📋 Requirements

### Python Libraries
- `pandas`: Data manipulation and analysis
- `numpy`: Numerical computations
- `matplotlib`: Data visualization
- `seaborn`: Statistical plotting
- `datetime`: Time series handling

### Data Files
- `historical_data (1).csv`: Trading records
- `fear_greed_index (1).csv`: Market sentiment data

## 🏆 Key Takeaways

1. **Market Sentiment Significantly Impacts Performance**: Clear performance differences exist across sentiment regimes
2. **Risk-Adjusted Returns Vary by Sentiment**: Some market conditions offer better risk/reward profiles
3. **Leverage Optimization is Sentiment-Dependent**: Optimal leverage levels change based on market conditions
4. **Timing Matters**: Trading performance varies by hour and sentiment combination
5. **Consistency is Rare**: Few accounts perform well across all sentiment regimes

## 📞 Contact & Support

This analysis provides a foundation for sentiment-driven trading strategies. For implementation support or deeper analysis, refer to the Jupyter notebook and consider extending the analysis with additional data sources and advanced modeling techniques.

---

**Note**: This analysis is based on historical data and should be validated with forward testing before implementation in live trading environments.

