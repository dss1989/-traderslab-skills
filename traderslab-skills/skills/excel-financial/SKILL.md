---
name: excel-financial
description: "Modelos financeiros profissionais em Excel com fórmulas reais, formatação IB-grade e zero erros. Use sempre que o usuário pedir: planilha financeira, modelo Excel, spreadsheet de valuation, dashboard Excel, comparativo de empresas em Excel, projeção financeira em planilha, orçamento, cap table, tabela de sensibilidade, comps table, modelo de 3 demonstrações em Excel, ou qualquer entrega financeira em formato .xlsx. Sempre consulte a skill xlsx (/mnt/skills/public/xlsx/SKILL.md) antes de gerar o arquivo."
---

# Excel Financial Models — Modelos Financeiros Profissionais em .xlsx

Cria planilhas Excel com padrão de investment banking: fórmulas reais (não valores hardcoded), formatação profissional, validação de erros e estrutura multi-aba.

**IMPORTANTE**: Antes de gerar qualquer arquivo Excel, SEMPRE leia a skill xlsx em `/mnt/skills/public/xlsx/SKILL.md` para seguir as melhores práticas de criação de .xlsx.

---

## Quando usar esta skill

- "Monta um Excel com o DCF da VALE3"
- "Planilha de comps do setor bancário"
- "Modelo de 3 demonstrações em Excel"
- "Dashboard financeiro da minha carteira"
- "Cap table para rodada Series A"
- "Tabela de sensibilidade WACC vs growth"
- "Excel com projeção de receita 5 anos"
- "Budget vs actual em planilha"
- Qualquer entrega financeira onde o output final deve ser .xlsx

---

## Padrão de Formatação (IB-Grade)

### Cores de texto (padrão Wall Street / sell-side)

| Tipo | Cor | RGB | Uso |
|---|---|---|---|
| **Inputs** | Azul | (0, 0, 255) | Premissas que o usuário altera |
| **Fórmulas** | Preto | (0, 0, 0) | Cálculos (NUNCA hardcodar) |
| **Links internos** | Verde | (0, 128, 0) | Referência a outra aba do mesmo workbook |
| **Links externos** | Vermelho | (255, 0, 0) | Referência a outro arquivo |
| **Atenção** | Fundo amarelo | (255, 255, 0) | Premissas-chave ou células a atualizar |

### Formatação numérica

| Tipo | Formato | Exemplo |
|---|---|---|
| Moeda BRL | `R$ #,##0` | R$ 1.234.567 |
| Moeda USD | `$#,##0` | $1,234,567 |
| Milhões | `#,##0.0,,"M"` | 1.234,6M |
| Bilhões | `#,##0.0,,,"B"` | 1,2B |
| Percentual | `0.0%` | 12.5% |
| Múltiplo | `0.0x` | 8.5x |
| Anos | Texto (não número) | "2024" não "2,024" |
| Zeros | Dash "-" | - (não 0 ou 0.0%) |

### Estrutura de abas (padrão)

| Aba | Conteúdo | Cor da aba |
|---|---|---|
| **Cover** | Título, data, disclaimer | Azul escuro |
| **Assumptions** | Todas as premissas (inputs azuis) | Azul |
| **Model** | Cálculos (fórmulas pretas) | Sem cor |
| **Output** | Resultados, charts, resumo | Verde |
| **Sensitivity** | Tabelas de sensibilidade | Laranja |
| **Data** | Dados fonte (históricos) | Cinza |

---

## Templates de Modelos Financeiros

### 1. DCF Model (Excel)

**Estrutura de abas:**

```
Aba "Assumptions":
  A1: "PREMISSAS DO MODELO"
  B3: "Revenue Growth Y1" → input azul (ex: 15%)
  B4: "Revenue Growth Y2-5" → input azul
  B5: "EBITDA Margin" → input azul
  B6: "Capex % Revenue" → input azul
  B7: "WACC" → input azul
  B8: "Terminal Growth" → input azul
  B9: "Tax Rate" → input azul

Aba "Model":
  Linha 1: Headers dos anos (2020, 2021, ..., 2029E, 2030E)
  Seção Revenue: =Assumptions!B3 * ano_anterior
  Seção EBITDA: =Revenue * Assumptions!B5
  Seção FCFF: =EBIT*(1-tax)+D&A-Capex-ΔWC
  Seção PV: =FCFF/(1+WACC)^t
  Terminal Value: =FCF_final*(1+g)/(WACC-g)
  Enterprise Value: =SUM(PV_FCFs) + PV_Terminal

Aba "Sensitivity":
  Data Table: WACC (7%-13%) vs Terminal Growth (1%-4%)
  Cada célula: fórmula =EV resultante
  Conditional formatting: verde (upside) → vermelho (downside)

Aba "Output":
  Resumo: EV, Equity Value, Price/Share
  Chart: Equity curve
  Múltiplos implícitos
```

