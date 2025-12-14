# 🔍 Views Analíticas (Camada Semântica)

As views abaixo formam a **camada semântica** consumida pelo Power BI (e por análises ad-hoc).  
Com a separação de domínios, as views foram divididas em:

- **Residencial (Fixa)**: `vw_res_*`
- **Móvel**: `vw_mov_*`
- **Consolidada (opcional)**: `vw_funil_consolidado`

Objetivo: transformar múltiplas tabelas fato em estruturas analíticas prontas para uso, evitando importar FATs diretamente no Power BI.

---

## 6.1 `vw_res_funil_vendas` (Residencial)

Funil residencial: **Lead → Carrinho → Pedido → Venda → Contrato**.  

**Granularidade (contrato):** 1 linha por **lead** (deduplicado por etapas com `ROW_NUMBER`).
Inclui enriquecimento com **produto** e dimensões de **canal/campanha**.

```sql
CREATE OR REPLACE VIEW public.vw_res_funil_vendas AS
WITH
-- 1) Lead = granularidade base (1 linha por lead)
leads_base AS (
    SELECT *
    FROM fat_res_leads
),
-- 2) Dedup Pedido por Lead (escolha do "principal": pedido mais recente)
pedidos_dedup AS (
    SELECT *
    FROM (
        SELECT
            p.*,
            ROW_NUMBER() OVER (PARTITION BY p.id_lead ORDER BY p.data_pedido DESC, p.id_pedido DESC) AS rn
        FROM fat_res_pedidos p
        WHERE p.id_lead IS NOT NULL
    ) x
    WHERE x.rn = 1
),
-- 3) Dedup Venda por Pedido (venda mais recente / final)
vendas_dedup AS (
    SELECT *
    FROM (
        SELECT
            v.*,
            ROW_NUMBER() OVER (PARTITION BY v.id_pedido ORDER BY v.data_venda DESC, v.id_venda DESC) AS rn
        FROM fat_res_vendas_brutas v
        WHERE v.id_pedido IS NOT NULL
    ) x
    WHERE x.rn = 1
),
-- 4) Contrato "principal" por Venda (quando existir 1:N no dataset)
contratos_dedup AS (
    SELECT *
    FROM (
        SELECT
            cto.*,
            ROW_NUMBER() OVER (PARTITION BY cto.numero_contrato ORDER BY cto.data_inicio DESC NULLS LAST) AS rn
        FROM fat_res_contratos cto
        WHERE cto.numero_contrato IS NOT NULL
    ) x
    WHERE x.rn = 1
)
SELECT
    -- Campos do Lead (explicitados para evitar ambiguidade na camada semântica)
    l.id_lead,
    l.data_lead,
    l.cpf_cnpj,
    l.nome,
    l.telefone,
    l.email,
    l.origem,
    l.nome_campanha,
    l.status_lead,
    l.id_pedido AS id_pedido_informado_no_lead,
    l.session_id,
    l.id_canal,
    l.id_campanha,

    -- Etapas do funil (pedido/venda/contrato)
    p.id_pedido,
    p.id_cliente,
    p.data_pedido,
    p.id_carrinho,
    v.id_venda,
    v.data_venda,
    v.valor_venda,
    v.valor_mensalidade,
    v.status_ativacao,
    cto.numero_contrato,
    cto.id_produto,
    pr.nome_produto,
    can.nome_canal,
    camp.nome_campanha AS campanha_dim_nome,
    'RESIDENCIAL'::varchar AS dominio
FROM leads_base l
LEFT JOIN pedidos_dedup p
    ON p.id_lead = l.id_lead
LEFT JOIN vendas_dedup v
    ON v.id_pedido = p.id_pedido
LEFT JOIN contratos_dedup cto
    ON cto.numero_contrato = v.numero_contrato
LEFT JOIN dim_produtos pr
    ON pr.id_produto = cto.id_produto
LEFT JOIN dim_canais can
    ON can.id_canal = l.id_canal
LEFT JOIN dim_campanhas camp
    ON camp.id_campanha = l.id_campanha;
```

---

## 6.2 `vw_res_carrinhos_analitico` (Residencial)

Visão de carrinhos residencial com agregações por carrinho (itens, quantidade e valor) e status analítico (**Convertido** / **Abandonado**).

```sql
CREATE OR REPLACE VIEW public.vw_res_carrinhos_analitico AS
SELECT
    c.id_carrinho,
    c.session_id,
    c.data_criacao AS data_carrinho,
    c.id_canal,
    c.id_campanha,
    can.nome_canal,
    camp.nome_campanha AS campanha_dim_nome,
    COUNT(i.id_item) AS qt_itens,
    SUM(i.quantidade) AS qt_total_produtos,
    SUM(i.valor_total) AS valor_total_itens,
    c.id_pedido,
    CASE
        WHEN c.id_pedido IS NOT NULL THEN 'Convertido'
        ELSE 'Abandonado'
    END AS status_carrinho_analitico,
    'RESIDENCIAL'::varchar AS dominio
FROM fat_res_carrinhos c
LEFT JOIN fat_res_carrinho_itens i
    ON i.id_carrinho = c.id_carrinho
LEFT JOIN dim_canais can
    ON can.id_canal = c.id_canal
LEFT JOIN dim_campanhas camp
    ON camp.id_campanha = c.id_campanha
GROUP BY
    c.id_carrinho,
    c.session_id,
    c.data_criacao,
    c.id_canal,
    c.id_campanha,
    can.nome_canal,
    camp.nome_campanha,
    c.id_pedido;
```

