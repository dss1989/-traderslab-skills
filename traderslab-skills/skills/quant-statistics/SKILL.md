---
name: quant-statistics
description: "Análise estatística e séries temporais para mercados financeiros. Use sempre que o usuário pedir: ARIMA, GARCH, regressão, correlação, teste de hipótese, distribuição de retornos, rolling Sharpe, volatilidade, cointegração, VaR estatístico, análise fatorial, PCA de ativos, backtest estatístico, sazonalidade, ADF test, heatmap de correlação, ou qualquer análise quantitativa/econométrica de dados de mercado. Funciona para ações B3, americanas, cripto e dados macroeconômicos."
---

# Quant Statistics — Análise Estatística & Séries Temporais para Finanças

Skill de análise quantitativa focada em mercados financeiros. Baseada nas metodologias do K-Dense AI Scientific Skills, adaptada para o contexto de trading e investimentos.

---

## Quando usar esta skill

- Análise de **séries temporais** de preços (ARIMA, GARCH, ETS, VAR)
- **Testes estatísticos** em dados de mercado (ADF, Granger, cointegração)
- **Correlação e covariância** entre ativos
- **Distribuição de retornos** (normalidade, curtose, assimetria, fat tails)
- **Métricas de risco**: VaR, CVaR, Sharpe, Sortino, Calmar, Max Drawdown
- **Regressão e modelos**: OLS, beta de mercado, modelos fatoriais (Fama-French)
- **Machine learning** aplicado: classificação de regimes, previsão, clustering de ativos
- **Visualizações** quantitativas: heatmaps, equity curves, distribuições, QQ-plots
- **EDA** (Análise Exploratória) de qualquer dataset financeiro

---

## Ferramentas & Dependências

### Financial Datasets MCP (`financial-datasets`)

| Ferramenta MCP | Uso |
|---|---|
| `get_historical_stock_prices` | Séries de preço OHLCV (ações) |
| `get_historical_crypto_prices` | Séries de preço OHLCV (cripto) |
| `get_current_stock_price` | Preço spot atual |
| `get_income_statements` | Dados fundamentalistas para regressão |
| `get_balance_sheets` | Dados de balanço para modelos fatoriais |

### Bibliotecas Python (instalar conforme necessidade)

```bash
pip install pandas numpy scipy statsmodels scikit-learn matplotlib seaborn plotly arch --break-system-packages
```

| Biblioteca | Uso principal |
|---|---|
| `pandas` / `numpy` | Manipulação de dados, arrays |
| `scipy.stats` | Testes estatísticos, distribuições |
| `statsmodels` | ARIMA, OLS, VAR, testes econométricos |
| `arch` | GARCH, volatilidade condicional |
| `scikit-learn` | ML (PCA, clustering, regressão, classificação) |
| `matplotlib` / `seaborn` | Visualizações estáticas |
| `plotly` | Visualizações interativas |

---

## 1. Séries Temporais

### 1.1 Estacionariedade e Pré-processamento

Antes de qualquer modelo de séries temporais, verificar estacionariedade:

```python
import pandas as pd
import numpy as np
from statsmodels.tsa.stattools import adfuller, kpss

def check_stationarity(series, name="Série"):
    """Testa estacionariedade com ADF e KPSS"""
    # ADF Test (H0: tem raiz unitária = não estacionária)
    adf_result = adfuller(series.dropna())
    adf_p = adf_result[1]
    
    # KPSS Test (H0: estacionária)
    kpss_result = kpss(series.dropna(), regression='c')
    kpss_p = kpss_result[1]
    
    print(f"=== {name} ===")
    print(f"ADF p-value:  {adf_p:.4f} {'✅ Estacionária' if adf_p < 0.05 else '❌ Não estacionária'}")
    print(f"KPSS p-value: {kpss_p:.4f} {'✅ Estacionária' if kpss_p > 0.05 else '❌ Não estacionária'}")
    
    return adf_p < 0.05 and kpss_p > 0.05
```

**Regra**: Sempre trabalhar com retornos logarítmicos para modelagem:
```python
returns = np.log(prices / prices.shift(1)).dropna()
```

