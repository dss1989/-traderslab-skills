---
name: csv-summarizer
description: "Analisador automático de CSVs financeiros. Ativa automaticamente quando o usuário envia um CSV: detecta tipo de dados (preços, trades, portfolio, fundamentos), gera estatísticas descritivas, identifica padrões, cria visualizações e reporta qualidade dos dados. Também funciona com TSV e Excel simples. Use sempre que receber um arquivo de dados tabulares para análise rápida, exploração inicial, ou quando o usuário pedir: resumo do CSV, analisa esse arquivo, o que tem nesse dataset, estatísticas desses dados, padrões nos dados."
---

# CSV Data Summarizer — Análise Automática de Dados Tabulares

Quando o usuário envia um CSV (ou TSV/Excel), esta skill ativa automaticamente e entrega uma análise completa sem precisar de instruções adicionais. Baseada no coffeefuelbump/csv-data-summarizer adaptada para dados financeiros.

---

## Comportamento Automático

Ao receber um arquivo CSV/TSV/Excel:

```
1. DETECTAR tipo de dataset (5 categorias financeiras)
2. VALIDAR qualidade (missing, duplicatas, outliers)
3. DESCREVER estatísticas por coluna
4. CORRELACIONAR variáveis numéricas
5. VISUALIZAR padrões-chave (3-4 charts)
6. REPORTAR insights em formato estruturado
```

Tudo isso SEM o usuário precisar pedir — basta enviar o arquivo.

---

## Detecção Inteligente de Tipo

```python
import pandas as pd
import numpy as np

def detect_dataset_type(df):
    """Identifica automaticamente o tipo de dataset financeiro"""
    cols_lower = [c.lower().strip() for c in df.columns]
    
    # OHLCV / Market Data
    ohlcv_keys = ['open', 'high', 'low', 'close', 'volume', 'adj close', 'adj_close']
    if sum(1 for k in ohlcv_keys if k in cols_lower) >= 3:
        return 'OHLCV', 'Dados de mercado (preços OHLCV)'
    
    # Trade Log
    trade_keys = ['entry', 'exit', 'side', 'pnl', 'stop', 'target', 'signal', 'direction']
    if sum(1 for k in trade_keys if k in cols_lower) >= 2:
        return 'TRADES', 'Log de operações / trades'
    
    # Portfolio
    port_keys = ['ticker', 'symbol', 'weight', 'peso', 'allocation', 'shares', 'quantity']
    if sum(1 for k in port_keys if k in cols_lower) >= 2:
        return 'PORTFOLIO', 'Carteira / portfolio de investimentos'
    
    # Fundamental Data
    fund_keys = ['revenue', 'receita', 'ebitda', 'net_income', 'lucro', 'eps', 'roe', 'margin']
    if sum(1 for k in fund_keys if k in cols_lower) >= 2:
        return 'FUNDAMENTAL', 'Dados fundamentalistas de empresas'
    
    # Returns / Performance
    ret_keys = ['return', 'retorno', 'rendimento', 'yield', 'performance', 'sharpe']
    if sum(1 for k in ret_keys if k in cols_lower) >= 1:
        return 'RETURNS', 'Dados de retorno / performance'
    
    # Generic
    return 'GENERIC', 'Dataset genérico (não financeiro específico)'
```

---

## Análise por Tipo de Dataset

### Para OHLCV (Preços de Mercado)

Gera automaticamente:
- Retorno total do período
- Volatilidade anualizada
- Máxima / mínima do período
- Volume médio diário
- Retornos: distribuição, skew, curtose
- Chart: preço + volume + média móvel 20

### Para TRADES (Log de Operações)

Gera automaticamente:
- Total de trades, win rate
- Profit factor, expectancy
- Maior gain / maior loss
- Média de duração dos trades
- P&L acumulado
- Chart: equity curve + distribuição de P&L

### Para PORTFOLIO (Carteira)

Gera automaticamente:
- Número de ativos, concentração (HHI)
- Maior/menor posição
- Alocação por setor (se disponível)
- Retorno ponderado (se dados disponíveis)
- Chart: alocação (pie) + performance por ativo

### Para FUNDAMENTAL (Dados de Empresas)

Gera automaticamente:
- Crescimento de receita (CAGR)
- Evolução de margens
- Tendência de endividamento
- ROE / ROIC médio
- Chart: barras de receita + linha de margem

### Para RETURNS (Performance)

Gera automaticamente:
- Retorno acumulado
- Sharpe, Sortino, Max Drawdown
- Melhor/pior mês
- % de meses positivos
- Chart: equity curve + drawdown + histograma

### Para GENERIC (Qualquer dado)

Gera automaticamente:
- Estatísticas descritivas completas
- Top correlações (|r| > 0.5)
- Distribuições das variáveis numéricas
- Detecção de tendências temporais
- Chart: scatter matrix + distribuições

---