### 2. Comps Table (Comparable Companies)

```python
# Código openpyxl para gerar comps
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side, numbers

def create_comps_table(companies_data):
    """
    companies_data: lista de dicts com:
    {ticker, name, mkt_cap, ev, revenue, ebitda, net_income, 
     ev_ebitda, pe, pb, roe, div_yield, rating}
    """
    wb = Workbook()
    ws = wb.active
    ws.title = "Comps"
    
    # Header styling
    header_fill = PatternFill(start_color="002060", end_color="002060", fill_type="solid")
    header_font = Font(name="Calibri", size=10, bold=True, color="FFFFFF")
    input_font = Font(name="Calibri", size=10, color="0000FF")
    formula_font = Font(name="Calibri", size=10, color="000000")
    
    # Headers
    headers = ["Ticker", "Company", "Mkt Cap ($B)", "EV ($B)", 
               "Revenue ($B)", "EBITDA ($B)", "EV/EBITDA", "P/E", 
               "P/BV", "ROE", "Div Yield", "Rating"]
    
    for col, header in enumerate(headers, 1):
        cell = ws.cell(row=1, column=col, value=header)
        cell.font = header_font
        cell.fill = header_fill
        cell.alignment = Alignment(horizontal="center")
    
    # Data rows
    for row_idx, co in enumerate(companies_data, 2):
        ws.cell(row=row_idx, column=1, value=co['ticker']).font = formula_font
        ws.cell(row=row_idx, column=2, value=co['name']).font = formula_font
        # ... demais campos com formatação adequada
    
    # Média / Mediana no final
    last_row = len(companies_data) + 2
    ws.cell(row=last_row, column=2, value="Média").font = Font(bold=True)
    ws.cell(row=last_row, column=7).value = f"=AVERAGE(G2:G{last_row-1})"
    # ... demais médias
    
    last_row += 1
    ws.cell(row=last_row, column=2, value="Mediana").font = Font(bold=True)
    ws.cell(row=last_row, column=7).value = f"=MEDIAN(G2:G{last_row-2})"
    
    return wb
```

### 3. Portfolio Dashboard

**Abas:**
- **Holdings**: Ticker, Qty, Avg Price, Current Price, P&L, Weight
- **Performance**: Retorno por ativo, contribuição, rolling metrics
- **Risk**: Correlação, VaR, drawdown
- **Charts**: Alocação (pie), performance (line), heatmap (correlação)

### 4. Modelo de 3 Demonstrações

**Abas integradas:**
- **Income Statement**: Revenue → EBITDA → EBIT → Net Income
- **Balance Sheet**: Assets = Liabilities + Equity (DEVE BATER)
- **Cash Flow**: FCO + FCI + FCF = Δ Caixa
- **Assumptions**: Todos os drivers (growth, margins, capex, WC days)
- **Checks**: Aba de validação automática

```
Célula de check (exemplo):
=IF(ABS(Total_Assets - Total_Liabilities_Equity) < 0.01, "✅ OK", "❌ ERRO")
=IF(Cash_End = BS_Cash, "✅ OK", "❌ ERRO")
```

### 5. Tabela de Sensibilidade (Data Table)

```python
# Criar tabela 2D de sensibilidade
def create_sensitivity_table(ws, base_row, base_col, 
                              row_values, col_values, formula_cell):
    """
    Cria data table bidimensional no Excel
    row_values: lista de valores para eixo vertical (ex: WACC)
    col_values: lista de valores para eixo horizontal (ex: growth)
    formula_cell: referência da célula com resultado (ex: "Model!B50")
    """
    # Corner cell: fórmula de referência
    ws.cell(row=base_row, column=base_col).value = f"={formula_cell}"
    
    # Header horizontal (growth rates)
    for j, val in enumerate(col_values):
        cell = ws.cell(row=base_row, column=base_col + 1 + j, value=val)
        cell.number_format = '0.0%'
        cell.font = Font(bold=True, color="0000FF")
    
    # Header vertical (WACC)
    for i, val in enumerate(row_values):
        cell = ws.cell(row=base_row + 1 + i, column=base_col, value=val)
        cell.number_format = '0.0%'
        cell.font = Font(bold=True, color="0000FF")
    
    # Interior: fórmulas (a serem calculadas via Data Table do Excel)
    # Nota: openpyxl não suporta Data Tables nativas
    # Alternativa: gerar cada célula com fórmula explícita
```

