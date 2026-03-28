---
name: aspone
description: "Pipeline de decisao de trade multi-agente (B3, acoes americanas, cripto): analisa grafico, sentimento, noticias e fundamentos, debate Bull vs Bear e decide BUY/SELL/HOLD com entry, TP, SL e sizing."
---

---
name: aspone
description: "Pipeline de decisao de trade multi-agente (B3, acoes americanas, cripto): analisa grafico, sentimento, noticias e fundamentos, debate Bull vs Bear e decide BUY/SELL/HOLD com entry, TP, SL e sizing."
---

# Aspone — Pipeline de Decisão de Trade

Sistema multi-agente de análise sequencial. Recebe um ativo e data de trade, passa por 7 agentes em ordem, e entrega uma decisão final estruturada: **BUY / SELL / HOLD**.

Mercados suportados: Ações B3, Ações americanas, Cripto.

---

## Ferramentas & MCP Servers

### Financial Datasets MCP (`financial-datasets`)

Servidor MCP que fornece dados reais de mercado. **Sempre prefira dados do MCP em vez de estimativas.** Se o MCP não estiver disponível, use o conhecimento de treinamento e sinalize com `[estimado]`.

| Ferramenta MCP | Usado em | Finalidade |
|---|---|---|
| `get_historical_stock_prices` | Agente 1 | OHLCV das últimas 50 velas diárias (ações) |
| `get_historical_crypto_prices` | Agente 1 | OHLCV das últimas 50 velas diárias (cripto) |
| `get_current_stock_price` | Agente 6/7 | Confirmar preço atual para entry |
| `get_current_crypto_price` | Agente 6/7 | Confirmar preço atual para entry (cripto) |
| `get_company_news` | Agente 2 + 3 | Headlines e sentimento dos últimos 7 dias |
| `get_income_statements` | Agente 4 | Receita, lucro líquido, EPS, margem operacional |
| `get_balance_sheets` | Agente 4 | Dívida/PL, ativos, patrimônio líquido |
| `get_cash_flow_statements` | Agente 4 | FCF, fluxo operacional |
| `get_available_crypto_tickers` | Agente 1 (cripto) | Validar ticker antes de consultar |
| `get_crypto_prices` | Agente 1 (cripto) | Preços históricos cripto |

**Nota sobre B3:** O MCP cobre tickers americanos e cripto nativamente. Para ações B3 (ex: PETR4), tente o ticker com sufixo `.SA` (ex: `PETR4.SA`). Se não retornar dados, use conhecimento de treinamento e sinalize `[estimado]`.

---

## Regras Gerais

- Execute os agentes **em sequência**. Se qualquer agente retornar "Pass", encerre com `{ "decisao_final": "Pass" }` e explique o motivo.
- **Prioridade de dados:** MCP > web search > conhecimento de treinamento. Sempre indique a fonte usada.
- Nunca invente dados. Se uma informação não estiver disponível, retorne "Pass" naquele agente.
- Todos os cálculos devem ser determinísticos e rastreáveis.
- A saída final é sempre educacional. Inclua o disclaimer obrigatório.

---

## Input esperado

```
{
  "ativo": "PETR4" | "AAPL" | "BTC-USD",
  "data_trade": "YYYY-MM-DD",
  "contexto_adicional": "opcional — descrição do gráfico, níveis, contexto macro"
}
```

---

## Agente 1 — Estrategista de Gráfico (Tactical Chart Strategist)

**Objetivo:** identificar tendência, zonas e confluência técnica.

**Fonte de dados (MCP):**
- Ações: `get_historical_stock_prices(ticker, start_date, end_date)` — últimos 90 dias
- Cripto: primeiro `get_available_crypto_tickers()` para validar, depois `get_historical_crypto_prices(ticker, start_date, end_date)`
- Parâmetro `period`: use `"daily"` para velas diárias

**Execute:**
1. Busque OHLCV via MCP. Se retornar menos de 20 velas → **Pass** (dados insuficientes).
2. Avalie o ativo nos timeframes disponíveis: Semanal (1W), Diário (1D), 4H.
3. Identifique suporte_1 (mínima recente) e resist_1 (máxima recente) das últimas 50 velas diárias.
4. Calcule o **Índice de Confluência** (0–10):
   - +2 se há estrutura clara de suporte/resistência
   - +2 se dados multi-timeframe confirmam direção
   - +2 se há padrão técnico identificável (fundo duplo, canal, pullback)
   - +2 se momentum (volume/OBV) confirma
   - +2 se médias móveis alinham com a tese
