---
name: data-analysis
description: "Assistente de análise de dados financeiros end-to-end com 6 modos especializados: exploração, visualização, código, relatório, qualidade e hipóteses. Use sempre que o usuário enviar um dataset (CSV, Excel, JSON), pedir análise exploratória de dados, EDA, limpeza de dados, visualização de dados, geração de código Python/R para análise, relatório analítico, validação de qualidade de dados, ou teste de hipótese sobre dados de mercado, portfolio, trades ou operacional. Funciona para qualquer dataset financeiro: preços, retornos, fundamentos, trades, carteiras."
---

# Data Analysis Assistant — Análise de Dados Financeiros End-to-End

Plataforma de análise de dados baseada em 6 modos especializados que cobrem o ciclo completo: da validação dos dados ao insight acionável. Adaptada do framework liangdabiao/claude-data-analysis para contexto financeiro.

---

## Quando usar esta skill

- Usuário envia um **CSV, Excel ou JSON** com dados financeiros
- Pedido de **EDA** (Análise Exploratória de Dados)
- "Analisa esse dataset pra mim"
- "Limpa e valida esses dados"
- "Gera gráficos desses dados"
- "Cria um relatório com insights desse dataset"
- "Código Python para analisar esses retornos"
- "Testa se existe correlação entre X e Y"
- Qualquer trabalho com dados tabulares financeiros

---

## 6 Modos de Análise

O workflow completo passa por todos os 6 modos em sequência. O usuário também pode pedir modos específicos isoladamente.

### Modo 1: DATA EXPLORER (Exploração e Descoberta)

**Objetivo**: Entender a estrutura, distribuição e padrões nos dados.

**Executa automaticamente:**

```python
import pandas as pd
import numpy as np

def explore_data(df):
    """EDA completo para dados financeiros"""
    report = {}
    
    # 1. Estrutura
    report['shape'] = f"{df.shape[0]} linhas × {df.shape[1]} colunas"
    report['dtypes'] = df.dtypes.value_counts().to_dict()
    report['memory'] = f"{df.memory_usage(deep=True).sum() / 1024:.1f} KB"
    
    # 2. Missing values
    missing = df.isnull().sum()
    report['missing'] = missing[missing > 0].to_dict()
    report['missing_pct'] = (missing[missing > 0] / len(df) * 100).round(2).to_dict()
    
    # 3. Estatísticas descritivas (numéricos)
    numeric_cols = df.select_dtypes(include=[np.number]).columns
    report['describe'] = df[numeric_cols].describe().round(4)
    
    # 4. Correlação top (pares com |r| > 0.7)
    if len(numeric_cols) > 1:
        corr = df[numeric_cols].corr()
        pairs = []
        for i in range(len(corr.columns)):
            for j in range(i+1, len(corr.columns)):
                r = corr.iloc[i, j]
                if abs(r) > 0.7:
                    pairs.append((corr.columns[i], corr.columns[j], round(r, 3)))
        report['high_corr_pairs'] = pairs
    
    # 5. Outliers (IQR method)
    outliers = {}
    for col in numeric_cols:
        Q1 = df[col].quantile(0.25)
        Q3 = df[col].quantile(0.75)
        IQR = Q3 - Q1
        n_out = ((df[col] < Q1 - 1.5*IQR) | (df[col] > Q3 + 1.5*IQR)).sum()
        if n_out > 0:
            outliers[col] = n_out
    report['outliers'] = outliers
    
    # 6. Detecção de tipo de dataset financeiro
    col_lower = [c.lower() for c in df.columns]
    if any(x in col_lower for x in ['close', 'open', 'high', 'low', 'adj close']):
        report['type'] = 'OHLCV / Preços de mercado'
    elif any(x in col_lower for x in ['return', 'retorno', 'pnl', 'rendimento']):
        report['type'] = 'Retornos / Performance'
    elif any(x in col_lower for x in ['ticker', 'symbol', 'ativo', 'weight', 'peso']):
        report['type'] = 'Portfolio / Carteira'
    elif any(x in col_lower for x in ['revenue', 'receita', 'ebitda', 'lucro']):
        report['type'] = 'Dados fundamentalistas'
    elif any(x in col_lower for x in ['entry', 'exit', 'stop', 'target', 'side']):
        report['type'] = 'Trade log / Operações'
    else:
        report['type'] = 'Dados genéricos'
    
    return report
```

