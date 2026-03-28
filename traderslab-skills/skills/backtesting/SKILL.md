---
name: backtesting
description: "Framework completo de backtesting para estratégias de trading em ações B3, americanas e cripto. Use sempre que o usuário pedir: backtest de estratégia, teste histórico, simular trades, validar sinais, otimizar parâmetros, comparar estratégias, equity curve, performance de trading system, walk-forward analysis, ou qualquer validação de estratégia contra dados históricos. Inclui 8 estratégias built-in, métricas de performance, otimização de parâmetros e gestão de risco."
---

# Backtesting — Framework de Validação de Estratégias de Trading

Testa estratégias de trading contra dados históricos antes de arriscar capital real. Inclui 8 estratégias built-in, métricas completas de performance, otimização de parâmetros e simulação realista com custos.

---

## Quando usar esta skill

- "Backtest de cruzamento de médias na PETR4"
- "Testa essa estratégia de RSI no Bitcoin"
- "Simula trades com Bollinger Bands na VALE3"
- "Otimiza parâmetros de EMA crossover para WEGE3"
- "Compara momentum vs mean reversion no IBOV"
- "Equity curve da minha estratégia nos últimos 3 anos"
- "Walk-forward test dessa estratégia"
- "Performance da estratégia X com slippage e custos reais"

---

## Ferramentas & Dados

### Financial Datasets MCP (`financial-datasets`)

| Ferramenta | Dados |
|---|---|
| `get_historical_stock_prices` | OHLCV diário para ações (B3 e US) |
| `get_historical_crypto_prices` | OHLCV diário para cripto |
| `get_current_stock_price` | Preço atual para referência |
| `get_current_crypto_price` | Preço atual cripto |

### Bibliotecas Python

```bash
pip install pandas numpy matplotlib seaborn --break-system-packages
```

Bibliotecas opcionais para estratégias avançadas:
```bash
pip install ta scipy scikit-learn --break-system-packages
```

---

## Configuração Padrão

```python
CONFIG = {
    # Capital e custos
    'initial_capital': 100_000,       # R$ 100k (B3) ou $100k (US)
    'commission': 0.0003,             # 0.03% (B3 corretagem zero + emolumentos)
    'commission_us': 0.001,           # 0.1% (US brokers)
    'commission_crypto': 0.001,       # 0.1% (exchanges)
    'slippage': 0.0005,               # 0.05% slippage estimado
    
    # Risco
    'max_position_pct': 1.0,          # % máx do capital por trade (default: all-in para teste)
    'stop_loss': None,                # Stop loss fixo (None = sem stop)
    'take_profit': None,              # Take profit fixo (None = sem TP)
    'risk_per_trade': 0.02,           # 2% de risco por trade (quando sizing por risco)
    
    # Benchmark
    'benchmark_br': 'IBOV',           # Benchmark Brasil
    'benchmark_us': 'SPY',            # Benchmark US
    'benchmark_crypto': 'BTC',        # Benchmark crypto
    
    # Risk-free rate (para Sharpe)
    'rf_annual_br': 0.1175,           # Selic (~11.75%)
    'rf_annual_us': 0.045,            # Treasury (~4.5%)
}
```

---

## 8 Estratégias Built-in

### 1. SMA Crossover (Cruzamento de Médias Simples)

```python
def sma_crossover(df, fast_period=20, slow_period=50):
    """
    BUY: SMA rápida cruza acima da SMA lenta
    SELL: SMA rápida cruza abaixo da SMA lenta
    """
    df['sma_fast'] = df['close'].rolling(fast_period).mean()
    df['sma_slow'] = df['close'].rolling(slow_period).mean()
    
    df['signal'] = 0
    df.loc[df['sma_fast'] > df['sma_slow'], 'signal'] = 1   # Comprado
    df.loc[df['sma_fast'] <= df['sma_slow'], 'signal'] = -1  # Vendido/zerado
    
    # Gerar trades apenas nos cruzamentos
    df['position'] = df['signal'].diff().fillna(0)
    return df
```
**Parâmetros**: `fast_period` (5-50), `slow_period` (20-200)

### 2. EMA Crossover (Médias Exponenciais)

