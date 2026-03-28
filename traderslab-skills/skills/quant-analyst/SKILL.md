---
name: quant-analyst
description: "Toolkit completo de analista quantitativo que orquestra todas as skills financeiras disponíveis. Use quando o usuário pedir: análise quant completa, pipeline de research quantitativo, avaliação sistemática de ativo, estratégia quant, risk analytics de portfolio, regime analysis, walk-forward optimization, screening quantitativo, factor investing, ou qualquer workflow que combine múltiplas análises (fundamentalista + técnica + estatística + risco). Funciona como maestro que coordena as demais skills financeiras."
---

# Quant Analyst — Toolkit Integrado de Análise Quantitativa

Skill orquestradora que combina todas as skills financeiras num workflow unificado de análise quantitativa. Baseada no quant analyst agent do VoltAgent/awesome-agent-skills, adaptada para coordenar o ecossistema de skills do Diego.

---

## Quando usar esta skill

- "Análise quant completa da VALE3"
- "Pipeline de research quantitativo para PETR4"
- "Avaliação sistemática: devo comprar WEGE3?"
- "Risk analytics do meu portfolio"
- "Screening quantitativo do IBOV"
- "Factor analysis das ações do meu watchlist"
- Qualquer pedido que exija combinar múltiplas análises

---

## Conceito: Maestro de Skills

Esta skill **não duplica** funcionalidades — ela **orquestra** as demais:

```
┌──────────────────────────────────────────┐
│           QUANT ANALYST (maestro)         │
├──────────────────────────────────────────┤
│                                          │
│  ┌─────────┐  ┌───────────┐  ┌───────┐ │
│  │ equity-  │  │  quant-   │  │ back- │ │
│  │ research │  │ statistics│  │ test  │ │
│  └────┬─────┘  └─────┬─────┘  └───┬───┘ │
│       │              │             │     │
│  ┌────┴─────┐  ┌─────┴─────┐  ┌───┴───┐ │
│  │financial-│  │   data-   │  │ price-│ │
│  │ modeling │  │  analysis │  │action │ │
│  └────┬─────┘  └─────┬─────┘  └───┬───┘ │
│       │              │             │     │
│  ┌────┴─────┐  ┌─────┴─────┐  ┌───┴───┐ │
│  │  excel-  │  │   csv-    │  │aspone │ │
│  │financial │  │summarizer │  │       │ │
│  └──────────┘  └───────────┘  └───────┘ │
│                                          │
│        → OUTPUT INTEGRADO ←              │
└──────────────────────────────────────────┘
```

---

## Pipelines Pré-definidos

### Pipeline 1: RESEARCH COMPLETO (Ativo Individual)

**Trigger**: "Análise completa de [TICKER]"

**Sequência:**
1. **equity-research** → Fundamentals, rating, PT, comps
2. **quant-statistics** → Distribuição de retornos, beta, correlação
3. **price-action** → Leitura gráfica, suportes, tendência
4. **financial-modeling** → DCF/valuation (se pedido)
5. **Síntese** → Resumo integrado com score final

**Output:**
```
══════════════════════════════════════════
  QUANT RESEARCH — [TICKER]
══════════════════════════════════════════

SCORE GERAL: X.X / 10

┌─────────────┬────────┬──────────────┐
│ Dimensão    │ Score  │ Detalhe      │
├─────────────┼────────┼──────────────┤
│ Fundamental │ X.X/10 │ [1 linha]    │
│ Técnico     │ X.X/10 │ [1 linha]    │
│ Quantitativo│ X.X/10 │ [1 linha]    │
│ Risco       │ X.X/10 │ [1 linha]    │
│ Valuation   │ X.X/10 │ [1 linha]    │
└─────────────┴────────┴──────────────┘

DECISÃO: [BUY/HOLD/SELL] — Conviction [Alta/Média/Baixa]
Price Target: R$ XX.XX (+XX.X% upside)
Position Size: X-X% do portfolio
══════════════════════════════════════════
```

**Scoring:**
- Fundamental (0-10): Qualidade dos resultados, crescimento, margens, ROE
- Técnico (0-10): Tendência, momentum, suportes, força relativa
- Quantitativo (0-10): Sharpe, distribuição, estacionariedade
- Risco (0-10): Drawdown, VaR, concentração, liquidez (invertido: risco alto = score baixo)
- Valuation (0-10): Desconto vs fair value, múltiplos vs peers

### Pipeline 2: RISK ANALYTICS (Portfolio)

**Trigger**: "Risk analytics do meu portfolio" ou envia CSV de carteira

**Sequência:**
1. **csv-summarizer** → Detectar e validar dados do portfolio
2. **quant-statistics** → Correlação, VaR, CVaR, drawdown, beta
3. **data-analysis** → EDA + visualizações
4. **Síntese** → Dashboard de risco integrado

**Métricas calculadas:**
- VaR (95%, 99%) — histórico e paramétrico
- CVaR / Expected Shortfall
- Maximum Drawdown (portfolio e por ativo)
- Beta do portfolio vs benchmark
- Correlação média entre posições
- Concentração (HHI, top 5 weight)
- Sharpe, Sortino, Calmar do portfolio
- Stress test: cenários de crise (2008, COVID, Selic 14%)

### Pipeline 3: STRATEGY DEVELOPMENT (Quant Trading)

**Trigger**: "Desenvolve uma estratégia quant para [contexto]"

**Sequência:**
1. **Ideação** → Definir hipótese de alpha
2. **quant-statistics** → Testar hipótese estatisticamente
3. **backtesting** → Backtest com custos realistas
4. **backtesting** (otimização) → Grid search + walk-forward
5. **Síntese** → Viabilidade e próximos passos

