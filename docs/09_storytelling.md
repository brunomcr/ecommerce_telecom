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

4. **Ranking de Campanhas**  
   - Campanhas com maior abandono e baixa conversão

5. **Ranking de Origens (Canais)**  
   - Canais com mais carrinhos “ruins”

6. **Valor Financeiro Abandonado por Campanha**  
   - Mostrar em R$ o impacto financeiro

7. **Ticket Médio – Convertido vs Abandonado**  
   - Comparar valor médio dos dois grupos

8. **Tabela Detalhada (Drilldown)**  
   - Carrinhos com colunas de status, origem, campanha, valor e indicadores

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

5. **Origem com melhor e pior performance**
   - Comparar canais (ex.: Google Ads, Orgânico, Social, E-mail)

6. **MRR por mês (usando `vw_mrr`)**
   - Acompanhar evolução da receita recorrente

7. **Visão 360° de clientes (usando `vw_cliente_360`)**
   - Top clientes por receita, churn, contratos ativos, etc.

Essa estrutura garante um storytelling claro: **do canal ao contrato, do clique ao MRR**.
