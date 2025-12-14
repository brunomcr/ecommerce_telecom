# 🖼️ Storytelling dos Dashboards

Com a separação de domínios, o storytelling foi organizado em três trilhas:

1. **Residencial (Fixa)** – inclui carrinhos e instalação
2. **Móvel** – inclui ativação/linha (MSISDN)
3. **Executivo (opcional)** – visão consolidada cross-domínio

---

## 9.1 Storytelling – Dashboard de Carrinhos (Residencial)

Ordem recomendada de visualizações:

1. **KPIs Principais**
   - Total Carrinhos
   - Carrinhos Convertidos
   - Carrinhos Abandonados
   - Taxa de Conversão (Carrinho → Pedido)
   - Valor Total de Itens (proxy de valor movimentado/abandonado)

2. **Linha do Tempo**
   - Evolução de carrinhos criados, convertidos e abandonados ao longo do tempo

3. **Canais e Campanhas**
   - Carrinhos por Canal
   - Carrinhos por Campanha
   - Taxa de conversão por Canal/Campanha

4. **Análises de Abandono**
   - Top campanhas com maior abandono
   - Sinais de fricção (ex.: carrinhos com muitos itens vs baixa conversão)

Fonte principal: `vw_res_carrinhos_analitico`.

---

## 9.2 Storytelling – Dashboard de Funil (Residencial)

Objetivo: medir eficiência do funil **Lead → Carrinho → Pedido → Venda → Contrato**.

1. **KPIs do Funil**
   - Leads, Pedidos, Vendas, Contratos
   - Conversões em cada etapa

2. **Canal e Campanha**
   - Leads e Contratos por Canal/Campanha
   - Eficiência (Lead → Contrato) por Canal/Campanha

3. **Produto**
   - Contratos por Produto
   - Ticket médio (mensalidade) por Produto

Fonte principal: `vw_res_funil_vendas`.

---

## 9.3 Storytelling – Dashboard de MRR e Churn (Residencial)

Objetivo: acompanhar **receita recorrente** e **perdas por churn** (entidade: contrato).

1. **KPIs Financeiros**
   - Receita Real (mês)
   - MRR Perdido (mês)
   - Cancelamentos (mês)

2. **Tendência temporal**
   - Receita vs MRR perdido por competência (YYYY-MM)

3. **Drivers**
   - Churn por Produto
   - Churn por Canal/Campanha (se disponível na modelagem analítica)

Fontes: `vw_res_mrr` e `vw_res_churn`.

---

## 9.4 Storytelling – Dashboard de Funil e Ativação (Móvel)

Objetivo: medir eficiência do funil **Lead → Pedido → Venda → Linha Ativa**.

1. **KPIs do Funil**
   - Leads, Pedidos, Vendas, Linhas Ativadas
   - Conversões (Lead→Pedido, Pedido→Venda, Venda→Linha)

2. **Canais e Campanhas**
   - Linhas ativadas por Canal/Campanha
   - Conversão Venda → Linha por Canal/Campanha

3. **Produto**
   - Linhas ativas por Plano (Produto)
   - Ticket médio (mensalidade) por Plano

Fonte principal: `vw_mov_funil_vendas`.

---

## 9.5 Storytelling – Dashboard de MRR e Churn (Móvel)

Objetivo: acompanhar **receita recorrente por linha** e **perdas por churn** (entidade: linha).

1. **KPIs Financeiros**
   - Receita Real (mês)
   - MRR Perdido (mês)
   - Cancelamentos (mês)

2. **Tendência temporal**
   - Receita vs MRR perdido por competência (YYYY-MM)

3. **Drivers**
   - Churn por Produto (Plano)
   - Churn por Canal/Campanha (quando disponível)

Fontes: `vw_mov_mrr` e `vw_mov_churn`.

---

## 9.6 Storytelling – Dashboard Executivo (Opcional)

Objetivo: comparar **Residencial vs Móvel** em alto nível (cross-domínio), sem perder governança.

1. **KPIs Consolidados**
   - Vendas, Valor vendido, Clientes
   - Filtro obrigatório: `dominio`

2. **Comparativos**
   - Evolução temporal por domínio
   - Top canais/campanhas por domínio

Fonte: `vw_funil_consolidado` (opcional).