**Framework de desenvolvimento:**
```
Ideia → Hipótese → Teste estatístico → Backtest
  → Otimização → Walk-forward → Paper trading → Live
```

### Pipeline 4: SCREENING QUANTITATIVO

**Trigger**: "Screen quantitativo do IBOV" ou "Melhores ações por [critério]"

**Sequência:**
1. Coletar dados de múltiplos ativos (MCP + web)
2. Rankear por critérios quantitativos
3. Filtrar por thresholds
4. Apresentar shortlist

**Critérios de screening disponíveis:**

| Fator | Métrica | Threshold padrão |
|---|---|---|
| Value | P/E < mediana do setor | < percentil 30 |
| Quality | ROE > 15%, DL/EBITDA < 2x | Top quartil |
| Momentum | Retorno 6M > 0, acima da MM200 | Top quartil |
| Low Vol | Vol anualizada < mediana | Bottom quartil |
| Dividend | Yield > Selic/2, payout < 80% | Top quartil |
| Growth | CAGR receita 3Y > 10% | Top quartil |

**Output**: Tabela rankeada + score composto

### Pipeline 5: REGIME ANALYSIS

**Trigger**: "Detecta regime atual do mercado" ou "Em que fase estamos?"

**Sequência:**
1. **quant-statistics** → Clustering de retornos/vol (K-Means, 3 regimes)
2. **price-action** → Leitura do índice (IBOV/SPX)
3. Classificar regime atual
4. Sugerir posicionamento por regime

**Regimes típicos:**
- **Risk-On** (alta retorno, baixa vol): Favor equities, growth, small caps
- **Risk-Off** (baixo retorno, alta vol): Favor bonds, hedge, cash
- **Transição** (retorno misto, vol subindo): Reduzir exposição, proteção

---

## Ferramentas & Dados

Esta skill usa os dados disponíveis via:

1. **Financial Datasets MCP** — Preços, fundamentos, notícias (quando disponível)
2. **Web Search** — Dados complementares, consenso, macro
3. **Upload do usuário** — CSVs, Excel, dados proprietários
4. **Conhecimento de treinamento** — Estimativas quando dados reais indisponíveis

**Regra**: Sempre preferir dados reais > estimativas. Sinalizar `[estimado]` quando usar dados do treinamento.

---

## Formato de Decisão Final

Para qualquer pipeline que resulte em decisão de investimento:

```
╔══════════════════════════════════════════╗
║  QUANT DECISION SUMMARY                 ║
╠══════════════════════════════════════════╣
║                                          ║
║  Ativo: [TICKER] — [Nome]              ║
║  Data: DD/MM/YYYY                       ║
║                                          ║
║  SCORE: X.X / 10                        ║
║  DECISÃO: [BUY/HOLD/SELL]              ║
║  CONVICTION: [Alta/Média/Baixa]         ║
║                                          ║
║  Entry: R$ XX.XX                        ║
║  Target: R$ XX.XX (+XX%)                ║
║  Stop: R$ XX.XX (-XX%)                  ║
║  R:R = X.Xx                             ║
║  Size: X-X% do portfolio                ║
║                                          ║
║  Base: [Fundamento + Técnico + Quant]   ║
║  Risco: [Principal risco em 1 linha]    ║
║                                          ║
║  ⚠️ Análise educacional, não é          ║
║     recomendação de investimento.        ║
╚══════════════════════════════════════════╝
```

---

## Workflow de Execução

### Passo 1: Identificar o pipeline
- Ativo individual → Pipeline 1 (Research Completo)
- Portfolio/carteira → Pipeline 2 (Risk Analytics)
- Estratégia de trading → Pipeline 3 (Strategy Development)
- Lista de ativos → Pipeline 4 (Screening)
- Macro/timing → Pipeline 5 (Regime Analysis)

### Passo 2: Executar skills na sequência
- Chamar cada skill relevante em ordem
- Acumular resultados de cada etapa

### Passo 3: Sintetizar
- Combinar outputs num resumo integrado
- Calcular score composto (se aplicável)
- Gerar decisão final com sizing

### Passo 4: Entregar
- Formato resumido no chat
- Oferecer: Excel, PDF, ou aprofundamento em qualquer dimensão

---

## Exemplos de Uso

- "Análise quant completa da WEGE3 com score"
- "Risk analytics da minha carteira" [upload CSV]
- "Screening: top 10 ações do IBOV por quality + momentum"
- "Desenvolve estratégia de mean reversion para small caps B3"
- "Em que regime o mercado brasileiro está agora?"
- "Compara RENT3 vs MOVI3 em todas as dimensões"
- "Pipeline quantitativo para NVDA: vale a pena entrar?"
- "Factor tilt da minha carteira: estou exposto a quê?"

---

## Integração (usa TODAS as skills)

| Skill | Papel no Pipeline |
|---|---|
| **equity-research** | Análise fundamentalista, rating, comps |
| **quant-statistics** | Testes estatísticos, correlação, VaR |
| **financial-modeling** | DCF, Monte Carlo, cenários |
| **backtesting** | Validação de estratégias, walk-forward |
| **price-action** | Leitura gráfica, suportes, tendência |
| **data-analysis** | EDA de datasets, visualizações |
| **csv-summarizer** | Análise automática de arquivos enviados |
| **excel-financial** | Exportação de resultados para Excel |
| **aspone** | Pipeline de decisão multi-agente |
| **pdf-trading** | Extração de dados de relatórios |
| **tutor-estudos** | Explicação educacional dos conceitos |
