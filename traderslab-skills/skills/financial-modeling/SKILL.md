---
name: financial-modeling
description: "Suite completa de modelagem financeira: DCF, Monte Carlo, análise de sensibilidade, cenários e LBO. Use sempre que o usuário pedir valuation, modelagem financeira, projeção de fluxo de caixa, simulação de cenários, análise de aquisição, cálculo de WACC, valor justo, preço-alvo por fundamentos, modelo de 3 demonstrações, ou qualquer análise quantitativa de investimento. Funciona para ações B3, americanas e projetos de investimento."
---

# Financial Modeling Suite

Kit completo de modelagem financeira para análise de investimentos, valuation e avaliação de risco usando metodologias institucionais (investment banking / private equity).

---

## Quando usar esta skill

- Pedidos de **valuation / valor justo** de empresas (B3 ou EUA)
- Construção de **modelo DCF** (Fluxo de Caixa Descontado)
- **Simulação Monte Carlo** para risco e incerteza
- **Análise de sensibilidade** (tornado charts, data tables)
- **Cenários** (bull / base / bear com probabilidades)
- **Modelos LBO** (leveraged buyout, IRR, MOIC)
- **M&A** (accretion/dilution, sinergias)
- **Project finance** (infraestrutura, energia, real estate)
- Construção de **modelo de 3 demonstrações** (DRE, Balanço, DFC)

---

## Ferramentas & MCP Servers

### Financial Datasets MCP (`financial-datasets`)

Sempre tente usar dados reais do MCP antes de estimar.

| Ferramenta MCP | Uso | Finalidade |
|---|---|---|
| `get_income_statements` | DRE | Receita, margens, lucro líquido |
| `get_balance_sheets` | Balanço | Ativos, passivos, patrimônio |
| `get_cash_flow_statements` | DFC | FCO, FCF, capex, dividendos |
| `get_current_stock_price` | Valuation | Preço atual para múltiplos |
| `get_historical_stock_prices` | Projeções | Séries históricas de preço |
| `get_company_news` | Cenários | Notícias recentes para contexto |
| `get_sec_filings` | Due diligence | Filings SEC (empresas US) |

Se o MCP não estiver disponível, use web search + conhecimento de treinamento e sinalize com `[estimado]`.

### Ferramentas de criação de arquivo

- Use a skill **xlsx** (`/mnt/skills/public/xlsx/SKILL.md`) para gerar planilhas Excel com fórmulas reais
- Use a skill **pdf** (`/mnt/skills/public/pdf/SKILL.md`) para relatórios em PDF
- Use a skill **pptx** (`/mnt/skills/public/pptx/SKILL.md`) para apresentações de valuation

---

## Capacidades Centrais

### 1. Discounted Cash Flow (DCF)

**Workflow completo:**

1. **Coletar dados históricos** (3-5 anos): receita, EBITDA, margens, capex, capital de giro
2. **Projetar fluxos futuros** (5-10 anos):
   - Crescimento de receita (top-down ou bottom-up)
   - Projeção de margens operacionais
   - Capex como % da receita
   - Variação de capital de giro
3. **Calcular FCFF** (Free Cash Flow to Firm):
   ```
   FCFF = EBIT × (1 - tax rate) + D&A - Capex - Δ Capital de Giro
   ```
4. **Determinar WACC**:
   ```
   WACC = (E/V) × Ke + (D/V) × Kd × (1 - t)
   Ke = Rf + β × (Rm - Rf) + Country Risk Premium (para B3)
   ```
   - Para Brasil: incluir prêmio de risco-país (EMBI+) e ajuste de inflação se modelo em BRL
   - Para EUA: usar Treasury 10Y como risk-free
5. **Calcular Valor Terminal** (dois métodos):
   - **Perpetuidade com crescimento**: TV = FCF_final × (1+g) / (WACC - g)
   - **Múltiplo de saída**: TV = EBITDA_final × EV/EBITDA múltiplo
6. **Enterprise Value → Equity Value**:
   ```
   EV = Σ FCF/(1+WACC)^t + TV/(1+WACC)^n
   Equity Value = EV - Dívida Líquida + Participações + Caixa
   Preço-alvo = Equity Value / Ações em circulação
   ```