### 1.2 ARIMA / SARIMAX

Modelagem de séries temporais com componentes autorregressivos, integrados e média móvel.

```python
from statsmodels.tsa.arima.model import ARIMA
from statsmodels.tsa.statespace.sarimax import SARIMAX
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf

# Identificar ordem (p, d, q) via ACF/PACF
fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 6))
plot_acf(returns, lags=40, ax=ax1, title='ACF')
plot_pacf(returns, lags=40, ax=ax2, title='PACF')
plt.tight_layout()
plt.savefig('acf_pacf.png', dpi=150, bbox_inches='tight')

# Fit ARIMA
model = ARIMA(returns, order=(p, d, q))
results = model.fit()
print(results.summary())

# SARIMAX com sazonalidade (ex: dados mensais)
model_s = SARIMAX(series, order=(1,1,1), seasonal_order=(1,1,1,12))
results_s = model_s.fit()

# Forecast
forecast = results.forecast(steps=20)
conf_int = results.get_forecast(steps=20).summary_frame()
```

**Seleção automática de ordem:**
```python
import itertools

def auto_arima(series, max_p=5, max_d=2, max_q=5):
    """Seleciona melhor ARIMA por AIC"""
    best_aic = np.inf
    best_order = None
    
    for p, d, q in itertools.product(range(max_p+1), range(max_d+1), range(max_q+1)):
        try:
            model = ARIMA(series, order=(p, d, q))
            results = model.fit()
            if results.aic < best_aic:
                best_aic = results.aic
                best_order = (p, d, q)
        except:
            continue
    
    return best_order, best_aic
```

### 1.3 GARCH — Volatilidade Condicional

Essencial para modelar clusters de volatilidade em retornos financeiros.

```python
from arch import arch_model

# GARCH(1,1) — modelo padrão para volatilidade
garch = arch_model(returns * 100, vol='Garch', p=1, q=1, dist='t')
garch_fit = garch.fit(disp='off')
print(garch_fit.summary())

# Volatilidade condicional
cond_vol = garch_fit.conditional_volatility / 100

# Forecast de volatilidade (5 dias)
vol_forecast = garch_fit.forecast(horizon=5)
print("Vol forecast (anualizada):")
print(np.sqrt(vol_forecast.variance.iloc[-1] * 252) / 100)

# EGARCH (captura assimetria — leverage effect)
egarch = arch_model(returns * 100, vol='EGARCH', p=1, q=1)
egarch_fit = egarch.fit(disp='off')
```

### 1.4 VAR — Vetores Autorregressivos

Para modelar relações dinâmicas entre múltiplos ativos/variáveis:

```python
from statsmodels.tsa.api import VAR
from statsmodels.tsa.stattools import grangercausalitytests

# Preparar dados multivariados
data = pd.DataFrame({
    'PETR4': returns_petr4,
    'BRENT': returns_brent,
    'USDBRL': returns_dolar
})

# Teste de Granger (X causa Y?)
granger = grangercausalitytests(data[['PETR4', 'BRENT']], maxlag=5)

# Fit VAR
model = VAR(data)
lag_order = model.select_order(maxlags=10)
print(lag_order.summary())  # Seleciona lag por AIC/BIC

var_result = model.fit(lag_order.aic)
print(var_result.summary())

# Impulse Response
irf = var_result.irf(periods=20)
irf.plot(orth=True)
plt.savefig('impulse_response.png', dpi=150)
```

---

## 2. Análise Estatística

### 2.1 Distribuição de Retornos

