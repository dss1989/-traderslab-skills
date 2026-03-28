---
name: equity-research
description: "Relatório institucional de equity research para ações B3 e americanas. Use sempre que o usuário pedir: análise fundamentalista completa, relatório de research, tese de investimento, valuation comparativo, rating BUY/SELL/HOLD, price target, análise de resultados trimestrais, due diligence, one-pager de empresa, comps (comparable companies), análise setorial, ou avaliação de risco de ação. Gera relatórios estilo Wall Street / sell-side com 8 seções padronizadas."
---

# Equity Research — Relatório Institucional de Análise Fundamentalista

Gera relatórios de equity research com padrão institucional (estilo Goldman Sachs / BTG Pactual / XP Research) para ações B3 e americanas. Framework de 8 seções com rating, price target e sizing.

---

## Quando usar esta skill

- "Analisa a VALE3 pra mim" / "Research da AAPL"
- "Tese de investimento para WEGE3"
- "Relatório fundamentalista da PETR4"
- "Price target da NVDA"
- "Análise de resultado trimestral da ITUB4"
- "Comps do setor de utilities"
- "Due diligence da RENT3"
- "Qual rating você dá pra MGLU3?"
- Qualquer pedido de análise fundamentalista completa de empresa listada

---

## Ferramentas & Fontes de Dados

### Financial Datasets MCP (`financial-datasets`)

| Ferramenta | Dados | Uso |
|---|---|---|
| `get_income_statements` | DRE | Receita, margens, lucro, crescimento |
| `get_balance_sheets` | Balanço | Endividamento, liquidez, patrimônio |
| `get_cash_flow_statements` | DFC | FCO, FCF, capex, dividendos |
| `get_current_stock_price` | Preço | Cotação atual, múltiplos spot |
| `get_historical_stock_prices` | Histórico | Performance, volatilidade, beta |
| `get_company_news` | Notícias | Catalisadores, riscos, sentimento |
| `get_sec_filings` | SEC | 10-K, 10-Q, proxy (empresas US) |

### Web Search

Para dados complementares (ações B3 sem cobertura MCP):
- Resultados trimestrais via RI da empresa
- Consenso de analistas
- Dados setoriais e macro
- Insider trading / recompras

### Quando MCP não estiver disponível

Usar web search + conhecimento de treinamento. Sinalizar dados estimados com `[estimado]` e fontes com `[fonte: ...]`.

---

## Framework de 8 Seções

### 1. EXECUTIVE SUMMARY

Resumo de 3-4 linhas com:
- **Rating**: BUY / HOLD / SELL
- **Conviction**: Alta / Média / Baixa
- **Price target** 12 meses e upside/downside vs preço atual
- **Tese central** em 1 frase

### 2. ANÁLISE FUNDAMENTALISTA

**Resultados recentes:**
- Receita líquida (valor absoluto + crescimento YoY e QoQ)
- EBITDA e margem EBITDA (evolução)
- Lucro líquido e EPS/LPA
- Destaque por segmentos de negócio (se aplicável)
- Comparação vs consenso ("beat" ou "miss")

**Qualidade do lucro:**
- Cash conversion (FCO / Lucro Líquido)
- Capital allocation: capex, dividendos, recompras, M&A
- Working capital trends
- Dívida líquida / EBITDA (alavancagem)

**Para ações B3, incluir:**
- ROIC e ROE (comparar com custo de capital)
- Dividend yield (trailing e forward)
- Payout ratio
- Relação Dívida Líquida / EBITDA vs covenant bancário

### 3. ANÁLISE DE CATALISADORES

**Curto prazo (0-3 meses):**
- Próximo resultado trimestral (data e expectativas)
- Eventos regulatórios / aprovações
- Guidance updates
- Dividendos / JCP / desdobramentos

**Médio prazo (3-12 meses):**
- Novos produtos / expansão geográfica
- M&A pipeline
- Mudanças regulatórias
- Ciclo macro (Selic, câmbio, commodity prices)
- Rotação setorial

**Riscos como catalisadores negativos:**
- Revisão de guidance para baixo
- Perda de market share
- Mudanças tributárias (ex: reforma tributária BR)
- Risco de crédito / refinanciamento

