# ⭐ 3. MODELO DIMENSIONAL (STAR SCHEMA)

A modelagem segue o padrão **estrela**, com dimensões desnormalizadas e fatos granulares, **separados por domínio**:

- **Residencial (Fixa)**: inclui carrinho e instalação.
- **Móvel**: inclui ativação/linha (MSISDN), sem instalação e, em geral, sem carrinho.

---

## 3.1 Dimensões compartilhadas (comuns aos 2 domínios)

- `dim_clientes`: cadastro do cliente
- `dim_date`: calendário diário
- `dim_month`: visão de mês (agregações mensais)
- `dim_produtos`: catálogo de produtos (com `tipo_produto` = RESIDENCIAL/MOVEL)
- `dim_canais`: canais de aquisição / origem de tráfego normalizados
- `dim_campanhas`: campanhas de marketing normalizadas

---

## 3.2 Fatos por domínio

### 3.2.1 Residencial (prefixo `fat_res_`)

- `fat_res_leads`: geração de leads (residencial)
- `fat_res_carrinhos`: carrinhos criados (residencial)
- `fat_res_carrinho_itens`: itens por carrinho (residencial)
- `fat_res_pedidos`: pedidos realizados (residencial)
- `fat_res_vendas_brutas`: vendas (residencial)
- `fat_res_contratos`: contratos gerados (residencial)
- `fat_res_faturamento`: faturamento recorrente (residencial)
- `fat_res_instalacoes`: jornada operacional de instalação (residencial)
- `fat_res_cancelamentos`: cancelamentos / churn (residencial)

### 3.2.2 Móvel (prefixo `fat_mov_`)

- `fat_mov_leads`: geração de leads (móvel)
- `fat_mov_pedidos`: pedidos realizados (móvel)
- `fat_mov_vendas_brutas`: vendas (móvel)
- `fat_mov_linhas_ativacoes`: ativações de linha (MSISDN) e status de linha
- `fat_mov_faturamento`: faturamento recorrente por linha
- `fat_mov_cancelamentos`: cancelamentos / churn por linha

---

## 3.3 Fatos digitais (GA)

- `fat_ga_sessoes`: sessões web (GA)
- `fat_ga_eventos`: eventos web (GA)

---

## 3.4 Views (camada semântica)

### Residencial
- `vw_res_funil_vendas`
- `vw_res_carrinhos_analitico`
- `vw_res_mrr`
- `vw_res_churn`

### Móvel
- `vw_mov_funil_vendas`
- `vw_mov_mrr`
- `vw_mov_churn`

### Consolidada (opcional)
- `vw_funil_consolidado`

---