**Output**: Resumo estruturado com shape, tipos, missing, distribuições, correlações fortes, outliers e tipo detectado.

---

### Modo 2: VISUALIZATION SPECIALIST (Gráficos e Charts)

**Objetivo**: Criar visualizações profissionais e informativas.

**Charts automáticos por tipo de dataset:**

| Tipo de Dataset | Charts Gerados |
|---|---|
| OHLCV / Preços | Candlestick, volume, médias móveis, retornos |
| Retornos | Histograma, QQ-plot, rolling vol, equity curve |
| Portfolio | Alocação (pie), performance por ativo, correlação heatmap |
| Fundamentalista | Barras de crescimento, margens por período, waterfall |
| Trade log | Win/loss distribution, equity curve, P&L por mês |
| Genérico | Distribuições, scatter matrix, time series |

```python
import matplotlib.pyplot as plt
import seaborn as sns

def auto_visualize(df, dataset_type, output_dir='.'):
    """Gera charts automáticos baseado no tipo de dados"""
    plt.style.use('seaborn-v0_8-whitegrid')
    charts = []
    
    numeric = df.select_dtypes(include=[np.number])
    
    # 1. Distribuições (sempre)
    n_cols = min(len(numeric.columns), 6)
    if n_cols > 0:
        fig, axes = plt.subplots(2, 3, figsize=(15, 8))
        for idx, col in enumerate(numeric.columns[:6]):
            ax = axes.flatten()[idx]
            df[col].hist(ax=ax, bins=30, edgecolor='black', alpha=0.7)
            ax.set_title(col, fontsize=10)
        plt.suptitle('Distribuições', fontsize=14, fontweight='bold')
        plt.tight_layout()
        path = f'{output_dir}/distributions.png'
        plt.savefig(path, dpi=150, bbox_inches='tight')
        plt.close()
        charts.append(path)
    
    # 2. Correlação (se >2 colunas numéricas)
    if len(numeric.columns) > 2:
        fig, ax = plt.subplots(figsize=(10, 8))
        mask = np.triu(np.ones_like(numeric.corr(), dtype=bool))
        sns.heatmap(numeric.corr(), mask=mask, annot=True, fmt='.2f',
                    cmap='RdYlGn', center=0, ax=ax, square=True)
        plt.title('Correlação', fontsize=14, fontweight='bold')
        plt.tight_layout()
        path = f'{output_dir}/correlation.png'
        plt.savefig(path, dpi=150, bbox_inches='tight')
        plt.close()
        charts.append(path)
    
    # 3. Time series (se tem coluna temporal)
    date_cols = df.select_dtypes(include=['datetime64']).columns
    if len(date_cols) > 0:
        fig, ax = plt.subplots(figsize=(14, 5))
        for col in numeric.columns[:5]:
            ax.plot(df[date_cols[0]], df[col], label=col, linewidth=1)
        ax.legend()
        ax.set_title('Séries Temporais', fontsize=14, fontweight='bold')
        plt.tight_layout()
        path = f'{output_dir}/timeseries.png'
        plt.savefig(path, dpi=150, bbox_inches='tight')
        plt.close()
        charts.append(path)
    
    return charts
```

---

### Modo 3: CODE GENERATOR (Geração de Código)

**Objetivo**: Gerar código Python pronto para uso que o usuário pode adaptar.

**Tipos de código que gera:**

| Solicitação | Código gerado |
|---|---|
| Data cleaning | pandas pipeline de limpeza (missing, tipos, outliers) |
| Feature engineering | Criação de features (returns, rolling, lags, ratios) |
| Statistical analysis | scipy/statsmodels (testes, regressão, ANOVA) |
| ML pipeline | scikit-learn (train/test, modelo, avaliação) |
| Visualization | matplotlib/seaborn (charts customizados) |
| Export | Exportação para CSV, Excel, JSON formatado |

**Regras para código gerado:**
1. Sempre incluir imports no topo
2. Usar funções com docstrings
3. Incluir tratamento de erros
4. Adicionar comentários explicativos
5. Código deve rodar standalone (copiar e colar)

---

### Modo 4: REPORT WRITER (Relatório Analítico)

**Objetivo**: Produzir relatório narrativo com insights e recomendações.