### 4. VALUATION & PRICE TARGET

**Metodologia tripla (triangulação):**

**a) Múltiplos de mercado:**
- P/E (trailing e forward)
- EV/EBITDA
- P/BV (para bancos e seguradoras)
- EV/Receita (para growth)
- PEG ratio (P/E ÷ crescimento esperado)

Comparar com:
- Média histórica do ativo (3-5 anos)
- Peers do setor
- Média do mercado (IBOV ou S&P 500)

**b) DCF implícito:**
- Qual crescimento está precificado?
- DCF reverso: dado o preço atual, qual growth rate o mercado assume?
- Sensibilidade WACC vs growth

**c) Cenários com probabilidade:**

| Cenário | Prob | Preço-alvo | Múltiplo implícito |
|---------|------|-----------|-------------------|
| Bull | 25% | R$ XX | XX.Xx EV/EBITDA |
| Base | 50% | R$ XX | XX.Xx EV/EBITDA |
| Bear | 25% | R$ XX | XX.Xx EV/EBITDA |

**E[Preço]** = soma ponderada

**Consenso de mercado:**
- Price target médio dos analistas
- Range (mín - máx)
- Número de analistas cobrindo
- Distribuição de ratings (Buy/Hold/Sell)

### 5. RISK ASSESSMENT

**Riscos empresa-específicos:**
- Concentração de receita (cliente/produto/geografia)
- Risco de execução
- Governança corporativa
- Litígios e contingências
- Key person risk

**Riscos macro:**
- Taxa de juros (Selic / Fed Funds)
- Câmbio (USD/BRL)
- Commodities (se aplicável)
- Risco político / regulatório
- Risco de liquidez do papel

**Matriz de risco simplificada:**
Para cada risco: Probabilidade (Alta/Média/Baixa) × Impacto (Alto/Médio/Baixo)

**Position sizing sugerido:**
- Conviction Alta → 3-5% do portfolio
- Conviction Média → 1-3% do portfolio
- Conviction Baixa → 0.5-1% do portfolio

### 6. ANÁLISE TÉCNICA (CONTEXTO)

Complemento ao fundamental — usar a skill **price-action** se disponível.

- Tendência primária (alta/baixa/lateral)
- Suportes e resistências principais
- Médias móveis (20, 50, 200)
- Força relativa vs IBOV / S&P 500
- Volume profile / POC

### 7. POSICIONAMENTO SETORIAL

- Performance do setor vs mercado (YTD, 6M, 12M)
- Posição da empresa no setor (líder, challenger, laggard)
- Dinâmica competitiva (5 forças de Porter resumido)
- Market share e tendência
- Comparativo de múltiplos do setor (tabela de comps)

**Tabela de Comps:**
```
Ticker  | Mkt Cap | EV/EBITDA | P/E  | ROE  | Div Yield | Rating
--------|---------|-----------|------|------|-----------|-------
ATIVO   | $XXB    | XX.Xx     | XX.X | XX%  | X.X%      | BUY
Peer 1  | $XXB    | XX.Xx     | XX.X | XX%  | X.X%      | HOLD
Peer 2  | $XXB    | XX.Xx     | XX.X | XX%  | X.X%      | SELL
Média   |         | XX.Xx     | XX.X | XX%  | X.X%      |
```

### 8. SINAIS INSIDER & INSTITUCIONAL

- Compras/vendas de insiders (últimos 6 meses)
- Recompra de ações (programa ativo? volume?)
- Movimentação de fundos (se dados disponíveis)
- Short interest (para ações US)
- Opções: put/call ratio, IV vs HV

---

## Formato de Output

### Relatório Completo (padrão)