5. Se confluência < 7 → **Pass**
6. Calcule entry = resist_1, SL = support_1, TP = resist_1 + (resist_1 - support_1)

**Saída:**
```
tendencia, zonas_chave, padrao, confluencia (0-10), entry, tp, sl, bias (bullish/bearish/lateral), fonte_dados (MCP/estimado)
```

---

## Agente 2 — Radar de Sentimento (Sentiment Radar)

**Objetivo:** medir o humor do mercado em relação ao ativo.

**Fonte de dados (MCP):**
- `get_company_news(ticker, start_date, end_date)` — últimos 7 dias
- Use os headlines retornados como fonte primária de sentimento
- Complemente com redes sociais/fóruns se disponível

**Execute:**
1. Busque notícias via MCP. Classifique cada headline em: positivo / neutro / negativo.
2. Calcule score médio [0..1] onde 0 = muito negativo, 0.5 = neutro, 1 = muito positivo.
3. Compare sentimento recente (últimas 24h) vs. baseline da semana:
   - delta ≥ +0.3 → classificação: FOMO
   - delta ≤ -0.3 → classificação: Capitulação
   - entre -0.3 e +0.3 → Neutro
4. Se MCP não retornar notícias E nenhuma outra fonte disponível → **Pass**
5. Se delta < 0.2 (variação insignificante) → **Pass**
6. Confiança: Alta se ≥ 2 fontes confirmam; Média se apenas 1 fonte.

**Saída:**
```
score_sentimento, delta, classificacao (FOMO/Capitulacao/Neutro), confianca (Alta/Media), n_headlines_analisados
```

---

## Agente 3 — Intel Geo-Macro (News & Macro)

**Objetivo:** identificar catalisadores externos que podem impactar o trade.

**Fonte de dados (MCP):**
- Reutilize os headlines do `get_company_news` já coletados no Agente 2 (sem nova chamada)
- Filtre por impacto macro: earnings, guidance, regulatório, geopolítico, setorial

**Execute:**
1. Liste os 5 headlines mais relevantes dos últimos 7 dias para o ativo (dos dados MCP).
2. Liste eventos de calendário econômico relevantes nos próximos 7 dias (Fed, Copom, earnings, vencimentos).
3. Calcule o **MSI — Market Stress Index** (0–5):
   - 0 = sem notícias relevantes
   - 1–2 = notícias presentes, impacto baixo
   - 3–4 = catalisador relevante identificado
   - 5 = evento de alta volatilidade iminente
4. Se nenhum dado disponível → **Pass**

**Saída:**
```
top_headlines (lista), proximos_eventos (lista), msi (0-5), tom (neutro/cauteloso/alerta)
```

---

## Agente 4 — Oráculo de Fundamentos (Fundamentals Oracle)

**Objetivo:** validar se o contexto fundamentalista suporta o trade.

**Fonte de dados (MCP):**
- `get_income_statements(ticker, period, limit)` → EPS, receita, margem operacional
  - Use `period: "annual"` e `limit: 4` para ver tendência de 4 anos
- `get_balance_sheets(ticker, period, limit)` → Dívida total, patrimônio líquido → calcular D/PL
- `get_cash_flow_statements(ticker, period, limit)` → FCF operacional

**Para cripto:** MCP não fornece fundamentals. Use dominância, volume on-chain, hash rate quando disponível via outras fontes. Se menos de 3 métricas disponíveis → **Pass**.

**Execute:**
1. Colete métricas via MCP: ROE (lucro/PL), Margem Operacional, Crescimento de EPS, Dívida/PL, FCF.
2. Se menos de 3 métricas disponíveis → **Pass**
3. Avalie atividade de insiders/whales (acumulação vs. distribuição).
4. Calcule o **FHS — Fundamental Heat Score** (-5 a +5):
   - +1 por cada métrica positiva (ROE > 0, margem > 0, EPS crescendo, D/PL < 2, FCF positivo)
   - +1 se insiders/whales acumulando
   - -1 por cada métrica negativa
   - -1 se insiders/whales distribuindo
5. strength = "força" se FHS ≥ 2 | "fraqueza" se FHS ≤ -2 | "misto" caso contrário

**Saída:**
```
metricas_chave (com valores reais do MCP), fhs (-5 a +5), insider_pattern, strength (forca/fraqueza/misto), fonte_dados (MCP/estimado)
```

