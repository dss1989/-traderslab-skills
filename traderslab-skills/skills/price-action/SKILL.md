---
name: price-action
description: "Leitura grafica de ativos - price action, zonas de demanda/oferta, medias moveis, padroes de reversao e formatacao de update para comunidade WhatsApp."
---

# Price Action — Leitura Gráfica

Este skill replica o método de leitura gráfica usado nos updates semanais da comunidade. O objetivo é transformar a análise de um gráfico em uma mensagem estruturada, clara e educativa, pronta para envio no WhatsApp.

---

## Método de Análise

### 1. Contexto e Tendência

Sempre comece identificando o cenário maior do ativo:

- Qual é a tendência vigente? (alta, baixa, lateral)
- O ativo está dentro de um canal, cunha, retângulo ou movimento livre?
- Houve algum evento recente relevante? (rompimento, queda forte, spike de volume)

**Exemplo de abertura:**
> "TOTS3 tomou pancada forte, queda vertical lá de cima dos 46, rompendo suporte em 40,05 e vindo direto buscar a zona azul de demanda (aprox. 38,03 – 35,47)."

> "NATU3 vinha em tendência de baixa dentro de um canal descendente bem claro. Fez fundo lá embaixo (~7,6–7,8) na linha inferior do canal. Engatou uma pernada de alta vertical, rompendo as médias curtas e a linha de tendência de baixa."

---

### 2. Identificação de Zonas e Níveis

Mapeie os níveis relevantes em duas categorias:

**Suportes** — regiões onde o preço pode encontrar demanda / segurar:
- Descreva o nível com faixa de preço (ex: 38,03 – 37,50)
- Explique o que sustenta aquele nível (zona azul, base de retângulo, média longa, fundo anterior)
- Indique o que acontece se perder (consequência da quebra)

**Resistências / Alvos** — regiões onde o preço pode encontrar oferta / travar:
- Descreva o nível com faixa de preço
- Explique o que representa (topo intermediário, pescoço de padrão, espelhamento, MM200)
- Destaque o gatilho de confirmação quando houver

**Formato padrão de níveis:**

```
38,03 – 37,50 - Borda superior da zona azul, região onde o preço está agora. Perder esse patamar abre caminho para testar a parte mais funda do retângulo.

36,00 – 35,47 - Base do retângulo + média verde longa.
→ Suporte crítico: perde isso, mata boa parte da tese de fundo duplo.
```

Use `→` para destacar consequências críticas ou gatilhos de confirmação.

---

### 3. Padrões Gráficos

Identifique e nomeie o padrão quando houver, sempre explicando a lógica por trás:

**Padrões de reversão de baixa:**
- Fundo duplo / triplo
- Divergência de alta (OBV, RSI)
- Pullback em canal rompido

**Padrões de continuação:**
- Canal de alta, bandeira de alta
- Consolidação em suporte, rompimento com volume

**Regra importante:** sempre mencione a **condição de confirmação** do padrão.

> "Fundo duplo só é confirmado quando rompe o topo intermediário entre os dois fundos."

> "O nível de 9,24 é justamente a zona de gatilho: acima disso o preço volta a se firmar sobre o pullback e confirma continuação da nova perna de alta."

---

### 4. Indicadores de Suporte à Análise

Use os indicadores como confirmação, não como base principal:

- **Médias móveis** — curtas (MM9/21), intermediárias (MM50), longas (MM200). Nomeie pela cor quando possível (média vermelha, verde, amarela).
- **OBV** — use para identificar divergências de volume em relação ao preço
- **Volume** — spike de volume em rompimentos reforça a tese; volume baixo enfraquece

---

### 5. Tom e Linguagem

- Direto e objetivo, sem rodeios
- Educativo: explica o "porquê" de cada nível, não só o número
- Usa termos técnicos do price action clássico: pernada, fundo duplo, pescoço, zona de demanda, pullback, gatilho
- Evita jargão excessivo que confunda iniciantes
- Não dá recomendação de compra/venda direta — apresenta o cenário e os gatilhos

---

## Formato de Saída — Update para WhatsApp

### Estrutura padrão:

```
[TICKER] [TIMEFRAME]

[Subtítulo resumindo o setup — ex: "Divergência de alta no OBV, pullback no canal de baixa recém rompido + MM200"]

[Parágrafo de contexto: o que aconteceu, onde está agora, qual a tese]

[Parágrafo do gatilho: qual nível confirma ou invalida o cenário]

---

Suportes e Resistências

Resistências / Alvos

[nível] – [descrição + o que representa]
→ [gatilho ou consequência, quando relevante]

[nível] – [descrição]

Suportes

[nível] – [descrição + o que sustenta]
→ [consequência se perder, quando crítico]

[nível] – [descrição]
```

