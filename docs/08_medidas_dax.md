# 📊 Medidas DAX

As medidas abaixo compõem o modelo analítico utilizado nos dashboards.  
Com a separação de domínios, as medidas foram divididas em **Residencial** e **Móvel**.

> Padrão sugerido: prefixos `Res` e `Mov` para evitar colisão de nomes no modelo.

---

# ⭐ 8.1 Medidas – Funil de Vendas (Residencial) `vw_res_funil_vendas`

## Leads, Pedidos, Vendas e Contratos

### Res Total Leads
```DAX
Res Total Leads :=
DISTINCTCOUNT ( vw_res_funil_vendas[id_lead] )
```
Resumo: Quantidade de leads únicos (Residencial).

### Res Total Pedidos
```DAX
Res Total Pedidos :=
DISTINCTCOUNT ( vw_res_funil_vendas[id_pedido] )
```
Resumo: Pedidos originados dos leads (Residencial).

### Res Total Vendas
```DAX
Res Total Vendas :=
DISTINCTCOUNT ( vw_res_funil_vendas[id_venda] )
```
Resumo: Vendas concluídas (Residencial).

### Res Total Contratos
```DAX
Res Total Contratos :=
DISTINCTCOUNT ( vw_res_funil_vendas[numero_contrato] )
```
Resumo: Contratos gerados (Residencial).

### Res Valor Total Vendas
```DAX
Res Valor Total Vendas :=
SUM ( vw_res_funil_vendas[valor_venda] )
```
Resumo: Soma do valor bruto vendido (Residencial).

---

## Conversões (Residencial)

### Res Conversão Lead → Pedido (%)
```DAX
Res Conv Lead → Pedido (%) :=
DIVIDE ( [Res Total Pedidos], [Res Total Leads] )
```
Resumo: Eficiência do lead virar pedido.

### Res Conversão Pedido → Venda (%)
```DAX
Res Conv Pedido → Venda (%) :=
DIVIDE ( [Res Total Vendas], [Res Total Pedidos] )
```
Resumo: Eficiência do pedido virar venda.

### Res Conversão Venda → Contrato (%)
```DAX
Res Conv Venda → Contrato (%) :=
DIVIDE ( [Res Total Contratos], [Res Total Vendas] )
```
Resumo: Eficiência da venda virar contrato ativo.

### Res Conversão Lead → Contrato (%)
```DAX
Res Conv Lead → Contrato (%) :=
DIVIDE ( [Res Total Contratos], [Res Total Leads] )
```
Resumo: Conversão total do funil (Residencial).

---

# ⭐ 8.2 Medidas – Carrinhos Analítico (Residencial) `vw_res_carrinhos_analitico`

### Res Total Carrinhos
```DAX
Res Total Carrinhos :=
DISTINCTCOUNT ( vw_res_carrinhos_analitico[id_carrinho] )
```
Resumo: Total de carrinhos criados (Residencial).

### Res Carrinhos Convertidos
```DAX
Res Carrinhos Convertidos :=
CALCULATE (
    [Res Total Carrinhos],
    vw_res_carrinhos_analitico[status_carrinho_analitico] = "Convertido"
)
```
Resumo: Carrinhos que viraram pedido.

### Res Carrinhos Abandonados
```DAX
Res Carrinhos Abandonados :=
CALCULATE (
    [Res Total Carrinhos],
    vw_res_carrinhos_analitico[status_carrinho_analitico] = "Abandonado"
)
```
Resumo: Carrinhos sem pedido.

### Res Taxa Conversão Carrinho → Pedido (%)
```DAX
Res Taxa Conversão Carrinho → Pedido (%) :=
DIVIDE ( [Res Carrinhos Convertidos], [Res Total Carrinhos] )
```
Resumo: Conversão de carrinhos para pedidos.

### Res Valor Total Itens Carrinho
```DAX
Res Valor Total Itens Carrinho :=
SUM ( vw_res_carrinhos_analitico[valor_total_itens] )
```
Resumo: Valor agregado de itens por carrinho (visão analítica).

---

# ⭐ 8.3 Medidas – Funil e Ativação (Móvel) `vw_mov_funil_vendas`

No Móvel, a “jornada linha” é modelada como **Ativação de Linha** (`id_linha` / `msisdn`).