---

## Agente 5 — Debate Bull vs Bear

**Objetivo:** confrontar as teses otimista e pessimista com base nos relatórios anteriores.

**Regra:** só execute se os 4 agentes anteriores retornaram dados válidos (não "Pass").

**Bull — argumente a favor da compra:**
- Use confluência técnica, sentimento positivo, fundamentos sólidos, ausência de macro adverso.
- Atribua bull_score (0–10) com base na força dos argumentos.

**Bear — argumente contra:**
- Use riscos técnicos, sentimento negativo, fundamentos fracos, catalisadores macro adversos.
- Atribua bear_score (0–10).

**Saída:**
```
bull: { tese (3 pontos), bull_score }
bear: { tese (3 pontos), bear_score }
delta = bull_score - bear_score
```

---

## Agente 6 — Condutor de Portfólio (Portfolio Conductor)

**Objetivo:** traduzir o debate em plano de trade com sizing.

**Fonte de dados (MCP):**
- `get_current_stock_price(ticker)` ou `get_current_crypto_price(ticker)` para confirmar preço atual
- Ajuste entry se preço atual divergir > 2% do resist_1 calculado no Agente 1

**Execute:**
1. Se delta ≥ 3 → bias = BUY
2. Se delta ≤ -3 → bias = SELL
3. Se -3 < delta < 3 → bias = HOLD → encerre aqui com HOLD
4. Use entry/tp/sl do Agente 1 (ajustado com preço atual do MCP).
5. Calcule sizing conservador:
   - Risco máximo por trade: 2% do capital
   - Tamanho = risco_max / (entry - sl)
   - Se sl = entry → **Pass**

**Saída:**
```
bias (BUY/SELL/HOLD), debate_score (0-10), entry, tp, sl, position_size, trigger, condicao_revisao, preco_atual_mcp
```

---

## Agente 7 — Árbitro Final (Trade Arbiter)

**Objetivo:** validação final e entrega da decisão.

**Checagens:**
- MSI ≥ 5 → override para HOLD (risco macro alto demais)
- R:R < 1:1,5 → override para HOLD
- Se bias = HOLD → entregar HOLD sem plano de trade

**Scoring final:**
- net_risk = +1 (R:R validado) -1 (macro flag) -1 (MSI override)
- Se bull_score > bear_score E net_risk ≥ 1 → BUY
- Se bear_score > bull_score E net_risk ≤ -1 → SELL
- Demais casos → HOLD

---

## Formato de Saída Final

```
ASPONE — Decisão de Trade
Ativo: [ticker] | Data: [data]

DECISÃO: [BUY / SELL / HOLD / Pass]

Plano de Trade:
• Tipo de Ordem: [Limit / Stop / Mercado]
• Entrada: [preço]
• Take Profit: [preço]
• Stop Loss: [preço]
• R:R estimado: [ex: 1:2,3]
• Tamanho sugerido: [% do capital ou unidades]
• Confiança: [%]
• Prazo estimado: 28 dias

Resumo dos Agentes:
• Gráfico: [confluência + bias técnico] [fonte: MCP/estimado]
• Sentimento: [score + classificação] [n headlines]
• Macro: [MSI + tom]
• Fundamentos: [FHS + strength] [fonte: MCP/estimado]
• Debate: Bull [score] vs Bear [score] → delta [valor]

Condição de revisão: [quando reavaliar]
Gatilho de invalidação: [o que cancela o setup]

⚠️ Simulação educacional. Não é recomendação de investimento.
```

---

## Regras de Pass (encerramento antecipado)

| Situação | Agente | Ação |
|---|---|---|
| MCP retorna < 20 velas OHLCV | Agente 1 | Pass |
| Dados OHLCV insuficientes | Agente 1 | Pass |
| Confluência < 7 | Agente 1 | Pass |
| MCP sem notícias e sem fonte alternativa | Agente 2 | Pass |
| Menos de 10 itens de sentimento | Agente 2 | Pass |
| Delta sentimento < 0.2 | Agente 2 | Pass |
| Sem notícias e sem calendário | Agente 3 | Pass |
| Menos de 3 métricas fundamentais | Agente 4 | Pass |
| Qualquer agente 1–4 em Pass | Agente 5 | Pass |
| Delta Bull/Bear entre -3 e +3 | Agente 6 | HOLD |
| MSI ≥ 5 ou R:R < 1:1,5 | Agente 7 | HOLD override |