## Pipeline de Análise Completa

```python
def full_csv_analysis(filepath):
    """Pipeline completa de análise automática"""
    
    # 1. Carregar dados
    if filepath.endswith('.csv'):
        df = pd.read_csv(filepath, parse_dates=True, infer_datetime_format=True)
    elif filepath.endswith('.tsv'):
        df = pd.read_csv(filepath, sep='\t', parse_dates=True)
    elif filepath.endswith(('.xlsx', '.xls')):
        df = pd.read_excel(filepath)
    
    # 2. Detectar tipo
    dtype, description = detect_dataset_type(df)
    
    # 3. Qualidade
    quality = {
        'rows': len(df),
        'columns': len(df.columns),
        'duplicates': df.duplicated().sum(),
        'total_missing': df.isnull().sum().sum(),
        'missing_pct': f"{df.isnull().mean().mean():.1%}",
        'memory': f"{df.memory_usage(deep=True).sum() / 1024:.1f} KB"
    }
    
    # 4. Estatísticas descritivas
    numeric = df.select_dtypes(include=[np.number])
    stats = numeric.describe().round(4)
    
    # Adicionar skew e kurtosis
    stats.loc['skew'] = numeric.skew().round(4)
    stats.loc['kurtosis'] = numeric.kurtosis().round(4)
    
    # 5. Correlações relevantes
    correlations = []
    if len(numeric.columns) > 1:
        corr = numeric.corr()
        for i in range(len(corr.columns)):
            for j in range(i+1, len(corr.columns)):
                r = corr.iloc[i, j]
                if abs(r) > 0.5:
                    correlations.append({
                        'par': f"{corr.columns[i]} × {corr.columns[j]}",
                        'r': round(r, 3),
                        'força': 'Forte' if abs(r) > 0.7 else 'Moderada'
                    })
        correlations.sort(key=lambda x: abs(x['r']), reverse=True)
    
    # 6. Detecção de tendências
    trends = []
    date_cols = df.select_dtypes(include=['datetime64']).columns
    if len(date_cols) == 0:
        # Tentar converter primeira coluna
        try:
            df.iloc[:, 0] = pd.to_datetime(df.iloc[:, 0])
            date_cols = [df.columns[0]]
        except:
            pass
    
    if len(date_cols) > 0:
        from scipy import stats as sp_stats
        for col in numeric.columns[:5]:
            clean = df[col].dropna()
            if len(clean) > 10:
                slope, _, r, p, _ = sp_stats.linregress(range(len(clean)), clean)
                if p < 0.05:
                    direction = '📈 Crescente' if slope > 0 else '📉 Decrescente'
                    trends.append(f"{col}: {direction} (R²={r**2:.3f})")
    
    return {
        'type': dtype,
        'description': description,
        'quality': quality,
        'stats': stats,
        'correlations': correlations[:10],  # Top 10
        'trends': trends
    }
```

---

## Formato de Output Automático

```
══════════════════════════════════════════════════
  CSV ANALYSIS — [nome_arquivo.csv]
══════════════════════════════════════════════════

📊 TIPO DETECTADO: [tipo] — [descrição]

📋 OVERVIEW
  Linhas: X.XXX | Colunas: XX
  Missing: X.X% | Duplicatas: X
  Período: DD/MM/YYYY a DD/MM/YYYY

📈 ESTATÍSTICAS-CHAVE
  [Top 3-5 métricas mais relevantes para o tipo]

🔗 CORRELAÇÕES RELEVANTES
  [Par 1]: r = 0.XXX (forte/moderada)
  [Par 2]: r = 0.XXX (forte/moderada)

📉 TENDÊNCIAS DETECTADAS
  [Variável 1]: 📈 Crescente (R² = 0.XXX)
  [Variável 2]: 📉 Decrescente (R² = 0.XXX)

⚠️ QUALIDADE
  [Issues encontrados ou "✅ Dados limpos"]

💡 PRÓXIMOS PASSOS SUGERIDOS
  - [Sugestão 1 baseada no tipo de dados]
  - [Sugestão 2]
  - [Sugestão 3]

══════════════════════════════════════════════════
```

---

## Exemplos de Uso

- [Usuário envia CSV] → Análise automática sem prompt adicional
- "Resumo rápido desse CSV de preços"
- "O que tem nesse arquivo?"
- "Estatísticas desse dataset de trades"
- "Tem algum padrão nesses dados?"
- "Qualidade desse CSV tá boa?"

---

## Integração com outras skills

- **data-analysis**: CSV Summarizer é o passo 1; data-analysis aprofunda com 6 modos
- **quant-statistics**: Após summarizer, roda ARIMA/GARCH se detectar OHLCV
- **backtesting**: Se detectar trade log, sugere validar com backtest
- **excel-financial**: Exporta análise para Excel formatado
- **equity-research**: Se detectar fundamentals, alimenta relatório de research