```python
from scipy import stats

def analyze_returns(returns, name="Ativo"):
    """Análise completa de distribuição de retornos"""
    r = returns.dropna()
    
    report = {
        'Média (diária)': f"{r.mean():.4%}",
        'Média (anualizada)': f"{r.mean() * 252:.2%}",
        'Vol (diária)': f"{r.std():.4%}",
        'Vol (anualizada)': f"{r.std() * np.sqrt(252):.2%}",
        'Assimetria (Skew)': f"{r.skew():.4f}",
        'Curtose (Excess)': f"{r.kurtosis():.4f}",
        'Min': f"{r.min():.4%}",
        'Max': f"{r.max():.4%}",
        'Sharpe (anual)': f"{(r.mean() * 252) / (r.std() * np.sqrt(252)):.2f}",
        'Sortino (anual)': f"{(r.mean() * 252) / (r[r < 0].std() * np.sqrt(252)):.2f}",
    }
    
    # Teste de normalidade
    jb_stat, jb_p = stats.jarque_bera(r)
    report['Jarque-Bera p'] = f"{jb_p:.6f} {'✅ Normal' if jb_p > 0.05 else '❌ Não-normal'}"
    
    # Shapiro-Wilk (para amostras < 5000)
    if len(r) < 5000:
        sw_stat, sw_p = stats.shapiro(r)
        report['Shapiro-Wilk p'] = f"{sw_p:.6f}"
    
    print(f"\n{'='*50}")
    print(f"  DISTRIBUIÇÃO DE RETORNOS — {name}")
    print(f"{'='*50}")
    for k, v in report.items():
        print(f"  {k:25s}: {v}")
    
    return report
```

### 2.2 Correlação e Cointegração

```python
from statsmodels.tsa.stattools import coint

def correlation_analysis(returns_df):
    """Matriz de correlação + heatmap"""
    corr = returns_df.corr()
    
    plt.figure(figsize=(10, 8))
    import seaborn as sns
    mask = np.triu(np.ones_like(corr, dtype=bool))
    sns.heatmap(corr, mask=mask, annot=True, fmt='.2f', 
                cmap='RdYlGn', center=0, vmin=-1, vmax=1,
                square=True, linewidths=0.5)
    plt.title('Correlação entre Ativos')
    plt.tight_layout()
    plt.savefig('correlation_heatmap.png', dpi=150)
    return corr

def test_cointegration(series1, series2, name1="A", name2="B"):
    """Teste de Engle-Granger para cointegração"""
    score, p_value, _ = coint(series1, series2)
    print(f"Cointegração {name1} vs {name2}:")
    print(f"  t-stat: {score:.4f}")
    print(f"  p-value: {p_value:.4f} {'✅ Cointegrados' if p_value < 0.05 else '❌ Não cointegrados'}")
    return p_value < 0.05
```

### 2.3 Rolling Metrics

```python
def rolling_metrics(returns, window=63, rf_annual=0.10):
    """Métricas rolling (padrão: trimestral, Selic ~10%)"""
    rf_daily = (1 + rf_annual) ** (1/252) - 1
    excess = returns - rf_daily
    
    metrics = pd.DataFrame(index=returns.index)
    metrics['Vol_Anual'] = returns.rolling(window).std() * np.sqrt(252)
    metrics['Sharpe'] = (excess.rolling(window).mean() * 252) / (returns.rolling(window).std() * np.sqrt(252))
    metrics['MaxDD'] = (returns.cumsum() - returns.cumsum().cummax())
    metrics['Sortino'] = (excess.rolling(window).mean() * 252) / (returns[returns < 0].rolling(window).std() * np.sqrt(252))
    
    return metrics
```

---

## 3. Métricas de Risco

### 3.1 Value at Risk (VaR) e CVaR

```python
def calculate_var(returns, confidence=0.95, method='historical'):
    """VaR e CVaR por diferentes métodos"""
    r = returns.dropna()
    
    if method == 'historical':
        var = np.percentile(r, (1 - confidence) * 100)
        cvar = r[r <= var].mean()
    
    elif method == 'parametric':
        z = stats.norm.ppf(1 - confidence)
        var = r.mean() + z * r.std()
        cvar = r.mean() - r.std() * stats.norm.pdf(z) / (1 - confidence)
    
    elif method == 'cornish_fisher':
        z = stats.norm.ppf(1 - confidence)
        s = r.skew()
        k = r.kurtosis()
        z_cf = z + (z**2 - 1) * s / 6 + (z**3 - 3*z) * k / 24 - (2*z**3 - 5*z) * s**2 / 36
        var = r.mean() + z_cf * r.std()
        cvar = None  # Não tem fórmula fechada
    
    print(f"VaR {confidence:.0%} ({method}): {var:.4%}")
    if cvar is not None:
        print(f"CVaR {confidence:.0%} ({method}): {cvar:.4%}")
    
    return var, cvar
```

