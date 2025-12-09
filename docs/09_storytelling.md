# 🖼️ Storytelling dos Dashboards

## 9.1. Storytelling – Dashboard de Carrinhos

Ordem recomendada de visualizações:

1. **KPIs Principais**  
   - Total Carrinhos  
   - Carrinhos Convertidos  
   - Carrinhos Abandonados  
   - Taxa de Conversão  
   - Valor Abandonado

2. **Linha do Tempo**  
   - Evolução de carrinhos criados, convertidos e abandonados ao longo do tempo

3. **Funil Carrinho → Pedido**  
   - Visual de funil mostrando quedas

4. **Ranking de Campanhas e Canais**  
   - Campanhas e canais com maior abandono e baixa conversão  
   - Uso direto de `dim_canais` e `dim_campanhas` via `vw_carrinhos_analitico`

5. **Valor Financeiro Abandonado por Campanha / Canal**  
   - Mostrar em R$ o impacto financeiro

6. **Ticket Médio – Convertido vs Abandonado**  
   - Comparar valor médio dos dois grupos

7. **Tabela Detalhada (Drilldown)**  
   - Carrinhos com colunas de status, origem, canal, campanha, valor e indicadores

---

## 9.2. Storytelling – Dashboard de Funil Comercial

Sugestão de narrativa:

1. **KPIs gerais**
   - Leads, Pedidos, Vendas, Contratos, MRR

2. **Gráfico de conversão ao longo do tempo**
   - Entender sazonalidade e impacto de campanhas

3. **Funil Lead → Pedido → Venda → Contrato**
   - Visual de funil evidenciando gargalos

4. **Campanhas com melhor e pior performance**
   - Conversão por campanha, custo por aquisição (quando disponível)  
   - Fatiar por `dim_campanhas` usando `vw_funil_vendas` e `vw_vendas_analitico`

5. **Origem / Canais com melhor e pior performance**
   - Comparar canais (ex.: Google Ads, Orgânico, Social, E-mail) via `dim_canais`

6. **MRR por mês (usando `vw_mrr`)**
   - Acompanhar evolução da receita recorrente e o MRR perdido por churn

7. **Visão 360° de clientes (usando `vw_cliente_360`)**
   - Top clientes por receita, churn, contratos ativos, volume faturado, MRR perdido

Essa estrutura garante um storytelling claro: **do canal ao contrato, do clique ao MRR**, incluindo agora a visão de **perdas por cancelamento**.

---

## 9.3. Storytelling – Dashboard de Instalações

Objetivo: acompanhar a jornada **Venda → Instalação** e a eficiência operacional.

1. **KPIs Operacionais**
   - Instalações concluidas
   - Instalações pendentes
   - Instalações atrasadas
   - SLA médio (dias entre venda/contrato e instalação)

2. **Linha do Tempo de Instalações**
   - Instalações concluídas por dia/mês
   - Percentual dentro do SLA

3. **SLA por Canal e Campanha**
   - Comparar se determinados canais/campanhas geram vendas com maior dificuldade de instalação

4. **Distribuição por Produto**
   - Quais produtos são mais críticos em instalação (mais atraso, mais pendência)

5. **Tabela de Detalhe**
   - Contrato, cliente, produto, datas de agendamento/instalação, SLA, canal, campanha

---

## 9.4. Storytelling – Dashboard de Churn & Retenção

Objetivo: acompanhar os **cancelamentos** e o **MRR perdido**, identificando alavancas de retenção.

1. **KPIs de Churn**
   - Churn Rate (clientes / contratos)
   - MRR perdido no mês
   - Nº de contratos cancelados
   - % da base impactada

2. **Churn por Mês (Cohort Temporal)**
   - Evolução do churn ao longo do tempo (`vw_churn` + `vw_mrr`)

3. **Churn por Canal e Campanha**
   - Identificar origens e campanhas que trazem clientes com maior probabilidade de cancelamento

4. **Churn por Produto / Segmento**
   - Produtos, planos ou perfis de cliente com maior churn

5. **Motivos de Cancelamento**
   - Gráfico de barras por `motivo_cancelamento`

6. **Clientes Críticos (Visão 360)**
   - Tabela com clientes churnados, MRR perdido, tempo de casa, número de contratos, canais/campanhas de origem

---

Com essas narrativas, o projeto cobre o ciclo completo:

**Aquisição (canal/campanha) → Conversão → Instalação → Faturamento → Churn**, com visão analítica coerente em todas as camadas do DW.