---

## 6.3 `vw_res_mrr` (Residencial)

MRR / receita mensal baseada em **contratos** (entidade recorrente residencial).  
Agregada por competência (YYYY-MM), com apoio de `dim_date` via `competencia`.

```sql
CREATE OR REPLACE VIEW public.vw_res_mrr AS
SELECT
    m.year,
    m.month,
    m.month_name,
    m.quarter,
    m.year_month,
    cto.numero_contrato,
    cto.id_cliente,
    cto.id_produto,
    SUM(COALESCE(f.valor_pago, f.valor_fatura)) AS receita_real_mes,
    SUM(COALESCE(canc.valor_mrr_perdido, 0)) AS mrr_perdido_mes,
    'RESIDENCIAL'::varchar AS dominio
FROM fat_res_contratos cto
JOIN fat_res_faturamento f
    ON f.numero_contrato = cto.numero_contrato
JOIN dim_month m
    ON m.year_month = f.competencia
LEFT JOIN fat_res_cancelamentos canc
    ON canc.numero_contrato = cto.numero_contrato
    AND TO_CHAR(canc.data_cancelamento, 'YYYY-MM') = m.year_month
GROUP BY
    m.year,
    m.month,
    m.month_name,
    m.quarter,
    m.year_month,
    cto.numero_contrato,
    cto.id_cliente,
    cto.id_produto;
```

---

## 6.4 `vw_res_churn` (Residencial)

Churn residencial por **contrato** (cancelamento).  
A view já traz enriquecimento com cliente/produto e atributos de tempo via `dim_date`.

```sql
CREATE OR REPLACE VIEW public.vw_res_churn AS
SELECT
    canc.*,
    cto.id_cliente,
    cto.id_produto,
    d.year,
    d.month,
    d.month_name,
    d.year_month,
    'RESIDENCIAL'::varchar AS dominio
FROM fat_res_cancelamentos canc
LEFT JOIN fat_res_contratos cto
    ON cto.numero_contrato = canc.numero_contrato
LEFT JOIN dim_date d
    ON d.date = canc.data_cancelamento;
```

---

## 6.5 `vw_mov_funil_vendas` (Móvel)

Funil móvel: **Lead → Pedido → Venda → Ativação de Linha (MSISDN)**.  

**Granularidade (contrato):** 1 linha por **pedido** (deduplicado por etapas com `ROW_NUMBER`).
A “jornada linha” no móvel é representada por **ativação da linha** (tabela `fat_mov_linhas_ativacoes`).

```sql
CREATE OR REPLACE VIEW public.vw_mov_funil_vendas AS
WITH
-- 1) Pedido = granularidade base (1 linha por pedido)
pedidos_base AS (
    SELECT *
    FROM fat_mov_pedidos
),
-- 2) Dedup Lead por Pedido (quando houver inconsistência 1:N)
leads_dedup AS (
    SELECT *
    FROM (
        SELECT
            l.*,
            ROW_NUMBER() OVER (PARTITION BY l.id_lead ORDER BY l.data_lead DESC, l.id_lead DESC) AS rn
        FROM fat_mov_leads l
        WHERE l.id_lead IS NOT NULL
    ) x
    WHERE x.rn = 1
),
-- 3) Dedup Venda por Pedido (venda mais recente / final)
vendas_dedup AS (
    SELECT *
    FROM (
        SELECT
            v.*,
            ROW_NUMBER() OVER (PARTITION BY v.id_pedido ORDER BY v.data_venda DESC, v.id_venda DESC) AS rn
        FROM fat_mov_vendas_brutas v
        WHERE v.id_pedido IS NOT NULL
    ) x
    WHERE x.rn = 1
),
-- 4) Dedup Linha por Venda (quando existir múltiplas ativações para a mesma venda)
linhas_dedup AS (
    SELECT *
    FROM (
        SELECT
            lin.*,
            ROW_NUMBER() OVER (PARTITION BY lin.id_venda ORDER BY lin.data_ativacao DESC NULLS LAST, lin.id_linha DESC) AS rn
        FROM fat_mov_linhas_ativacoes lin
        WHERE lin.id_venda IS NOT NULL
    ) x
    WHERE x.rn = 1
)
SELECT
    l.*,
    p.id_cliente,
    p.data_pedido,
    v.id_venda,
    v.data_venda,
    v.valor_venda,
    v.valor_mensalidade,
    lin.id_linha,
    lin.msisdn,
    lin.data_ativacao,
    lin.status_linha,
    lin.id_produto,
    pr.nome_produto,
    can.nome_canal,
    camp.nome_campanha AS campanha_dim_nome,
    'MOVEL'::varchar AS dominio
FROM pedidos_base p
LEFT JOIN leads_dedup l
    ON l.id_lead = p.id_lead
LEFT JOIN vendas_dedup v
    ON v.id_pedido = p.id_pedido
LEFT JOIN linhas_dedup lin
    ON lin.id_venda = v.id_venda
LEFT JOIN dim_produtos pr
    ON pr.id_produto = lin.id_produto
LEFT JOIN dim_canais can
    ON can.id_canal = COALESCE(p.id_canal, l.id_canal)
LEFT JOIN dim_campanhas camp
    ON camp.id_campanha = COALESCE(p.id_campanha, l.id_campanha);
```