### 3.2 Maximum Drawdown

```python
def max_drawdown(returns):
    """Calcula maximum drawdown e período"""
    cum_returns = (1 + returns).cumprod()
    rolling_max = cum_returns.cummax()
    drawdown = cum_returns / rolling_max - 1
    
    max_dd = drawdown.min()
    end_date = drawdown.idxmin()
    start_date = cum_returns[:end_date].idxmax()
    
    # Recovery
    recovery_mask = cum_returns[end_date:] >= cum_returns[start_date]
    recovery_date = recovery_mask[recovery_mask].index[0] if recovery_mask.any() else "Não recuperou"
    
    print(f"Max Drawdown: {max_dd:.2%}")
    print(f"Início: {start_date} → Fundo: {end_date}")
    print(f"Recuperação: {recovery_date}")
    
    return max_dd, start_date, end_date
```

---

## 4. Machine Learning para Finanças

### 4.1 PCA — Análise de Componentes Principais

```python
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

def pca_assets(returns_df, n_components=3):
    """PCA para identificar fatores latentes em retornos"""
    scaler = StandardScaler()
    scaled = scaler.fit_transform(returns_df.dropna())
    
    pca = PCA(n_components=n_components)
    components = pca.fit_transform(scaled)
    
    print("Variância explicada por componente:")
    for i, var in enumerate(pca.explained_variance_ratio_):
        print(f"  PC{i+1}: {var:.2%} (acumulado: {sum(pca.explained_variance_ratio_[:i+1]):.2%})")
    
    # Loadings (exposição de cada ativo a cada fator)
    loadings = pd.DataFrame(
        pca.components_.T,
        columns=[f'PC{i+1}' for i in range(n_components)],
        index=returns_df.columns
    )
    print("\nLoadings:")
    print(loadings.round(3))
    
    return pca, loadings
```

### 4.2 Regime Detection (HMM / K-Means)

```python
from sklearn.cluster import KMeans

def detect_regimes(returns, vol_window=21, n_regimes=3):
    """Detecta regimes de mercado via clustering"""
    features = pd.DataFrame({
        'return': returns.rolling(vol_window).mean(),
        'volatility': returns.rolling(vol_window).std(),
    }).dropna()
    
    scaler = StandardScaler()
    scaled = scaler.fit_transform(features)
    
    kmeans = KMeans(n_clusters=n_regimes, random_state=42, n_init=10)
    features['regime'] = kmeans.fit_predict(scaled)
    
    # Caracterizar regimes
    for regime in range(n_regimes):
        mask = features['regime'] == regime
        r = features[mask]
        print(f"\nRegime {regime}: {mask.sum()} dias ({mask.mean():.1%})")
        print(f"  Retorno médio (anual): {r['return'].mean() * 252:.2%}")
        print(f"  Vol média (anual): {r['volatility'].mean() * np.sqrt(252):.2%}")
    
    return features
```

### 4.3 Modelo Fatorial (Fama-French Simplificado)

```python
import statsmodels.api as sm

def factor_regression(returns_asset, returns_market, smb=None, hml=None):
    """Regressão fatorial estilo CAPM / Fama-French"""
    X = pd.DataFrame({'Mkt-Rf': returns_market})
    
    if smb is not None:
        X['SMB'] = smb
    if hml is not None:
        X['HML'] = hml
    
    X = sm.add_constant(X)
    X, y = X.align(returns_asset, join='inner', axis=0)
    
    model = sm.OLS(y, X).fit()
    print(model.summary())
    
    print(f"\nAlpha (anualizado): {model.params['const'] * 252:.2%}")
    print(f"Beta de mercado: {model.params['Mkt-Rf']:.3f}")
    print(f"R²: {model.rsquared:.4f}")
    
    return model
```

---

## 5. Visualizações Quantitativas

### Padrão de charts para análise

