# 🔍 Views Analíticas (Camada Semântica)

As views abaixo formam a **camada semântica** consumida pelo Power BI, consolidando múltiplas tabelas fato em estruturas analíticas prontas para uso.

---

## 6.1 `vw_funil_vendas`

```sql
CREATE OR REPLACE VIEW public.vw_funil_vendas AS
SELECT 
    l.id_lead,
    l.session_id,
    l.data_lead,
    l.origem AS lead_origem,
    l.nome_campanha AS lead_campanha,
    l.id_canal,
    can.nome_canal,
    can.tipo_canal,
    can.categoria,
    l.id_campanha,
    camp.nome_campanha AS campanha_dim_nome,
    camp.tipo_campanha,
    p.id_pedido,
    p.data_pedido,
    p.id_carrinho,
    v.id_venda,
    v.data_venda,
    v.valor_venda,
    v.valor_mensalidade,
    v.status_ativacao,
    cto.numero_contrato,
    cto.data_inicio AS data_contrato,
    cto.valor_mensalidade AS valor_mensalidade_contrato,
    i.id_produto,
    pr.nome_produto,
    pr.preco_lista AS valor_produto,
    CASE WHEN p.id_pedido IS NOT NULL THEN 1 ELSE 0 END AS flag_virou_pedido,
    CASE WHEN v.id_venda IS NOT NULL THEN 1 ELSE 0 END AS flag_virou_venda,
    CASE WHEN cto.numero_contrato IS NOT NULL THEN 1 ELSE 0 END AS flag_virou_contrato
FROM fat_leads l
LEFT JOIN fat_pedidos p 
    ON p.id_lead = l.id_lead
LEFT JOIN fat_vendas_brutas v 
    ON v.id_pedido = p.id_pedido
LEFT JOIN fat_contratos cto 
    ON cto.numero_contrato = v.numero_contrato
LEFT JOIN fat_carrinho_itens i 
    ON i.id_carrinho = p.id_carrinho
LEFT JOIN dim_produtos pr 
    ON pr.id_produto = i.id_produto
LEFT JOIN dim_canais can
    ON can.id_canal = l.id_canal
LEFT JOIN dim_campanhas camp
    ON camp.id_campanha = l.id_campanha;
```

---

## 6.2 `vw_carrinhos_analitico`

```sql
CREATE OR REPLACE VIEW public.vw_carrinhos_analitico AS
SELECT 
    c.id_carrinho,
    c.session_id,
    c.data_criacao AS data_carrinho,
    c.origem,
    c.nome_campanha,
    c.id_canal,
    can.nome_canal,
    can.tipo_canal,
    can.categoria,
    c.id_campanha,
    camp.nome_campanha AS campanha_dim_nome,
    camp.tipo_campanha,
    c.status_carrinho,
    COUNT(i.id_item) AS qt_itens,
    SUM(i.quantidade) AS qt_total_produtos,
    SUM(i.valor_total) AS valor_total_itens,
    c.id_pedido,
    CASE WHEN c.id_pedido IS NOT NULL THEN 1 ELSE 0 END AS flag_convertido,
    CASE WHEN c.id_pedido IS NULL THEN 1 ELSE 0 END AS flag_abandonado,
    CASE
        WHEN c.id_pedido IS NOT NULL THEN 'Convertido'
        WHEN c.id_pedido IS NULL THEN 'Abandonado'
        ELSE 'Indefinido'
    END AS status_carrinho_analitico
FROM fat_carrinhos c
LEFT JOIN fat_carrinho_itens i 
    ON i.id_carrinho = c.id_carrinho
LEFT JOIN dim_canais can
    ON can.id_canal = c.id_canal
LEFT JOIN dim_campanhas camp
    ON camp.id_campanha = c.id_campanha
GROUP BY 
    c.id_carrinho, c.session_id, c.data_criacao, c.origem, c.nome_campanha,
    c.status_carrinho, c.id_pedido,
    c.id_canal, can.nome_canal, can.tipo_canal, can.categoria,
    c.id_campanha, camp.nome_campanha, camp.tipo_campanha;
```

---

## 6.3 `vw_cliente_360`

```sql
CREATE OR REPLACE VIEW public.vw_cliente_360 AS
SELECT 
    cli.id_cliente,
    cli.cpf_cnpj,
    cli.nome,
    cli.data_cadastro,
    cli.telefone,
    cli.email,
    cli.origem_primeira_compra,
    MIN(l.data_lead) AS primeira_interacao,
    MIN(p.data_pedido) AS primeiro_pedido,
    MAX(p.data_pedido) AS ultimo_pedido,
    COUNT(DISTINCT v.id_venda) AS qt_vendas,
    SUM(v.valor_venda) AS valor_total_vendas,
    COUNT(DISTINCT cto.numero_contrato) AS qt_contratos,
    MIN(cto.data_inicio) AS primeiro_contrato,
    MAX(cto.data_inicio) AS ultimo_contrato,
    COUNT(DISTINCT f.id_fatura) AS qt_faturas,
    SUM(f.valor_fatura) AS receita_faturada_total,
    SUM(COALESCE(f.valor_pago,0)) AS receita_paga_total,
    SUM(f.valor_fatura - COALESCE(f.valor_pago,0)) AS receita_em_aberto,
    MIN(inst.data_instalacao) AS primeira_instalacao,
    MAX(inst.data_instalacao) AS ultima_instalacao,
    COUNT(DISTINCT inst.id_instalacao) AS qt_instalacoes,
    MIN(canc.data_cancelamento) AS primeiro_cancelamento,
    MAX(canc.data_cancelamento) AS ultimo_cancelamento,
    COUNT(DISTINCT canc.id_cancelamento) AS qt_cancelamentos,
    CASE WHEN MAX(canc.data_cancelamento) IS NOT NULL THEN 1 ELSE 0 END AS flag_churn,
    SUM(COALESCE(canc.valor_mrr_perdido,0)) AS mrr_perdido_total
FROM dim_clientes cli
LEFT JOIN fat_pedidos p 
    ON p.id_cliente = cli.id_cliente
LEFT JOIN fat_leads l 
    ON l.cpf_cnpj = cli.cpf_cnpj
LEFT JOIN fat_vendas_brutas v 
    ON v.id_cliente = cli.id_cliente
LEFT JOIN fat_contratos cto 
    ON cto.id_cliente = cli.id_cliente
LEFT JOIN fat_faturamento f 
    ON f.numero_contrato = cto.numero_contrato
LEFT JOIN fat_instalacoes inst
    ON inst.numero_contrato = cto.numero_contrato
LEFT JOIN fat_cancelamentos canc
    ON canc.numero_contrato = cto.numero_contrato
GROUP BY 
    cli.id_cliente, cli.cpf_cnpj, cli.nome, cli.data_cadastro, 
    cli.telefone, cli.email, cli.origem_primeira_compra;
```