7. **Validar**: comparar com múltiplos de mercado (EV/EBITDA, P/E, P/BV)

**Parâmetros padrão Brasil (B3):**
- Risk-free: Selic ou NTN-B longa
- Beta: regressão vs IBOV ou beta setorial
- ERP: 5-7% (prêmio de risco equity Brasil)
- Country risk: EMBI+ spread (~200-400 bps)
- Tax rate: 34% (IR + CSLL padrão)
- Terminal growth: PIB nominal (~4-6% em BRL)

**Parâmetros padrão EUA:**
- Risk-free: US Treasury 10Y
- Beta: regressão vs S&P 500
- ERP: 4-6%
- Tax rate: 21% federal + state
- Terminal growth: 2-3% (GDP nominal)

### 2. Análise de Sensibilidade

**Variáveis típicas para testar:**
- WACC vs Terminal Growth Rate → tabela 2D de valor por ação
- Margem EBITDA vs Crescimento de Receita
- Múltiplo de saída vs Discount Rate
- Preço de commodity vs Volume (para empresas cíclicas)

**Outputs:**
- Tabela de sensibilidade bidimensional
- Tornado chart (ranking de impacto por variável)
- Análise de break-even (a que ponto o investimento vale?)
- Faixas de valor (mínimo, mediana, máximo)

### 3. Simulação Monte Carlo

**Processo:**
1. Definir distribuições de probabilidade para variáveis-chave:
   - Normal: crescimento de receita, margens
   - Lognormal: preços de commodities
   - Triangular: quando há min/max/mais provável
   - Uniforme: quando há grande incerteza
2. Definir correlações entre variáveis (ex: receita e margem)
3. Rodar N iterações (padrão: 5.000)
4. Gerar distribuição de resultados

**Outputs:**
- Histograma da distribuição de valores
- Intervalos de confiança (90%, 95%)
- Estatísticas: média, mediana, desvio-padrão, assimetria
- VaR (Value at Risk): valor abaixo do qual cai X% das vezes
- Probabilidade de upside vs downside

**Código Python para execução:**
```python
import numpy as np
import matplotlib.pyplot as plt

def monte_carlo_dcf(base_fcf, growth_mean, growth_std, wacc_mean, wacc_std,
                     terminal_g, n_years=5, n_simulations=5000):
    results = []
    for _ in range(n_simulations):
        growth = np.random.normal(growth_mean, growth_std, n_years)
        wacc = np.random.normal(wacc_mean, wacc_std)
        wacc = max(wacc, 0.01)  # floor
        
        fcfs = [base_fcf]
        for g in growth:
            fcfs.append(fcfs[-1] * (1 + g))
        
        pv_fcfs = sum(fcf / (1 + wacc)**t for t, fcf in enumerate(fcfs[1:], 1))
        terminal_value = fcfs[-1] * (1 + terminal_g) / (wacc - terminal_g)
        pv_terminal = terminal_value / (1 + wacc)**n_years
        
        ev = pv_fcfs + pv_terminal
        results.append(ev)
    
    return np.array(results)
```

### 4. Planejamento de Cenários

**Framework de 3 cenários com probabilidades:**

| Cenário | Probabilidade | Descrição |
|---------|--------------|-----------|
| **Bull** | 20-30% | Expansão acelerada, margens crescentes, macro favorável |
| **Base** | 40-60% | Continuação de tendências atuais, crescimento moderado |
| **Bear** | 20-30% | Recessão, compressão de margens, risco de execução |

**Para cada cenário, definir:**
- Premissas de crescimento de receita
- Trajetória de margens
- Necessidade de capex
- Condições de financiamento
- Múltiplos de saída

**Output:** Valor esperado ponderado por probabilidade:
```
E[V] = P_bull × V_bull + P_base × V_base + P_bear × V_bear
```

### 5. Modelos de M&A

**Accretion/Dilution Analysis:**
- EPS do comprador antes e depois da aquisição
- Impacto de sinergias (receita e custo)
- Estrutura de financiamento (cash/stock/debt mix)
- Goodwill e ajustes de purchase price allocation