```python
def ema_crossover(df, fast_period=9, slow_period=21):
    df['ema_fast'] = df['close'].ewm(span=fast_period).mean()
    df['ema_slow'] = df['close'].ewm(span=slow_period).mean()
    df['signal'] = (df['ema_fast'] > df['ema_slow']).astype(int) * 2 - 1
    return df
```
**Parâmetros**: `fast_period` (5-20), `slow_period` (20-100)

### 3. RSI Reversal (Sobrecompra/Sobrevenda)

```python
def rsi_reversal(df, period=14, overbought=70, oversold=30):
    delta = df['close'].diff()
    gain = delta.clip(lower=0).rolling(period).mean()
    loss = (-delta.clip(upper=0)).rolling(period).mean()
    rs = gain / loss
    df['rsi'] = 100 - (100 / (1 + rs))
    
    df['signal'] = 0
    df.loc[df['rsi'] < oversold, 'signal'] = 1       # BUY oversold
    df.loc[df['rsi'] > overbought, 'signal'] = -1    # SELL overbought
    # Forward fill até próximo sinal oposto
    df['signal'] = df['signal'].replace(0, np.nan).ffill().fillna(0)
    return df
```
**Parâmetros**: `period` (7-21), `overbought` (65-80), `oversold` (20-35)

### 4. MACD Signal Crossover

```python
def macd_strategy(df, fast=12, slow=26, signal_period=9):
    ema_fast = df['close'].ewm(span=fast).mean()
    ema_slow = df['close'].ewm(span=slow).mean()
    df['macd'] = ema_fast - ema_slow
    df['macd_signal'] = df['macd'].ewm(span=signal_period).mean()
    df['macd_hist'] = df['macd'] - df['macd_signal']
    
    df['signal'] = (df['macd'] > df['macd_signal']).astype(int) * 2 - 1
    return df
```
**Parâmetros**: `fast` (8-15), `slow` (20-30), `signal_period` (5-12)

### 5. Bollinger Bands (Mean Reversion)

```python
def bollinger_bands(df, period=20, std_dev=2.0):
    df['bb_mid'] = df['close'].rolling(period).mean()
    df['bb_std'] = df['close'].rolling(period).std()
    df['bb_upper'] = df['bb_mid'] + std_dev * df['bb_std']
    df['bb_lower'] = df['bb_mid'] - std_dev * df['bb_std']
    
    df['signal'] = 0
    df.loc[df['close'] < df['bb_lower'], 'signal'] = 1    # BUY na lower
    df.loc[df['close'] > df['bb_upper'], 'signal'] = -1   # SELL na upper
    df['signal'] = df['signal'].replace(0, np.nan).ffill().fillna(0)
    return df
```
**Parâmetros**: `period` (10-30), `std_dev` (1.5-3.0)

### 6. Breakout (Rompimento de Canal)

```python
def breakout(df, lookback=20, threshold=0.0):
    df['high_n'] = df['high'].rolling(lookback).max()
    df['low_n'] = df['low'].rolling(lookback).min()
    
    df['signal'] = 0
    df.loc[df['close'] > df['high_n'].shift(1) * (1 + threshold), 'signal'] = 1
    df.loc[df['close'] < df['low_n'].shift(1) * (1 - threshold), 'signal'] = -1
    df['signal'] = df['signal'].replace(0, np.nan).ffill().fillna(0)
    return df
```
**Parâmetros**: `lookback` (10-50), `threshold` (0-0.02)

### 7. Mean Reversion (Retorno à Média)

```python
def mean_reversion(df, period=20, z_threshold=2.0):
    df['ma'] = df['close'].rolling(period).mean()
    df['std'] = df['close'].rolling(period).std()
    df['z_score'] = (df['close'] - df['ma']) / df['std']
    
    df['signal'] = 0
    df.loc[df['z_score'] < -z_threshold, 'signal'] = 1    # BUY abaixo da média
    df.loc[df['z_score'] > z_threshold, 'signal'] = -1     # SELL acima da média
    df['signal'] = df['signal'].replace(0, np.nan).ffill().fillna(0)
    return df
```
**Parâmetros**: `period` (10-50), `z_threshold` (1.5-3.0)

### 8. Momentum (Rate of Change)

```python
def momentum(df, period=20, threshold=0.0):
    df['roc'] = df['close'].pct_change(period)
    
    df['signal'] = 0
    df.loc[df['roc'] > threshold, 'signal'] = 1       # Momentum positivo
    df.loc[df['roc'] < -threshold, 'signal'] = -1     # Momentum negativo
    return df
```
**Parâmetros**: `period` (5-60), `threshold` (0-0.05)