---

## 6.4 `vw_mrr`

```sql
CREATE OR REPLACE VIEW public.vw_mrr AS
SELECT 
    d.year,
    d.month,
    d.month_name,
    d.year_month,
    cto.numero_contrato,
    cto.id_cliente,
    cto.valor_mensalidade AS mensalidade_contrato,
    SUM(
        CASE 
            WHEN f.valor_pago IS NOT NULL THEN f.valor_pago 
            ELSE f.valor_fatura 
        END
    ) AS receita_real_mes,
    MAX(canc.data_cancelamento) AS data_cancelamento,
    SUM(COALESCE(canc.valor_mrr_perdido,0)) AS mrr_perdido_mes
FROM fat_contratos cto
JOIN fat_faturamento f 
    ON f.numero_contrato = cto.numero_contrato
JOIN dim_date d 
    ON TO_CHAR(d.date, 'YYYY-MM') = f.competencia
LEFT JOIN fat_cancelamentos canc
    ON canc.numero_contrato = cto.numero_contrato
   AND TO_CHAR(canc.data_cancelamento, 'YYYY-MM') = d.year_month
GROUP BY 
    d.year, d.month, d.month_name, d.year_month, 
    cto.numero_contrato, cto.id_cliente, cto.valor_mensalidade;
```

---

## 6.5 `vw_vendas_analitico`

```sql
CREATE OR REPLACE VIEW public.vw_vendas_analitico AS
SELECT 
    v.id_venda,
    v.data_venda,
    v.valor_venda,
    v.valor_mensalidade,
    v.status_ativacao,
    v.id_canal,
    can.nome_canal,
    can.tipo_canal,
    can.categoria,
    v.id_campanha,
    camp.nome_campanha AS campanha_dim_nome,
    camp.tipo_campanha,
    p.id_pedido,
    p.origem AS origem_pedido,
    p.nome_campanha AS campanha_pedido,
    p.id_carrinho,
    i.id_produto,
    pr.nome_produto,
    pr.preco_lista AS valor_produto,
    v.id_cliente,
    v.cpf_cnpj,
    cto.numero_contrato,
    cto.data_inicio AS data_contrato,
    cto.valor_mensalidade AS mensalidade_contrato,
    CASE WHEN cto.numero_contrato IS NOT NULL THEN 1 ELSE 0 END AS flag_ativou_contrato
FROM fat_vendas_brutas v
LEFT JOIN fat_pedidos p 
    ON p.id_pedido = v.id_pedido
LEFT JOIN fat_carrinho_itens i 
    ON i.id_carrinho = p.id_carrinho
LEFT JOIN dim_produtos pr 
    ON pr.id_produto = i.id_produto
LEFT JOIN fat_contratos cto 
    ON cto.numero_contrato = v.numero_contrato
LEFT JOIN dim_canais can
    ON can.id_canal = v.id_canal
LEFT JOIN dim_campanhas camp
    ON camp.id_campanha = v.id_campanha;
```

---

## 6.6 `vw_instalacoes`

```sql
CREATE OR REPLACE VIEW public.vw_instalacoes AS
SELECT
    inst.id_instalacao,
    inst.numero_contrato,
    cto.id_cliente,
    cto.id_produto,
    inst.data_agendamento,
    inst.data_instalacao,
    inst.status_instalacao,
    inst.tecnico_responsavel,
    (inst.data_instalacao - inst.data_agendamento) AS sla_instalacao_dias
FROM fat_instalacoes inst
LEFT JOIN fat_contratos cto
    ON cto.numero_contrato = inst.numero_contrato;
```

---

## 6.7 `vw_churn`

```sql
CREATE OR REPLACE VIEW public.vw_churn AS
SELECT
    canc.id_cancelamento,
    canc.numero_contrato,
    cto.id_cliente,
    cto.id_produto,
    canc.data_cancelamento,
    canc.motivo_cancelamento,
    canc.valor_mrr_perdido,
    d.year,
    d.month,
    d.month_name,
    d.year_month
FROM fat_cancelamentos canc
LEFT JOIN fat_contratos cto
    ON cto.numero_contrato = canc.numero_contrato
LEFT JOIN dim_date d
    ON d.date = canc.data_cancelamento;
```

Essas views funcionam como **tabelas fato semânticas** e são a base do modelo no Power BI