**Estrutura do relatório:**

```
═══════════════════════════════════════════
  DATA ANALYSIS REPORT
  Dataset: [nome do arquivo]
  Data: DD/MM/YYYY
═══════════════════════════════════════════

1. VISÃO GERAL
   - Descrição do dataset
   - Período coberto
   - Qualidade dos dados

2. DESCOBERTAS PRINCIPAIS
   - Insight 1: [descrição + evidência quantitativa]
   - Insight 2: [descrição + evidência quantitativa]
   - Insight 3: [descrição + evidência quantitativa]

3. PADRÕES IDENTIFICADOS
   - Tendências temporais
   - Correlações relevantes
   - Anomalias detectadas

4. RISCOS E LIMITAÇÕES
   - Qualidade dos dados
   - Vieses potenciais
   - Limitações da análise

5. RECOMENDAÇÕES
   - Ação 1 baseada nos dados
   - Ação 2 baseada nos dados
   - Análises adicionais sugeridas

═══════════════════════════════════════════
```

**Formatos de output**: Markdown (chat), PDF (via skill pdf), DOCX (via skill docx)

---

### Modo 5: QUALITY ASSURANCE (Validação de Dados)

**Objetivo**: Garantir integridade e confiabilidade dos dados antes da análise.

```python
def quality_check(df):
    """Checagem completa de qualidade de dados"""
    issues = []
    warnings = []
    
    # 1. Duplicatas
    n_dup = df.duplicated().sum()
    if n_dup > 0:
        issues.append(f"⚠️ {n_dup} linhas duplicadas ({n_dup/len(df):.1%})")
    
    # 2. Missing values
    for col in df.columns:
        pct_missing = df[col].isnull().mean()
        if pct_missing > 0.5:
            issues.append(f"❌ {col}: {pct_missing:.1%} missing (>50%)")
        elif pct_missing > 0.1:
            warnings.append(f"⚠️ {col}: {pct_missing:.1%} missing")
    
    # 3. Tipos inconsistentes
    for col in df.columns:
        if df[col].dtype == 'object':
            try:
                pd.to_numeric(df[col].dropna())
                warnings.append(f"⚠️ {col}: parece numérico mas está como texto")
            except:
                pass
    
    # 4. Datas fora de ordem (se temporal)
    date_cols = df.select_dtypes(include=['datetime64']).columns
    for col in date_cols:
        if not df[col].is_monotonic_increasing:
            warnings.append(f"⚠️ {col}: datas não estão em ordem crescente")
    
    # 5. Valores negativos inesperados (preços, volumes)
    for col in df.columns:
        col_lower = col.lower()
        if any(x in col_lower for x in ['price', 'close', 'volume', 'preco', 'quantidade']):
            n_neg = (df[col] < 0).sum()
            if n_neg > 0:
                issues.append(f"❌ {col}: {n_neg} valores negativos inesperados")
    
    # 6. Outliers extremos (>5 desvios)
    for col in df.select_dtypes(include=[np.number]).columns:
        z_scores = np.abs((df[col] - df[col].mean()) / df[col].std())
        n_extreme = (z_scores > 5).sum()
        if n_extreme > 0:
            warnings.append(f"⚠️ {col}: {n_extreme} outliers extremos (>5σ)")
    
    # Score de qualidade
    total_checks = 6
    passed = total_checks - len(issues)
    score = passed / total_checks * 100
    
    return {
        'score': f"{score:.0f}%",
        'issues': issues,
        'warnings': warnings,
        'rows': len(df),
        'cols': len(df.columns),
        'duplicates': n_dup,
        'total_missing': df.isnull().sum().sum()
    }
```

**Ações automáticas sugeridas:**
- Missing < 5% → drop rows
- Missing 5-20% → imputar (mediana para numérico, moda para categórico)
- Missing > 50% → drop coluna
- Duplicatas → remover
- Tipos errados → converter

---

### Modo 6: HYPOTHESIS GENERATOR (Insights e Hipóteses)

**Objetivo**: Sugerir hipóteses testáveis e identificar padrões não óbvios.

**Para dados financeiros, testa automaticamente:**