---

## Motor de Backtest

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

def run_backtest(df, initial_capital=100000, commission=0.0003, slippage=0.0005):
    """
    Motor de backtest vetorizado.
    Espera coluna 'signal': 1=long, -1=short/flat, 0=sem posição
    """
    df = df.copy()
    
    # Retornos do ativo
    df['returns'] = df['close'].pct_change()
    
    # Detectar mudanças de posição (trades)
    df['trade'] = df['signal'].diff().fillna(0).abs()
    
    # Custos por trade (comissão + slippage)
    df['costs'] = df['trade'] * (commission + slippage)
    
    # Retorno da estratégia
    df['strategy_returns'] = df['signal'].shift(1) * df['returns'] - df['costs']
    
    # Equity curve
    df['equity'] = initial_capital * (1 + df['strategy_returns']).cumprod()
    df['buy_hold'] = initial_capital * (1 + df['returns']).cumprod()
    
    return df

def calculate_metrics(df, rf_annual=0.1175):
    """Calcula todas as métricas de performance"""
    r = df['strategy_returns'].dropna()
    rf_daily = (1 + rf_annual) ** (1/252) - 1
    excess = r - rf_daily
    
    # Trades
    trades = df[df['trade'] > 0]
    n_trades = len(trades)
    
    # Trade-by-trade P&L
    trade_returns = []
    in_trade = False
    entry_equity = 0
    for _, row in df.iterrows():
        if row['trade'] > 0 and not in_trade:
            in_trade = True
            entry_equity = row['equity']
        elif row['trade'] > 0 and in_trade:
            trade_returns.append(row['equity'] / entry_equity - 1)
            entry_equity = row['equity']
    
    wins = [t for t in trade_returns if t > 0]
    losses = [t for t in trade_returns if t <= 0]
    
    # Drawdown
    cum_returns = (1 + r).cumprod()
    rolling_max = cum_returns.cummax()
    drawdown = cum_returns / rolling_max - 1
    
    metrics = {
        'Total Return': f"{(df['equity'].iloc[-1] / df['equity'].iloc[0] - 1):.2%}",
        'Buy & Hold Return': f"{(df['buy_hold'].iloc[-1] / df['buy_hold'].iloc[0] - 1):.2%}",
        'CAGR': f"{((df['equity'].iloc[-1] / df['equity'].iloc[0]) ** (252/len(r)) - 1):.2%}",
        'Volatility (anual)': f"{r.std() * np.sqrt(252):.2%}",
        'Sharpe Ratio': f"{(excess.mean() / r.std() * np.sqrt(252)):.2f}" if r.std() > 0 else "N/A",
        'Sortino Ratio': f"{(excess.mean() * 252) / (r[r < 0].std() * np.sqrt(252)):.2f}" if len(r[r < 0]) > 0 else "N/A",
        'Calmar Ratio': f"{((df['equity'].iloc[-1] / df['equity'].iloc[0]) ** (252/len(r)) - 1) / abs(drawdown.min()):.2f}" if drawdown.min() < 0 else "N/A",
        'Max Drawdown': f"{drawdown.min():.2%}",
        'Total Trades': n_trades,
        'Win Rate': f"{len(wins) / len(trade_returns):.1%}" if trade_returns else "N/A",
        'Avg Win': f"{np.mean(wins):.2%}" if wins else "N/A",
        'Avg Loss': f"{np.mean(losses):.2%}" if losses else "N/A",
        'Profit Factor': f"{abs(sum(wins) / sum(losses)):.2f}" if losses and sum(losses) != 0 else "N/A",
        'Expectancy': f"{np.mean(trade_returns):.2%}" if trade_returns else "N/A",
        'Exposure Time': f"{(df['signal'] != 0).mean():.1%}",
    }
    
    return metrics