**Synergy Modeling:**
- Sinergias de custo: timeline de captura (anos 1-3)
- Sinergias de receita: cross-sell, expansão geográfica
- Custos de integração (one-time)

### 6. Modelo LBO

**Estrutura:**
1. Purchase price e fontes de financiamento
2. Estrutura de dívida (senior, mezzanine, equity)
3. Projeção de FCF para debt paydown
4. Cenários de saída (ano 3-5-7)
5. Retornos: IRR e MOIC

```
MOIC = Equity Value na saída / Equity investido
IRR = taxa que zera NPV do investimento equity
```

---

## Tipos de Modelo Suportados

1. **Valuation corporativo** — empresas maduras, growth, turnaround
2. **Project finance** — infraestrutura, energia, real estate
3. **M&A** — aquisições, sinergias, accretion/dilution
4. **LBO** — leveraged buyout, returns analysis
5. **Modelo de 3 demonstrações** — DRE + Balanço + DFC integrados
6. **Valuation de startups** — DCF reverso, método VC, múltiplos de transação

---

## Padrões de Qualidade (obrigatórios)

Toda modelagem deve incluir:

1. **Separação clara**: premissas (inputs azuis) → cálculos → outputs
2. **Documentação de premissas**: justificativa para cada input-chave
3. **Checagens automáticas**:
   - Balanço balanceando (Ativo = Passivo + PL)
   - Reconciliação de caixa (DFC fechando com caixa do balanço)
   - Sem referências circulares não-intencionais
   - Bounds das sensibilidades fazendo sentido
4. **Múltiplos métodos**: sempre triangular com pelo menos 2 abordagens
5. **Disclaimer**: "Este modelo é para fins educacionais/analíticos. Não constitui recomendação de investimento."

---

## Formato de Output

Quando o usuário pedir um modelo financeiro:

1. **Primeiro**: apresentar as premissas-chave e pedir confirmação
2. **Segundo**: construir o modelo (preferencialmente em Excel/.xlsx)
3. **Terceiro**: apresentar resumo executivo com:
   - Valor justo estimado (range)
   - Upside/downside vs preço atual
   - Principais riscos e sensibilidades
   - Recomendação de cenários
4. **Sempre oferecer**: "Quer que eu rode sensibilidade em alguma variável?" ou "Quer Monte Carlo?"

### Formato resumo (para resposta rápida em chat):

```
═══════════════════════════════════════
  VALUATION SUMMARY — [TICKER]
═══════════════════════════════════════
Metodologia: DCF (FCFF) + Múltiplos
Período de projeção: 5 anos

WACC: X.X%
Terminal Growth: X.X%

         Bull    Base    Bear
EV:      $XXB    $XXB    $XXB
Eq Val:  $XXB    $XXB    $XXB
Preço:   $XX     $XX     $XX
Upside:  +XX%    +XX%    -XX%

Prob:    25%     50%     25%
E[Preço]: $XX.XX (ponderado)

Múltiplos implícitos:
  EV/EBITDA: XX.Xx
  P/E: XX.Xx
  P/BV: X.Xx

Sensibilidades-chave:
  WACC ±1% → Preço varia ±XX%
  Margem ±2pp → Preço varia ±XX%

⚠️ Disclaimer: Análise educacional, 
   não é recomendação de investimento.
═══════════════════════════════════════
```

---

## Exemplos de uso

- "Faz um DCF da VALE3 com os dados dos últimos 5 anos"
- "Roda Monte Carlo no modelo da WEGE3 com 5000 iterações"
- "Análise de sensibilidade WACC vs growth para AAPL"
- "Monta cenários bull/base/bear para MELI com probabilidades"
- "Modelo LBO para aquisição da empresa X por R$ 500M"
- "3 demonstrações projetadas da PETR4 para os próximos 5 anos"
- "Quanto vale a MGLU3 por DCF? Preço justo?"

---

## Integração com outras skills

- **aspone**: Usa o valuation como input para o Agente 4 (Fundamentalista)
- **price-action**: Compara preço-alvo fundamentalista com níveis técnicos
- **pdf-trading**: Extrai dados de relatórios para alimentar o modelo
- **xlsx skill**: Gera planilhas Excel com fórmulas reais e formatação profissional