### Exemplo completo — NATU3:

```
NATU3 1D
Divergência de alta no OBV, pullback no canal de baixa recém rompido + MM200.

NATU3 vinha em tendência de baixa dentro de um canal descendente bem claro. Fez fundo lá embaixo (~7,6–7,8) na linha inferior do canal. Engatou uma pernada de alta vertical, rompendo as médias curtas e a linha de tendência de baixa.

O nível de 9,24 é justamente a zona de gatilho: acima disso o preço volta a se firmar sobre o pullback e confirma continuação da nova perna de alta.

---

Suportes e Resistências

Resistências / Alvos

9,24–9,30 – Gatilho principal: rompendo e fechando acima, confirma fim do pullback e retoma a pernada de alta.

9,60–9,70 – Primeira faixa de alvo após o rompimento, resistência de preço recente.

10,30–10,50 – Região de topo forte anterior. Alvo mais ambicioso de curto/médio prazo se o fluxo comprador continuar.

Suportes

8,90–8,80 – Suporte imediato, zona onde o preço ainda pode virar sem estragar o cenário.

8,61–8,58 – Suporte importante: média intermediária + linha de preço horizontal. Perder com força já complica a tese de pullback saudável.

8,13 – Suporte mais embaixo, próximo da antiga região de briga dentro do canal. Se voltar até aqui, é correção mais pesada; abaixo disso vira de novo cara de tendência de baixa.
```

---

## Checklist antes de finalizar o update

- [ ] Contexto e tendência descritos na abertura
- [ ] Subtítulo resume o setup com clareza
- [ ] Todos os suportes têm faixa + justificativa + consequência de quebra
- [ ] Todos os alvos têm faixa + o que representa + gatilho quando houver
- [ ] Padrão gráfico nomeado e condição de confirmação explicada
- [ ] Linguagem direta, sem recomendação direta de compra/venda
- [ ] Formato visual limpo para leitura no WhatsApp

---

## Ordem Hipotética (Professor Siam)

Após o update para a comunidade, gere sempre uma **ordem hipotética educacional** seguindo esta lógica:

### Raciocínio para escolha do tipo de ordem

- **Rompimento forte com volume** → Buy Stop / Sell Stop (entrada na confirmação do movimento)
- **Reversão em zona de demanda/oferta clara** → Buy Limit / Sell Limit (entrada antecipada no suporte/resistência)
- **Continuação suave em tendência estabelecida** → Buy / Sell a mercado
- **Busque sempre R:R ≥ 1:2** quando possível
- **Stop sempre atrás de nível técnico lógico** (fundo/topo anterior, suporte/resistência, pivot)

### Regras de análise antes da ordem

Avalie sequencialmente:

1. **Tendência** — range vs tendência, confirme multi-timeframe se disponível
2. **Price action e padrões** — nomeie o padrão e a condição de confirmação
3. **Suportes e resistências** — use os níveis já mapeados no update
4. **Momentum** — volume, OBV, divergências confirmam ou negam o movimento
5. **Volatilidade e cenários** — identifique o cenário mais provável e o de invalidação

### Formato da ordem hipotética

Adicione ao final do update, após os suportes e resistências:

```
---
Ordem Hipotética (fins educacionais)

Tipo: [Buy | Sell | Buy Limit | Sell Limit | Buy Stop | Sell Stop]
Entrada: [preço ou zona]
Stop Loss: [preço — região técnica que invalida o setup]
Take Profit: [preço — alvo principal mapeado acima]
R:R estimado: [ex: 1:2,5]
Confiança: [0–100%]
Justificativa: [1–2 linhas técnicas e diretas]

⚠️ Simulação educacional. Não é recomendação de investimento.
```

### Exemplo — NATU3:

```
---
Ordem Hipotética (fins educacionais)

Tipo: Buy Stop
Entrada: 9,30 (fechamento acima do pescoço)
Stop Loss: 8,80 (abaixo do suporte imediato)
Take Profit: 10,30 (região de topo forte anterior)
R:R estimado: 1:2,0
Confiança: 65%
Justificativa: Pullback saudável em canal rompido + MM200. Entrada só na confirmação do rompimento do pescoço com volume. Abaixo de 8,80 a tese de reversão perde validade.

⚠️ Simulação educacional. Não é recomendação de investimento.
```