```python
from scipy import stats

def auto_hypotheses(df):
    """Gera e testa hipóteses sobre dados financeiros"""
    results = []
    numeric = df.select_dtypes(include=[np.number])
    
    # 1. Normalidade de retornos
    for col in numeric.columns:
        if 'return' in col.lower() or 'retorno' in col.lower():
            stat, p = stats.jarque_bera(df[col].dropna())
            results.append({
                'hipótese': f"Retornos de {col} seguem distribuição normal",
                'teste': 'Jarque-Bera',
                'p_value': p,
                'resultado': 'Rejeita H0 (não-normal)' if p < 0.05 else 'Não rejeita H0'
            })
    
    # 2. Correlação entre pares
    for i, col1 in enumerate(numeric.columns):
        for col2 in numeric.columns[i+1:]:
            r, p = stats.pearsonr(df[col1].dropna(), df[col2].dropna())
            if abs(r) > 0.5:  # Só reporta correlações relevantes
                results.append({
                    'hipótese': f"Existe correlação entre {col1} e {col2}",
                    'teste': 'Pearson',
                    'r': round(r, 3),
                    'p_value': p,
                    'resultado': f"r={r:.3f}, {'significativo' if p < 0.05 else 'não significativo'}"
                })
    
    # 3. Diferença entre grupos (se categórica presente)
    cat_cols = df.select_dtypes(include=['object', 'category']).columns
    for cat_col in cat_cols:
        groups = df[cat_col].unique()
        if 2 <= len(groups) <= 5:
            for num_col in numeric.columns[:3]:  # Top 3 numéricas
                group_data = [df[df[cat_col] == g][num_col].dropna() for g in groups]
                if all(len(g) > 5 for g in group_data):
                    if len(groups) == 2:
                        stat, p = stats.mannwhitneyu(*group_data)
                        test = 'Mann-Whitney U'
                    else:
                        stat, p = stats.kruskal(*group_data)
                        test = 'Kruskal-Wallis'
                    results.append({
                        'hipótese': f"{num_col} difere entre grupos de {cat_col}",
                        'teste': test,
                        'p_value': p,
                        'resultado': 'Diferença significativa' if p < 0.05 else 'Sem diferença significativa'
                    })
    
    # 4. Tendência temporal
    date_cols = df.select_dtypes(include=['datetime64']).columns
    if len(date_cols) > 0:
        for col in numeric.columns[:3]:
            slope, intercept, r, p, se = stats.linregress(
                range(len(df[col].dropna())), df[col].dropna()
            )
            if p < 0.05:
                direction = 'crescente' if slope > 0 else 'decrescente'
                results.append({
                    'hipótese': f"{col} tem tendência temporal",
                    'teste': 'Regressão linear',
                    'p_value': p,
                    'resultado': f"Tendência {direction} (slope={slope:.4f}, R²={r**2:.3f})"
                })
    
    return results
```

---

## Workflow Completo (Automático)

Quando o usuário envia um dataset sem especificar o modo:

```
1. QUALITY ASSURANCE → Validar dados, reportar problemas
2. DATA EXPLORER → EDA completo, estatísticas, padrões
3. VISUALIZATION → Charts automáticos por tipo de dados
4. HYPOTHESIS → Testes estatísticos e hipóteses
5. REPORT → Resumo narrativo com insights
6. CODE → Oferecer código para análises adicionais
```

**Pergunta ao final**: "Quer que eu aprofunde algum insight? Gere código para análise específica? Exporte como relatório PDF/Excel?"

---

## Exemplos de Uso

- "Analisa esse CSV de preços da minha carteira" [upload CSV]
- "EDA completo nesse dataset de trades"
- "Valida a qualidade desses dados antes de analisar"
- "Gera visualizações desses retornos mensais"
- "Código Python para limpar esse dataset"
- "Relatório de insights sobre esses dados de vendas"
- "Testa hipóteses: retornos são normais? Existe sazonalidade?"
- "Dashboard com os principais gráficos desse portfolio"

---

## Integração com outras skills

- **quant-statistics**: Análise aprofundada pós-EDA (ARIMA, GARCH, PCA)
- **backtesting**: Valida dataset de preços antes de rodar backtest
- **equity-research**: Analisa dataset de fundamentos para relatório de research
- **financial-modeling**: Prepara dados para input de modelagem DCF/Monte Carlo
- **xlsx skill**: Exporta análise para Excel com charts e formatação
- **pdf skill**: Gera relatório PDF profissional com os resultados