```

---

## Otimização de Parâmetros

### Grid Search

```python
def optimize_strategy(df_raw, strategy_func, param_grid, metric='sharpe'):
    """
    Otimiza parâmetros via grid search.
    param_grid: dict de listas, ex: {'fast_period': [10,20,30], 'slow_period': [50,100]}
    """
    import itertools
    
    keys = param_grid.keys()
    values = param_grid.values()
    results = []
    
    for combo in itertools.product(*values):
        params = dict(zip(keys, combo))
        df = df_raw.copy()
        df = strategy_func(df, **params)
        df = run_backtest(df)
        metrics = calculate_metrics(df)
        
        results.append({
            **params,
            'sharpe': float(metrics['Sharpe Ratio'].replace('N/A', '0')),
            'total_return': metrics['Total Return'],
            'max_dd': metrics['Max Drawdown'],
            'trades': metrics['Total Trades'],
            'win_rate': metrics['Win Rate'],
        })
    
    results_df = pd.DataFrame(results).sort_values('sharpe', ascending=False)
    return results_df
```

### Walk-Forward Analysis

```python
def walk_forward(df_raw, strategy_func, param_grid, 
                  train_pct=0.7, n_splits=5):
    """
    Walk-forward: treina em janela, testa fora da amostra.
    Previne overfitting de otimização.
    """
    total_len = len(df_raw)
    split_size = total_len // n_splits
    
    oos_results = []  # out-of-sample
    
    for i in range(n_splits - 1):
        # In-sample (train)
        train_start = i * split_size
        train_end = train_start + int(split_size * train_pct)
        
        # Out-of-sample (test)
        test_start = train_end
        test_end = (i + 1) * split_size
        
        df_train = df_raw.iloc[train_start:train_end].copy()
        df_test = df_raw.iloc[test_start:test_end].copy()
        
        # Otimiza no train
        opt = optimize_strategy(df_train, strategy_func, param_grid)
        best_params = opt.iloc[0].to_dict()
        
        # Remove métricas do dict de params
        for key in ['sharpe', 'total_return', 'max_dd', 'trades', 'win_rate']:
            best_params.pop(key, None)
        
        # Testa no OOS com melhores params
        df_test = strategy_func(df_test, **{k: int(v) if isinstance(v, float) and v == int(v) else v for k, v in best_params.items()})
        df_test = run_backtest(df_test)
        metrics = calculate_metrics(df_test)
        
        oos_results.append({
            'split': i + 1,
            'params': best_params,
            **metrics
        })
    
    return pd.DataFrame(oos_results)
```

---

## Visualizações

```python
def plot_backtest_results(df, title="Backtest Results"):
    """Gera dashboard visual completo do backtest"""
    fig, axes = plt.subplots(3, 1, figsize=(14, 10), 
                              gridspec_kw={'height_ratios': [3, 1, 1]})
    
    # 1. Equity Curve
    axes[0].plot(df.index, df['equity'], label='Estratégia', linewidth=1.5, color='#2196F3')
    axes[0].plot(df.index, df['buy_hold'], label='Buy & Hold', linewidth=1, color='gray', alpha=0.7)
    axes[0].set_title(title, fontsize=14, fontweight='bold')
    axes[0].legend()
    axes[0].set_ylabel('Equity (R$)')
    axes[0].grid(True, alpha=0.3)
    
    # 2. Drawdown
    cum_ret = (1 + df['strategy_returns']).cumprod()
    dd = cum_ret / cum_ret.cummax() - 1
    axes[1].fill_between(df.index, dd, 0, color='red', alpha=0.3)
    axes[1].set_ylabel('Drawdown')
    axes[1].set_title('Drawdown', fontsize=11)
    axes[1].grid(True, alpha=0.3)
    
    # 3. Retornos mensais
    monthly = df['strategy_returns'].resample('ME').sum()
    colors = ['#4CAF50' if r > 0 else '#F44336' for r in monthly]
    axes[2].bar(monthly.index, monthly.values, color=colors, width=20)
    axes[2].set_ylabel('Retorno Mensal')
    axes[2].set_title('Retornos Mensais', fontsize=11)
    axes[2].grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.savefig('backtest_results.png', dpi=150, bbox_inches='tight')
    plt.close()
    return 'backtest_results.png'
```

---

## Custos Realistas por Mercado

| Componente | B3 | US Stocks | Cripto |
|---|---|---|---|
| Corretagem | 0% (maioria) | $0 (Robinhood) ou 0.1% | 0.1% (Binance) |
| Emolumentos B3 | 0.03% | N/A | N/A |
| Taxa de liquidação | 0.0275% | N/A | N/A |
| SEC Fee | N/A | 0.00278% (venda) | N/A |
| Slippage estimado | 0.05% | 0.02% (large cap) | 0.1% (altcoins) |
| **Total estimado** | **~0.08%** | **~0.03%** | **~0.2%** |

---

## Formato de Output

```
══════════════════════════════════════════════════
  BACKTEST REPORT — [ESTRATÉGIA] em [TICKER]