---

## 6.6 `vw_mov_mrr` (Móvel)

MRR / receita mensal baseada em **linhas** (entidade recorrente móvel).  
Agregada por competência (YYYY-MM), com apoio de `dim_date` via `competencia`.

```sql
CREATE OR REPLACE VIEW public.vw_mov_mrr AS
SELECT
    m.year,
    m.month,
    m.month_name,
    m.quarter,
    m.year_month,
    lin.id_linha,
    lin.msisdn,
    lin.id_cliente,
    lin.id_produto,
    SUM(COALESCE(f.valor_pago, f.valor_fatura)) AS receita_real_mes,
    SUM(COALESCE(canc.valor_mrr_perdido, 0)) AS mrr_perdido_mes,
    'MOVEL'::varchar AS dominio
FROM fat_mov_linhas_ativacoes lin
JOIN fat_mov_faturamento f
    ON f.id_linha = lin.id_linha
JOIN dim_month m
    ON m.year_month = f.competencia
LEFT JOIN fat_mov_cancelamentos canc
    ON canc.id_linha = lin.id_linha
    AND TO_CHAR(canc.data_cancelamento, 'YYYY-MM') = m.year_month
GROUP BY
    m.year,
    m.month,
    m.month_name,
    m.quarter,
    m.year_month,
    lin.id_linha,
    lin.msisdn,
    lin.id_cliente,
    lin.id_produto;
```

---

## 6.7 `vw_mov_churn` (Móvel)

Churn móvel por **linha** (cancelamento).  
A view já traz enriquecimento com cliente/produto e atributos de tempo via `dim_date`.

```sql
CREATE OR REPLACE VIEW public.vw_mov_churn AS
SELECT
    canc.*,
    lin.msisdn,
    lin.id_cliente,
    lin.id_produto,
    d.year,
    d.month,
    d.month_name,
    d.year_month,
    'MOVEL'::varchar AS dominio
FROM fat_mov_cancelamentos canc
LEFT JOIN fat_mov_linhas_ativacoes lin
    ON lin.id_linha = canc.id_linha
LEFT JOIN dim_date d
    ON d.date = canc.data_cancelamento;
```

---

## 6.8 `vw_funil_consolidado` (Opcional)

View consolidada para análises executivas cross-domínio.  
Recomendação: usar como painel “executivo” e manter páginas específicas por domínio para análises detalhadas.

```sql
CREATE OR REPLACE VIEW public.vw_funil_consolidado AS
SELECT
    dominio,
    id_cliente,
    id_produto,
    id_canal,
    id_campanha,
    data_lead,
    data_pedido,
    data_venda,
    valor_venda,
    valor_mensalidade,
    id_lead,
    id_pedido,
    id_venda,
    numero_contrato,
    id_linha,
    msisdn
FROM (
    SELECT
        'RESIDENCIAL'::varchar AS dominio,
        p.id_cliente,
        cto.id_produto,
        l.id_canal,
        l.id_campanha,
        l.data_lead,
        p.data_pedido,
        v.data_venda,
        v.valor_venda,
        v.valor_mensalidade,
        l.id_lead,
        p.id_pedido,
        v.id_venda,
        cto.numero_contrato,
        NULL::bigint AS id_linha,
        NULL::varchar AS msisdn
    FROM fat_res_leads l
    LEFT JOIN fat_res_pedidos p
        ON p.id_lead = l.id_lead
    LEFT JOIN fat_res_vendas_brutas v
        ON v.id_pedido = p.id_pedido
    LEFT JOIN fat_res_contratos cto
        ON cto.numero_contrato = v.numero_contrato

    UNION ALL

    SELECT
        'MOVEL'::varchar AS dominio,
        p.id_cliente,
        lin.id_produto,
        l.id_canal,
        l.id_campanha,
        l.data_lead,
        p.data_pedido,
        v.data_venda,
        v.valor_venda,
        v.valor_mensalidade,
        l.id_lead,
        p.id_pedido,
        v.id_venda,
        NULL::varchar AS numero_contrato,
        lin.id_linha,
        lin.msisdn
    FROM fat_mov_leads l
    LEFT JOIN fat_mov_pedidos p
        ON p.id_lead = l.id_lead
    LEFT JOIN fat_mov_vendas_brutas v
        ON v.id_pedido = p.id_pedido
    LEFT JOIN fat_mov_linhas_ativacoes lin
        ON lin.id_venda = v.id_venda
) x;
```