```python
def setup_quant_style():
    """Configura estilo de visualização profissional"""
    plt.style.use('seaborn-v0_8-whitegrid')
    plt.rcParams.update({
        'figure.figsize': (12, 6),
        'figure.dpi': 150,
        'font.size': 11,
        'axes.titlesize': 14,
        'axes.labelsize': 12,
    })
```

**Charts essenciais** que esta skill deve gerar:
1. **Equity curve** com drawdown overlay
2. **Heatmap de correlação** entre ativos
3. **Histograma de retornos** com Normal fit e KDE
4. **QQ-plot** contra distribuição normal
5. **Rolling Sharpe / Rolling Vol**
6. **ACF/PACF** para identificação de séries temporais
7. **Volatility cone** (volatilidade realizada por horizonte)
8. **Scatter regression** (retornos ativo vs benchmark)

---

## 6. Workflow Padrão

Quando o usuário pedir análise estatística de um ativo ou portfolio:

### Passo 1: Coleta de dados
- Usar MCP `get_historical_stock_prices` ou `get_historical_crypto_prices`
- Se não disponível, pedir CSV/dados ao usuário ou usar web search

### Passo 2: EDA (Análise Exploratória)
- Estatísticas descritivas (retornos, vol, skew, curtose)
- Teste de normalidade (Jarque-Bera)
- Autocorrelação (ACF/PACF)
- Teste de estacionariedade (ADF + KPSS)

### Passo 3: Modelagem (conforme solicitação)
- Séries temporais → ARIMA/GARCH
- Correlação/fatorial → Regressão/PCA
- Risco → VaR/CVaR/Drawdown
- Regimes → Clustering/HMM

### Passo 4: Output
- Resumo em formato texto estruturado
- Gráficos salvos como PNG (usar `plt.savefig()`)
- Se solicitado, gerar Excel com dados e métricas
- Sempre incluir interpretação dos resultados

---

## Formato de Output Resumido

```
═══════════════════════════════════════
  QUANT ANALYSIS — [TICKER/PORTFOLIO]
═══════════════════════════════════════
Período: DD/MM/YYYY a DD/MM/YYYY (N obs)

Retorno (anual): XX.X%
Volatilidade (anual): XX.X%
Sharpe Ratio: X.XX
Sortino Ratio: X.XX
Max Drawdown: -XX.X%

VaR 95% (1d): -X.XX%
CVaR 95% (1d): -X.XX%

Distribuição:
  Skewness: X.XX (assimétrico à esquerda/direita)
  Kurtosis: X.XX (caudas pesadas/leves)
  Jarque-Bera p: X.XXXX (normal/não-normal)

Estacionariedade (retornos):
  ADF p: X.XXXX ✅/❌
  KPSS p: X.XXXX ✅/❌

[Se aplicável — modelo ajustado]
ARIMA(p,d,q): AIC = XXX
GARCH(1,1): Vol forecast 5d = XX.X%

⚠️ Análise estatística, não constitui
   recomendação de investimento.
═══════════════════════════════════════
```

---

## Exemplos de Uso

- "Roda ARIMA nos preços da PETR4 dos últimos 2 anos"
- "Analisa a distribuição de retornos da VALE3"
- "Heatmap de correlação: PETR4, VALE3, ITUB4, WEGE3, RENT3"
- "GARCH na volatilidade do Bitcoin"
- "Testa cointegração entre PETR4 e BRENT"
- "PCA nos retornos do Ibovespa top 10"
- "Rolling Sharpe da minha carteira nos últimos 12 meses"
- "VaR 95% paramétrico e histórico do portfolio"
- "Detecta regimes de mercado no IBOV desde 2020"
- "Regressão fatorial CAPM: MGLU3 vs IBOV"

---

## Integração com outras skills

- **financial-modeling**: Usa métricas estatísticas como input para premissas de DCF
- **aspone**: Alimenta o Agente 3 (Sentimento) com análise quantitativa
- **price-action**: Complementa análise técnica visual com validação estatística
- **pdf-trading**: Extrai dados de relatórios para análise quantitativa