══════════════════════════════════════════════════
Período: DD/MM/YYYY a DD/MM/YYYY (N dias)
Capital inicial: R$ XXX.XXX
Custos: Comissão X.XX% + Slippage X.XX%

PERFORMANCE
  Total Return:      +XX.X% (vs Buy&Hold +XX.X%)
  CAGR:              XX.X%
  Volatilidade:      XX.X%
  Sharpe Ratio:      X.XX
  Sortino Ratio:     X.XX
  Max Drawdown:      -XX.X%
  Calmar Ratio:      X.XX

TRADES
  Total:             XXX trades
  Win Rate:          XX.X%
  Avg Win:           +X.XX%
  Avg Loss:          -X.XX%
  Profit Factor:     X.XX
  Expectancy:        +X.XX% por trade
  Exposure:          XX.X% do tempo

PARÂMETROS
  [param1]: XX
  [param2]: XX

VEREDICTO
  [✅ Viável / ⚠️ Marginal / ❌ Inviável]
  [Justificativa em 1-2 linhas]

⚠️ Resultados passados não garantem performance
   futura. Backtest ≠ live trading.
══════════════════════════════════════════════════
```

---

## Workflow de Execução

### Passo 1: Preparar dados
- Buscar OHLCV via MCP (`get_historical_stock_prices` ou `get_historical_crypto_prices`)
- Se MCP não disponível, informar ao usuário
- Mínimo: 1 ano de dados; ideal: 3-5 anos

### Passo 2: Aplicar estratégia
- Selecionar estratégia (das 8 built-in ou custom do usuário)
- Definir parâmetros iniciais (defaults razoáveis)

### Passo 3: Rodar backtest
- Executar motor com custos realistas por mercado
- Calcular todas as métricas

### Passo 4: Visualizar
- Equity curve + drawdown + retornos mensais
- Salvar gráfico como PNG

### Passo 5: Avaliar resultado
- Sharpe > 1.0 → ✅ Viável
- Sharpe 0.5-1.0 → ⚠️ Marginal
- Sharpe < 0.5 → ❌ Inviável
- Max DD > -30% → ⚠️ Risco elevado
- Win rate < 40% com profit factor < 1.5 → ❌ Precisa ajustar

### Passo 6: Otimizar (se solicitado)
- Grid search nos parâmetros
- Walk-forward para validar robustez
- Comparar in-sample vs out-of-sample

---

## Critérios de Viabilidade

| Métrica | Excelente | Bom | Marginal | Ruim |
|---------|-----------|-----|----------|------|
| Sharpe Ratio | > 2.0 | 1.0-2.0 | 0.5-1.0 | < 0.5 |
| Max Drawdown | > -10% | -10% a -20% | -20% a -30% | < -30% |
| Win Rate | > 60% | 50-60% | 40-50% | < 40% |
| Profit Factor | > 2.0 | 1.5-2.0 | 1.0-1.5 | < 1.0 |
| Trades/Ano | 20-100 | 10-20 ou 100-200 | 5-10 | < 5 ou > 500 |

---

## Exemplos de Uso

- "Backtest SMA crossover 20/50 na PETR4 últimos 3 anos"
- "Testa RSI(14) oversold/overbought no Bitcoin desde 2021"
- "Otimiza EMA crossover na WEGE3 com grid search"
- "Compara Bollinger Bands vs Mean Reversion na VALE3"
- "Walk-forward test de MACD no S&P 500"
- "Backtest de momentum 20 dias nas top 5 do IBOV"
- "Equity curve de breakout 20 dias no ETH com custos de Binance"
- "Qual estratégia funciona melhor para RENT3?"

---

## Integração com outras skills

- **price-action**: Define níveis (suporte/resistência/POC) como entrada para estratégias custom
- **aspone**: Valida a decisão do pipeline multi-agente com backtest histórico
- **quant-statistics**: Análise estatística aprofundada dos retornos do backtest
- **financial-modeling**: Combina valuation fundamentalista com timing de backtest
- **equity-research**: Seção técnica do relatório usa resultados de backtest