### Mov Total Leads
```DAX
Mov Total Leads :=
DISTINCTCOUNT ( vw_mov_funil_vendas[id_lead] )
```
Resumo: Leads únicos (Móvel).

### Mov Total Pedidos
```DAX
Mov Total Pedidos :=
DISTINCTCOUNT ( vw_mov_funil_vendas[id_pedido] )
```
Resumo: Pedidos (Móvel).

### Mov Total Vendas
```DAX
Mov Total Vendas :=
DISTINCTCOUNT ( vw_mov_funil_vendas[id_venda] )
```
Resumo: Vendas (Móvel).

### Mov Total Linhas Ativadas
```DAX
Mov Total Linhas Ativadas :=
DISTINCTCOUNT ( vw_mov_funil_vendas[id_linha] )
```
Resumo: Linhas ativadas (Móvel).

### Mov Valor Total Vendas
```DAX
Mov Valor Total Vendas :=
SUM ( vw_mov_funil_vendas[valor_venda] )
```
Resumo: Valor bruto vendido (Móvel).

---

## Conversões (Móvel)

### Mov Conversão Lead → Pedido (%)
```DAX
Mov Conv Lead → Pedido (%) :=
DIVIDE ( [Mov Total Pedidos], [Mov Total Leads] )
```
Resumo: Eficiência do lead virar pedido (Móvel).

### Mov Conversão Pedido → Venda (%)
```DAX
Mov Conv Pedido → Venda (%) :=
DIVIDE ( [Mov Total Vendas], [Mov Total Pedidos] )
```
Resumo: Eficiência do pedido virar venda (Móvel).

### Mov Conversão Venda → Linha Ativa (%)
```DAX
Mov Conv Venda → Linha Ativa (%) :=
DIVIDE ( [Mov Total Linhas Ativadas], [Mov Total Vendas] )
```
Resumo: Eficiência da venda gerar ativação de linha (Móvel).

### Mov Conversão Lead → Linha Ativa (%)
```DAX
Mov Conv Lead → Linha Ativa (%) :=
DIVIDE ( [Mov Total Linhas Ativadas], [Mov Total Leads] )
```
Resumo: Conversão total do funil (Móvel).

---

# ⭐ 8.4 Medidas – MRR e Churn (Residencial e Móvel)

### Res Receita Real Mês
```DAX
Res Receita Real Mês :=
SUM ( vw_res_mrr[receita_real_mes] )
```
Resumo: Receita mensal real (Residencial).

### Res MRR Perdido Mês
```DAX
Res MRR Perdido Mês :=
SUM ( vw_res_mrr[mrr_perdido_mes] )
```
Resumo: MRR perdido por churn no mês (Residencial).

### Mov Receita Real Mês
```DAX
Mov Receita Real Mês :=
SUM ( vw_mov_mrr[receita_real_mes] )
```
Resumo: Receita mensal real (Móvel).

### Mov MRR Perdido Mês
```DAX
Mov MRR Perdido Mês :=
SUM ( vw_mov_mrr[mrr_perdido_mes] )
```
Resumo: MRR perdido por churn no mês (Móvel).

### Res Qt Cancelamentos
```DAX
Res Qt Cancelamentos :=
DISTINCTCOUNT ( vw_res_churn[id_cancelamento] )
```
Resumo: Cancelamentos (Residencial).

### Mov Qt Cancelamentos
```DAX
Mov Qt Cancelamentos :=
DISTINCTCOUNT ( vw_mov_churn[id_cancelamento] )
```
Resumo: Cancelamentos (Móvel).

---

# ⭐ 8.5 Medidas – Consolidado (Opcional) `vw_funil_consolidado`

Se optar por usar visão executiva cross-domínio, um filtro `dominio` é obrigatório.

### Total Vendas (Consolidado)
```DAX
Total Vendas (Consolidado) :=
DISTINCTCOUNT ( vw_funil_consolidado[id_venda] )
```

### Valor Total Vendas (Consolidado)
```DAX
Valor Total Vendas (Consolidado) :=
SUM ( vw_funil_consolidado[valor_venda] )
```

### Total Clientes (Consolidado)
```DAX
Total Clientes (Consolidado) :=
DISTINCTCOUNT ( vw_funil_consolidado[id_cliente] )
```