```
══════════════════════════════════════════════════
  EQUITY RESEARCH — [NOME DA EMPRESA] ([TICKER])
  Data: DD/MM/YYYY | Setor: [Setor]
══════════════════════════════════════════════════

┌─────────────────────────────────────────────┐
│  RATING: BUY   │  CONVICTION: Alta         │
│  Price Target: R$ XX.XX (USD $XX.XX)       │
│  Preço Atual: R$ XX.XX                     │
│  Upside: +XX.X%                            │
│  Position Size: 3-5%                       │
└─────────────────────────────────────────────┘

1. EXECUTIVE SUMMARY
[3-4 linhas com tese central]

2. ANÁLISE FUNDAMENTALISTA
[Resultados, margens, crescimento, qualidade do lucro]

3. CATALISADORES
[Curto e médio prazo, com timeline]

4. VALUATION & PRICE TARGET
[Múltiplos, cenários bull/base/bear, consenso]

5. RISK ASSESSMENT
[Riscos + matrix + sizing]

6. CONTEXTO TÉCNICO
[Tendência, suportes, resistências, força relativa]

7. POSICIONAMENTO SETORIAL
[Comps, market share, dinâmica competitiva]

8. SINAIS INSIDER
[Compras/vendas, recompras, institucional]

══════════════════════════════════════════════════
⚠️ DISCLAIMER: Este relatório é para fins
   educacionais e analíticos. Não constitui
   recomendação personalizada de investimento.
   Faça sua própria análise antes de investir.
══════════════════════════════════════════════════
```

### One-Pager (versão resumida)

Para respostas rápidas, usar formato compacto:

```
[TICKER] — [RATING] | PT R$ XX | Upside +XX%
Tese: [1 frase]
Resultado: Receita R$ XB (+X% YoY), EBITDA R$ XB (margem XX%)
Valuation: EV/EBITDA XX.Xx (vs hist XX.Xx, setor XX.Xx)
Catalisadores: [2-3 bullets curtos]
Riscos: [2-3 bullets curtos]
Sizing: X-X% do portfolio
```

---

## Workflow de Execução

### Passo 1: Identificar o ativo
- Determinar ticker, mercado (B3 ou US), setor
- Se B3: verificar se tem ADR (análise dual)

### Passo 2: Coletar dados
- **MCP primeiro**: income statements, balance sheets, cash flow, price
- **Web search**: resultados recentes, notícias, consenso analistas
- **Se MCP falhar**: web search completo + dados estimados

### Passo 3: Analisar
- Rodar as 8 seções do framework
- Calcular múltiplos e comparar com peers
- Definir cenários e probabilidades
- Atribuir rating e conviction

### Passo 4: Apresentar
- Formato completo por padrão
- One-pager se pedido rápido ou chat informal
- Oferecer: "Quer que eu aprofunde alguma seção?" ou "Quer o modelo em Excel?"

---

## Regras de Rating

| Critério | BUY | HOLD | SELL |
|----------|-----|------|------|
| Upside vs PT | > +15% | -5% a +15% | < -5% |
| Qualidade do negócio | Moat forte | Adequado | Deteriorando |
| Momentum de resultados | Acelerando | Estável | Desacelerando |
| Valuation vs histórico | Desconto | Justo | Prêmio excessivo |
| Risk/reward | Assimétrico positivo | Equilibrado | Assimétrico negativo |

**Conviction:**
- **Alta**: 3+ critérios fortemente a favor + catalisador claro
- **Média**: Maioria a favor mas com incertezas relevantes
- **Baixa**: Marginal, depende de variáveis difíceis de prever

---

## Exemplos de Uso

- "Research completo da VALE3"
- "One-pager da WEGE3"
- "Análise de resultado do 4T24 da ITUB4"
- "Comps do setor bancário brasileiro"
- "NVDA: BUY, HOLD ou SELL?"
- "Compara RENT3 vs MOVI3 fundamentalmente"
- "Tese de investimento para MELI"
- "Due diligence da ELET3 para position de longo prazo"
- "Qual o upside da PETR4 nos cenários bull/base/bear?"

---

## Integração com outras skills

- **financial-modeling**: Aprofunda valuation com DCF completo, Monte Carlo
- **quant-statistics**: Valida beta, correlação, distribuição de retornos
- **aspone**: Alimenta o Agente 4 (Fundamentalista) com dados estruturados
- **price-action**: Seção 6 (Contexto Técnico) usa leitura gráfica detalhada
- **pdf-trading**: Extrai dados de relatórios de RI para alimentar a análise