---

## Regras Obrigatórias (Zero Erros)

### SEMPRE fazer:
1. **Usar fórmulas Excel**, NUNCA hardcodar valores calculados em Python
2. **Separar inputs de fórmulas**: inputs em azul, fórmulas em preto
3. **Validar balanço**: Ativo = Passivo + PL (check automático)
4. **Reconciliar caixa**: DFC batendo com variação de caixa no balanço
5. **Recalcular**: Rodar `python /mnt/skills/public/xlsx/recalc.py <arquivo>` após gerar
6. **Formatar números**: moeda com $/#,##0, % com 0.0%, múltiplos com 0.0x
7. **Congelar painéis**: Freeze panes na linha de header

### NUNCA fazer:
- Hardcodar resultado de cálculo (ex: `cell = 1500000` quando deveria ser `=SUM(...)`)
- Usar `data_only=True` ao salvar (perde fórmulas)
- Deixar #REF!, #DIV/0!, #VALUE!, #N/A, #NAME? no arquivo final
- Formatar anos como números (2,024 em vez de "2024")
- Misturar moedas sem identificação clara
- Referências circulares não-intencionais

---

## Workflow de Execução

### Passo 1: Ler skill xlsx
```
Sempre começar lendo /mnt/skills/public/xlsx/SKILL.md
```

### Passo 2: Definir estrutura
- Quantas abas? Quais seções?
- Qual template se aplica?
- Quais dados disponíveis (MCP, upload, estimativa)?

### Passo 3: Coletar dados
- Buscar via Financial Datasets MCP
- Ou receber do usuário (upload CSV/dados)

### Passo 4: Gerar Excel
- Criar workbook com openpyxl
- Aplicar formatação IB-grade
- Usar fórmulas Excel (NÃO calcular em Python)

### Passo 5: Validar
- Rodar recalc.py
- Verificar zero erros de fórmula
- Checar balanço balanceando (se aplicável)

### Passo 6: Entregar
- Salvar em /mnt/user-data/outputs/
- Usar present_files para entregar ao usuário

---

## Funções Excel Financeiras Essenciais

| Função | Uso | Exemplo |
|---|---|---|
| `NPV` | Valor presente líquido | `=NPV(wacc, cf1:cf5)` |
| `IRR` | Taxa interna de retorno | `=IRR(cashflows)` |
| `XNPV` | NPV com datas irregulares | `=XNPV(rate, values, dates)` |
| `XIRR` | IRR com datas irregulares | `=XIRR(values, dates)` |
| `PMT` | Pagamento de empréstimo | `=PMT(rate, nper, pv)` |
| `FV` | Valor futuro | `=FV(rate, nper, pmt, pv)` |
| `VLOOKUP` | Busca vertical | `=VLOOKUP(ticker, data, col, FALSE)` |
| `INDEX/MATCH` | Busca flexível | `=INDEX(data, MATCH(key, range, 0))` |
| `SUMPRODUCT` | Soma ponderada | `=SUMPRODUCT(weights, returns)` |
| `OFFSET` | Referência dinâmica | `=OFFSET(A1, rows, cols)` |

---

## Exemplos de Uso

- "Cria um Excel com DCF da PETR4 com sensibilidade"
- "Planilha de comps: ITUB4, BBDC4, BBAS3, SANB11"
- "Dashboard da minha carteira em Excel" [upload CSV]
- "Modelo de 3 demonstrações da WEGE3 projetado 5 anos"
- "Cap table para startup com Series A de R$ 10M"
- "Budget vs actual do TLABS em Excel"
- "Tabela de sensibilidade WACC vs margem para VALE3"
- "Excel com backtest results formatado profissionalmente"

---

## Integração com outras skills

- **financial-modeling**: Usa premissas e cálculos do DCF/Monte Carlo, exporta para Excel
- **equity-research**: Comps table e valuation summary em Excel
- **backtesting**: Exporta trade log e métricas para planilha formatada
- **data-analysis**: Exporta resultados de EDA para Excel com charts
- **quant-statistics**: Exporta métricas e matrizes de correlação para Excel
- **xlsx skill** (`/mnt/skills/public/xlsx/SKILL.md`): SEMPRE consultar antes de gerar .xlsx
