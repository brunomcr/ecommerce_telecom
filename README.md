# 📊 E-COMMERCE TELECOM – README COMPLETO (Versão Definitiva)

Este documento consolida **todo o projeto**, incluindo:

✔ Arquitetura  
✔ Modelagem dimensional completa  
✔ Scripts SQL de **todas** as tabelas DIM e FAT  
✔ Views analíticas finais  
✔ Fluxos do funil  
✔ Relações entre tabelas  
✔ Medidas DAX (Power BI)  
✔ Storytelling dos dashboards  
✔ Diagramas (Mermaid)  
✔ Regras de negócio  
✔ Glossário  
✔ Próximas etapas  

---

# 🧭 1. OBJETIVO DO PROJETO

Construir um Data Warehouse analítico para um e-commerce de telecomunicações, permitindo análise ponta a ponta do comportamento digital, conversão comercial e métricas financeiras como MRR. O DW serve como base única para dashboards Power BI e futuras integrações com modelos de machine learning.

```mermaid
flowchart LR

GA[GA Sessoes/Eventos] --> Leads
Leads --> Carrinhos
Carrinhos --> Pedidos
Pedidos --> Vendas
Vendas --> Contratos
Contratos --> Faturamento
Faturamento --> MRR
```

O DW serve como base única para:
- Dashboards em Power BI
- Funil de vendas completo
- Análise de abandono de carrinho
- Performance de campanhas
- Visão 360° do cliente
- Métricas financeiras (MRR, receita faturada)
- Futuras iniciativas de machine learning

---

## 1.1 Problema de Negócio

Atualmente, os dados de GA, leads, carrinhos, pedidos, vendas, contratos e faturamento estão distribuídos em múltiplas fontes, dificultando:
- entender o funil completo;
- medir abandono e conversão por canal/campanha;
- obter visão 360° do cliente;
- calcular MRR e receita recorrente;
- sustentar modelos preditivos.

O DW resolve esse problema consolidando tudo em um único modelo semântico.

```mermaid
flowchart LR

GA --> DW
CSVs --> DW
CRM --> DW

subgraph DW [Data Warehouse - PostgreSQL]
DIM --> FAT --> VIEWS
end

VIEWS --> PowerBI
```

# 🏛️ 2. ARQUITETURA DO PROJETO

Camadas principais:

1. **Camada de Dados (PostgreSQL / Data Warehouse)**
   - Tabelas DIM e FAT modeladas em estrela
   - Armazena dados consolidados de leads, carrinhos, pedidos, vendas, contratos, faturamento e GA

2. **Camada Semântica (Views SQL)**
   - Views analíticas para facilitar consumo pelo Power BI
   - Funis, visão 360 do cliente, MRR, carrinhos analíticos, vendas analíticas

3. **Camada de Visualização (Power BI)**
   - Modelo tabular
   - Medidas DAX
   - Dashboards com storytelling

4. **Camada Futuro (não implementada, mas prevista)**
   - Pipelines ETL (Airflow, dbt ou similar)
   - Modelos preditivos (propensão, churn, abandono)
   - Exposição de KPIs via API

---

# ⭐ 3. MODELO DIMENSIONAL (STAR SCHEMA)

A modelagem segue o padrão **estrela**, com dimensões desnormalizadas e fatos granulares.

### Dimensões principais:
- `dim_clientes`: cadastro do cliente
- `dim_date`: calendário diário
- `dim_month`: visão de mês (agregações mensais)
- `dim_produtos`: catálogo de produtos

### Fatos principais:
- `fat_leads`: geração de leads
- `fat_carrinhos`: carrinhos criados
- `fat_carrinho_itens`: itens por carrinho
- `fat_pedidos`: pedidos realizados
- `fat_vendas_brutas`: vendas
- `fat_contratos`: contratos gerados
- `fat_faturamento`: faturamento recorrente
- `fat_ga_sessoes`: sessões web (GA)
- `fat_ga_eventos`: eventos web (GA)

---

## 3.1 Diagrama Estrela (Mermaid)

```mermaid
erDiagram

    dim_clientes {
        bigint id_cliente PK
        varchar cpf_cnpj
        varchar nome
    }

    dim_produtos {
        bigint id_produto PK
        varchar nome_produto
    }

    dim_date {
        int date_key PK
        date date
        varchar year_month
    }

    dim_month {
        varchar year_month
        int year
        int month
        varchar month_name
        int quarter
    }

    fat_ga_sessoes {
        varchar session_id PK
    }

    fat_ga_eventos {
        bigint event_id PK
        varchar session_id
    }

    fat_leads {
        varchar id_lead PK
        date data_lead
        varchar session_id
        varchar cpf_cnpj
    }

    fat_carrinhos {
        varchar id_carrinho PK
        varchar session_id
        varchar id_lead
        date data_criacao
    }

    fat_carrinho_itens {
        bigint id_item PK
        varchar id_carrinho
        bigint id_produto
    }

    fat_pedidos {
        varchar id_pedido PK
        bigint id_cliente
        varchar id_carrinho
        varchar id_lead
        date data_pedido
    }

    fat_vendas_brutas {
        bigint id_venda PK
        varchar id_pedido
        varchar numero_contrato
        bigint id_cliente
        date data_venda
    }

    fat_contratos {
        varchar numero_contrato PK
        bigint id_cliente
        bigint id_produto
        date data_inicio
        date data_fim
    }

    fat_faturamento {
        bigint id_fatura PK
        varchar numero_contrato
        varchar competencia
        date data_vencimento
        date data_pagamento
    }


    %% RELACIONAMENTOS DIMENSIONAIS

    dim_clientes ||..o{ fat_pedidos : possui
    dim_clientes ||..o{ fat_vendas_brutas : possui
    dim_clientes ||..o{ fat_contratos : possui

    dim_produtos ||..o{ fat_carrinho_itens : contem
    dim_produtos ||..o{ fat_contratos : contratado

    %% dim_date como calendário central (BI)
    dim_date ||..o{ fat_leads : data_lead
    dim_date ||..o{ fat_carrinhos : data_criacao
    dim_date ||..o{ fat_pedidos : data_pedido
    dim_date ||..o{ fat_vendas_brutas : data_venda
    dim_date ||..o{ fat_faturamento : vencimento

    %% dim_month para agregação mensal (competência)
    dim_month ||..o{ fat_faturamento : competencia


    %% GA – camada digital
    fat_ga_sessoes ||..o{ fat_ga_eventos : gera


    %% JORNADA COMERCIAL
    fat_leads ||..o{ fat_carrinhos : gera
    fat_carrinhos ||..o{ fat_pedidos : converte
    fat_pedidos ||..o{ fat_vendas_brutas : vira_venda

    %% CONTRATO E FATURAMENTO
    fat_contratos ||..o{ fat_vendas_brutas : origem_contrato
    fat_contratos ||..o{ fat_faturamento : fatura
```

O diagrama ER acima representa o modelo lógico do DW.

---

# 📦 4. SCRIPTS SQL – TABELAS DIMENSÃO

## 4.1 `dim_clientes`
```sql
CREATE TABLE IF NOT EXISTS public.dim_clientes
(
    id_cliente bigint NOT NULL,
    cpf_cnpj character varying(20) COLLATE pg_catalog."default",
    nome character varying(150) COLLATE pg_catalog."default",
    data_cadastro date,
    telefone character varying(20) COLLATE pg_catalog."default",
    email character varying(150) COLLATE pg_catalog."default",
    origem_primeira_compra character varying(100) COLLATE pg_catalog."default",
    CONSTRAINT dim_clientes_pkey PRIMARY KEY (id_cliente)
);
```

## 4.2 `dim_date`
```sql
CREATE TABLE IF NOT EXISTS public.dim_date
(
    date_key integer NOT NULL,
    date date NOT NULL,
    year integer,
    quarter integer,
    month integer,
    month_name character varying(20) COLLATE pg_catalog."default",
    day integer,
    day_of_week integer,
    day_name character varying(20) COLLATE pg_catalog."default",
    week_of_year integer,
    is_weekend smallint,
    year_month character varying(7) COLLATE pg_catalog."default",
    CONSTRAINT dim_date_pkey PRIMARY KEY (date_key)
);
```

## 4.3 `dim_produtos`
```sql
CREATE TABLE IF NOT EXISTS public.dim_produtos
(
    id_produto bigint NOT NULL,
    nome_produto character varying(150) COLLATE pg_catalog."default",
    tipo_produto character varying(50) COLLATE pg_catalog."default",
    velocidade character varying(20) COLLATE pg_catalog."default",
    preco_lista numeric(12,2),
    descricao text COLLATE pg_catalog."default",
    ativo boolean,
    CONSTRAINT dim_produtos_pkey PRIMARY KEY (id_produto)
);
```

## 4.4 `dim_month`
```sql
CREATE TABLE IF NOT EXISTS public.dim_month
(
    year_month text COLLATE pg_catalog."default",
    year integer,
    month integer,
    month_name character varying(20) COLLATE pg_catalog."default",
    quarter integer
);
```


---

# 🧱 5. SCRIPTS SQL – TABELAS FATO

- **fat_ga_sessoes / fat_ga_eventos** → Topo de funil (comportamento digital)
- **fat_leads** → Usuários que se identificam (formulário, landing page)
- **fat_carrinhos / fat_carrinho_itens** → Intenção de compra (montagem de oferta)
- **fat_pedidos** → Confirmação comercial
- **fat_vendas_brutas** → Venda concluída
- **fat_contratos** → Serviço ativo
- **fat_faturamento** → Receita recorrente (MRR)

---

## 5.1 `fat_leads`
```sql
CREATE TABLE IF NOT EXISTS public.fat_leads
(
    id_lead character varying(20) COLLATE pg_catalog."default" NOT NULL,
    data_lead date,
    cpf_cnpj character varying(20) COLLATE pg_catalog."default",
    nome character varying(150) COLLATE pg_catalog."default",
    telefone character varying(20) COLLATE pg_catalog."default",
    email character varying(150) COLLATE pg_catalog."default",
    origem character varying(50) COLLATE pg_catalog."default",
    nome_campanha character varying(100) COLLATE pg_catalog."default",
    status_lead character varying(50) COLLATE pg_catalog."default",
    id_pedido character varying(20) COLLATE pg_catalog."default",
    session_id character varying(20) COLLATE pg_catalog."default",
    CONSTRAINT fat_leads_pkey PRIMARY KEY (id_lead)
);
```

## 5.2 `fat_carrinhos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_carrinhos
(
    id_carrinho character varying(20) COLLATE pg_catalog."default" NOT NULL,
    session_id character varying(20) COLLATE pg_catalog."default",
    id_lead character varying(20) COLLATE pg_catalog."default",
    cpf_cnpj character varying(20) COLLATE pg_catalog."default",
    origem character varying(50) COLLATE pg_catalog."default",
    nome_campanha character varying(100) COLLATE pg_catalog."default",
    data_criacao date,
    status_carrinho character varying(50) COLLATE pg_catalog."default",
    id_pedido character varying(20) COLLATE pg_catalog."default",
    valor_carrinho numeric(12,2),
    CONSTRAINT fat_carrinhos_pkey PRIMARY KEY (id_carrinho)
);
```

## 5.3 `fat_carrinho_itens`
```sql
CREATE TABLE IF NOT EXISTS public.fat_carrinho_itens
(
    id_item bigint NOT NULL,
    id_carrinho character varying(50) COLLATE pg_catalog."default",
    id_produto bigint,
    quantidade integer,
    valor_unitario numeric(12,2),
    valor_total numeric(12,2),
    CONSTRAINT fat_carrinho_itens_pkey PRIMARY KEY (id_item)
);
```

## 5.4 `fat_pedidos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_pedidos
(
    id_pedido character varying(20) COLLATE pg_catalog."default" NOT NULL,
    data_pedido date,
    id_cliente bigint,
    cpf_cnpj character varying(20) COLLATE pg_catalog."default",
    id_lead character varying(20) COLLATE pg_catalog."default",
    id_carrinho character varying(20) COLLATE pg_catalog."default",
    origem character varying(50) COLLATE pg_catalog."default",
    nome_campanha character varying(100) COLLATE pg_catalog."default",
    valor_pedido numeric(12,2),
    valor_produto numeric(12,2),
    status_pedido character varying(50) COLLATE pg_catalog."default",
    CONSTRAINT fat_pedidos_pkey PRIMARY KEY (id_pedido),
    CONSTRAINT fat_pedidos_id_cliente_fkey FOREIGN KEY (id_cliente)
        REFERENCES public.dim_clientes (id_cliente) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
;
```

## 5.5 `fat_vendas_brutas`
```sql
CREATE TABLE IF NOT EXISTS public.fat_vendas_brutas
(
    id_venda bigint NOT NULL,
    id_pedido character varying(20) COLLATE pg_catalog."default",
    numero_contrato character varying(20) COLLATE pg_catalog."default",
    data_venda date,
    id_cliente bigint,
    cpf_cnpj character varying(20) COLLATE pg_catalog."default",
    origem character varying(50) COLLATE pg_catalog."default",
    nome_campanha character varying(100) COLLATE pg_catalog."default",
    valor_venda numeric(12,2),
    valor_mensalidade numeric(12,2),
    status_ativacao character varying(50) COLLATE pg_catalog."default",
    CONSTRAINT fat_vendas_brutas_pkey PRIMARY KEY (id_venda)
);
```

## 5.6 `fat_contratos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_contratos
(
    numero_contrato character varying(20) COLLATE pg_catalog."default" NOT NULL,
    id_cliente bigint,
    data_inicio date,
    data_fim date,
    status_contrato character varying(50) COLLATE pg_catalog."default",
    id_produto bigint,
    valor_mensalidade numeric(12,2),
    valor_instalacao numeric(12,2),
    CONSTRAINT fat_contratos_pkey PRIMARY KEY (numero_contrato),
    CONSTRAINT fat_contratos_id_cliente_fkey FOREIGN KEY (id_cliente)
        REFERENCES public.dim_clientes (id_cliente) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fat_contratos_id_produto_fkey FOREIGN KEY (id_produto)
        REFERENCES public.dim_produtos (id_produto) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```

## 5.7 `fat_faturamento`
```sql
CREATE TABLE IF NOT EXISTS public.fat_faturamento
(
    id_fatura bigint NOT NULL,
    numero_contrato character varying(20) COLLATE pg_catalog."default",
    competencia character varying(7) COLLATE pg_catalog."default",
    valor_fatura numeric(12,2),
    valor_pago numeric(12,2),
    data_vencimento date,
    data_pagamento date,
    status_fatura character varying(50) COLLATE pg_catalog."default",
    CONSTRAINT fat_faturamento_pkey PRIMARY KEY (id_fatura),
    CONSTRAINT fat_faturamento_numero_contrato_fkey FOREIGN KEY (numero_contrato)
        REFERENCES public.fat_contratos (numero_contrato) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```

## 5.8 `fat_ga_eventos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_ga_eventos
(
    event_id bigint NOT NULL,
    session_id character varying(50) COLLATE pg_catalog."default",
    event_name character varying(100) COLLATE pg_catalog."default",
    event_timestamp timestamp without time zone,
    page_location character varying(300) COLLATE pg_catalog."default",
    event_value numeric(12,2),
    CONSTRAINT fat_ga_eventos_pkey PRIMARY KEY (event_id)
);
```

## 5.9 `fat_ga_sessoes`
```sql
CREATE TABLE IF NOT EXISTS public.fat_ga_sessoes
(
    session_id character varying(50) COLLATE pg_catalog."default" NOT NULL,
    data_sessao timestamp without time zone,
    source character varying(50) COLLATE pg_catalog."default",
    medium character varying(50) COLLATE pg_catalog."default",
    campaign character varying(100) COLLATE pg_catalog."default",
    device character varying(30) COLLATE pg_catalog."default",
    country character varying(50) COLLATE pg_catalog."default",
    city character varying(100) COLLATE pg_catalog."default",
    browser character varying(50) COLLATE pg_catalog."default",
    landing_page character varying(300) COLLATE pg_catalog."default",
    pageviews integer,
    engagement_time_sec integer,
    scroll_depth_percent integer,
    bounce smallint,
    converteu_lead smallint,
    converteu_carrinho smallint,
    CONSTRAINT fat_ga_sessoes_pkey PRIMARY KEY (session_id)
);
```

---

# 🔍 6. VIEWS ANALÍTICAS (CAMADA SEMÂNTICA)

## 6.1 `vw_funil_vendas`
```sql
CREATE OR REPLACE VIEW public.vw_funil_vendas AS
SELECT 
    l.id_lead,
    l.session_id,
    l.data_lead,
    l.origem AS lead_origem,
    l.nome_campanha AS lead_campanha,
    p.id_pedido,
    p.data_pedido,
    p.id_carrinho,
    v.id_venda,
    v.data_venda,
    v.valor_venda,
    v.valor_mensalidade,
    v.status_ativacao,
    c.numero_contrato,
    c.data_inicio AS data_contrato,
    c.valor_mensalidade AS valor_mensalidade_contrato,
    i.id_produto,
    pr.nome_produto,
    pr.preco_lista AS valor_produto,
    CASE WHEN p.id_pedido IS NOT NULL THEN 1 ELSE 0 END AS flag_virou_pedido,
    CASE WHEN v.id_venda IS NOT NULL THEN 1 ELSE 0 END AS flag_virou_venda,
    CASE WHEN c.numero_contrato IS NOT NULL THEN 1 ELSE 0 END AS flag_virou_contrato
FROM fat_leads l
LEFT JOIN fat_pedidos p ON p.id_lead = l.id_lead
LEFT JOIN fat_vendas_brutas v ON v.id_pedido = p.id_pedido
LEFT JOIN fat_contratos c ON c.numero_contrato = v.numero_contrato
LEFT JOIN fat_carrinho_itens i ON i.id_carrinho = p.id_carrinho
LEFT JOIN dim_produtos pr ON pr.id_produto = i.id_produto;
```

## 6.2 `vw_carrinhos_analitico`
```sql
CREATE OR REPLACE VIEW public.vw_carrinhos_analitico AS
SELECT 
    c.id_carrinho,
    c.session_id,
    c.data_criacao AS data_carrinho,
    c.origem,
    c.nome_campanha,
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
LEFT JOIN fat_carrinho_itens i ON i.id_carrinho = c.id_carrinho
GROUP BY c.id_carrinho, c.session_id, c.data_criacao, c.origem, c.nome_campanha, c.status_carrinho, c.id_pedido;
```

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
    COUNT(DISTINCT c.numero_contrato) AS qt_contratos,
    MIN(c.data_inicio) AS primeiro_contrato,
    MAX(c.data_inicio) AS ultimo_contrato,
    COUNT(DISTINCT f.id_fatura) AS qt_faturas,
    SUM(f.valor_fatura) AS receita_faturada_total,
    SUM(COALESCE(f.valor_pago,0)) AS receita_paga_total,
    SUM(f.valor_fatura - COALESCE(f.valor_pago,0)) AS receita_em_aberto
FROM dim_clientes cli
LEFT JOIN fat_pedidos p ON p.id_cliente = cli.id_cliente
LEFT JOIN fat_leads l ON l.cpf_cnpj = cli.cpf_cnpj
LEFT JOIN fat_vendas_brutas v ON v.id_cliente = cli.id_cliente
LEFT JOIN fat_contratos c ON c.id_cliente = cli.id_cliente
LEFT JOIN fat_faturamento f ON f.numero_contrato = c.numero_contrato
GROUP BY cli.id_cliente, cli.cpf_cnpj, cli.nome, cli.data_cadastro, cli.telefone, cli.email, cli.origem_primeira_compra;
```

## 6.4 `vw_mrr`
```sql
CREATE OR REPLACE VIEW public.vw_mrr AS
SELECT 
    d.year,
    d.month,
    d.month_name,
    d.year_month,
    c.numero_contrato,
    c.id_cliente,
    c.valor_mensalidade AS mensalidade_contrato,
    SUM(
        CASE WHEN f.valor_pago IS NOT NULL THEN f.valor_pago ELSE f.valor_fatura END
    ) AS receita_real_mes
FROM fat_contratos c
JOIN fat_faturamento f ON f.numero_contrato = c.numero_contrato
JOIN dim_date d ON TO_CHAR(d.date, 'YYYY-MM') = f.competencia
GROUP BY d.year, d.month, d.month_name, d.year_month, c.numero_contrato, c.id_cliente, c.valor_mensalidade;
```

## 6.5 `vw_vendas_analitico`
```sql
CREATE OR REPLACE VIEW public.vw_vendas_analitico AS
SELECT 
    v.id_venda,
    v.data_venda,
    v.valor_venda,
    v.valor_mensalidade,
    v.status_ativacao,
    p.id_pedido,
    p.origem AS origem_pedido,
    p.nome_campanha AS campanha_pedido,
    p.id_carrinho,
    i.id_produto,
    pr.nome_produto,
    pr.preco_lista AS valor_produto,
    v.id_cliente,
    v.cpf_cnpj,
    c.numero_contrato,
    c.data_inicio AS data_contrato,
    c.valor_mensalidade AS mensalidade_contrato,
    CASE WHEN c.numero_contrato IS NOT NULL THEN 1 ELSE 0 END AS flag_ativou_contrato
FROM fat_vendas_brutas v
LEFT JOIN fat_pedidos p ON p.id_pedido = v.id_pedido
LEFT JOIN fat_carrinho_itens i ON i.id_carrinho = p.id_carrinho
LEFT JOIN dim_produtos pr ON pr.id_produto = i.id_produto
LEFT JOIN fat_contratos c ON c.numero_contrato = v.numero_contrato;
```
---

# 📏 7. RELACIONAMENTOS ENTRE TABELAS (Power BI – Modelo Semântico)

No Power BI, **não utilizamos as tabelas FAT diretamente**.  
O modelo semântico é construído usando:

- **Tabelas Dimensão**
  - `dim_clientes`
  - `dim_produtos`
  - `dim_date`
  - `dim_month`

- **Views Analíticas (Fatos Semânticos)**
  - `vw_carrinhos_analitico`
  - `vw_funil_vendas`
  - `vw_cliente_360`
  - `vw_vendas_analitico`
  - `vw_mrr`

Essas views consolidam as tabelas fato do DW, fornecendo um modelo otimizado e apropriado para análises DAX.

---

## 📌 Tabela de Relacionamentos (Modelo Power BI)

| View (Fato Analítica)      | →   | Dimensão       | Chave de Relacionamento                 |
|----------------------------|-----|----------------|------------------------------------------|
| **vw_carrinhos_analitico** | →   | `dim_date`     | `data_carrinho` → `date`                 |
| vw_carrinhos_analitico     | →   | `dim_clientes` | `id_cliente` *(se aplicável)*            |
| vw_carrinhos_analitico     | →   | `dim_produtos` | `id_produto`                             |
| **vw_funil_vendas**        | →   | `dim_clientes` | `id_cliente`                             |
| vw_funil_vendas            | →   | `dim_produtos` | `id_produto`                             |
| vw_funil_vendas            | →   | `dim_date`     | `data_lead` / `data_pedido` / `data_venda` |
| **vw_vendas_analitico**    | →   | `dim_clientes` | `id_cliente`                             |
| vw_vendas_analitico        | →   | `dim_produtos` | `id_produto`                             |
| vw_vendas_analitico        | →   | `dim_date`     | `data_venda`                             |
| **vw_cliente_360**         | →   | `dim_clientes` | `id_cliente`                             |
| vw_cliente_360             | →   | `dim_date`     | Qualquer coluna de data usada como filtro |
| **vw_mrr**                 | →   | `dim_month`    | `year_month`                             |
| vw_mrr                     | →   | `dim_clientes` | `id_cliente`                             |

---

## 🧠 Observações Importantes

- As **views** funcionam como **tabelas fato** no Power BI.
- `dim_date` é o **calendário central** utilizado em todas as métricas temporais.
- `dim_month` é usada especificamente para análises de **MRR e faturamento mensal**.
- Os relacionamentos devem seguir o padrão **1 → N (Single Direction)** da dimensão para a view.




Cada fato com data → `dim_date.date_key`.

```mermaid
erDiagram

    %% DIMENSÕES
    dim_clientes ||..o{ vw_funil_vendas : cliente
    dim_clientes ||..o{ vw_cliente_360 : cliente
    dim_clientes ||..o{ vw_vendas_analitico : cliente
    dim_clientes ||..o{ vw_mrr : cliente

    dim_produtos ||..o{ vw_funil_vendas : produto
    dim_produtos ||..o{ vw_vendas_analitico : produto

    dim_date ||..o{ vw_funil_vendas : datas
    dim_date ||..o{ vw_vendas_analitico : datas
    dim_date ||..o{ vw_carrinhos_analitico : datas
    dim_date ||..o{ vw_cliente_360 : datas

    dim_month ||..o{ vw_mrr : competencia


    %% VIEWS PRINCIPAIS DO POWER BI
    vw_carrinhos_analitico {
        varchar id_carrinho
        date data_carrinho
        numeric valor_total_itens
        varchar status_carrinho_analitico
    }

    vw_funil_vendas {
        varchar id_lead
        varchar id_pedido
        varchar id_venda
        varchar numero_contrato
        bigint id_produto
        bigint id_cliente
    }

    vw_cliente_360 {
        bigint id_cliente
        date primeira_interacao
        numeric receita_total_vendas
        numeric receita_faturada
    }

    vw_vendas_analitico {
        bigint id_venda
        bigint id_cliente
        bigint id_produto
        varchar numero_contrato
    }

    vw_mrr {
        varchar numero_contrato
        varchar year_month
        numeric receita_real_mes
    }
```

---

# 📊 8. MEDIDAS DAX

As medidas abaixo compõem o modelo analítico utilizado nos dashboards de Funil de Vendas e Comportamento de Carrinhos. Foram organizadas em duas áreas funcionais: **Funil de Vendas** e **Carrinhos Analítico**.

---

# ⭐ **8.1 Medidas – Funil de Vendas (vw_funil_vendas)**

## Leads, Pedidos, Vendas e Contratos

### Total Leads
```DAX
Total Leads :=
DISTINCTCOUNT ( vw_funil_vendas[id_lead] )
```
Resumo: Quantidade de leads únicos gerados no período.

### Total Pedidos
```DAX
Total Pedidos :=
DISTINCTCOUNT ( vw_funil_vendas[id_pedido] )
```
Resumo: Quantidade de pedidos associados aos leads.

### Total Vendas
```DAX
Total Vendas :=
DISTINCTCOUNT ( vw_funil_vendas[id_venda] )
```
Resumo: Número de vendas concluídas.

### Total Contratos
```DAX
Total Contratos :=
DISTINCTCOUNT ( vw_funil_vendas[numero_contrato] )
```
Resumo: Número de contratos efetivamente ativados.

---

## KPIs Financeiros

### Valor Total Vendas
```DAX
Valor Total Vendas :=
SUM ( vw_funil_vendas[valor_venda] )
```
Resumo: Soma total do valor das vendas fechadas.

### Valor Total Mensalidade Contrato
```DAX
Valor Total Mensalidade Contrato :=
SUM ( vw_funil_vendas[valor_mensalidade] )
```
Resumo: Soma das mensalidades dos contratos ativos (MRR potencial).

---

## Tickets Médios

### Ticket Médio de Venda
```DAX
Ticket Médio Venda :=
DIVIDE ( [Valor Total Vendas], [Total Vendas] )
```
Resumo: Valor médio das vendas realizadas.

### Ticket Médio de Mensalidade
```DAX
Ticket Médio Mensalidade :=
DIVIDE ( [Valor Total Mensalidade Contrato], [Total Contratos] )
```
Resumo: Mensalidade média dos contratos ativados.

---

## Taxas de Conversão do Funil

### Conversão Lead → Pedido (%)
```DAX
Conv Lead → Pedido (%) :=
DIVIDE ( [Total Pedidos], [Total Leads] )
```
Resumo: Mede a eficiência da etapa inicial do funil.

### Conversão Pedido → Venda (%)
```DAX
Conv Pedido → Venda (%) :=
DIVIDE ( [Total Vendas], [Total Pedidos] )
```
Resumo: Conversão entre intenção de compra e venda concluída.

### Conversão Venda → Contrato (%)
```DAX
Conv Venda → Contrato (%) :=
DIVIDE ( [Total Contratos], [Total Vendas] )
```
Resumo: Avalia o sucesso da ativação do serviço.

### Conversão Lead → Contrato (%)
```DAX
Conv Lead → Contrato (%) :=
DIVIDE ( [Total Contratos], [Total Leads] )
```
Resumo: Eficiência total do funil completo.

---

# ⭐ **8.2 Medidas – Carrinhos Analítico (vw_carrinhos_analitico)**

## Volumes de Carrinhos

### Total Carrinhos
```DAX
Total Carrinhos :=
DISTINCTCOUNT ( vw_carrinhos_analitico[id_carrinho] )
```
Resumo: Total de carrinhos criados.

### Carrinhos Convertidos
```DAX
Carrinhos Convertidos :=
CALCULATE ( [Total Carrinhos], vw_carrinhos_analitico[status_carrinho] = "Convertido" )
```
Resumo: Carrinhos que se transformaram em pedido.

### Carrinhos Abandonados
```DAX
Carrinhos Abandonados :=
CALCULATE ( [Total Carrinhos], vw_carrinhos_analitico[status_carrinho] = "Abandonado" )
```
Resumo: Carrinhos encerrados sem conversão.

---

## Taxas de Conversão e Abandono

### Conversão Carrinho → Pedido (%)
```DAX
Taxa Conversão Carrinho → Pedido (%) :=
DIVIDE ( [Carrinhos Convertidos], [Total Carrinhos] )
```
Resumo: Percentual de carrinhos monetizados.

### Taxa de Abandono de Carrinho (%)
```DAX
Taxa Abandono Carrinho (%) :=
DIVIDE ( [Carrinhos Abandonados], [Total Carrinhos] )
```
Resumo: Percentual de carrinhos que não avançaram no funil.

---

## KPIs Financeiros do Carrinho

### Valor Total dos Carrinhos
```DAX
Valor Total Carrinhos :=
SUM ( vw_carrinhos_analitico[valor_total_itens] )
```
Resumo: Valor agregado de todos os carrinhos.

### Valor de Carrinhos Convertidos
```DAX
Valor Carrinhos Convertidos :=
CALCULATE ( [Valor Total Carrinhos], vw_carrinhos_analitico[status_carrinho] = "Convertido" )
```
Resumo: Valor total monetizado.

### Valor de Carrinhos Abandonados
```DAX
Valor Carrinhos Abandonados :=
CALCULATE ( [Valor Total Carrinhos], vw_carrinhos_analitico[status_carrinho] = "Abandonado" )
```
Resumo: Potencial financeiro perdido.

---

## Tickets Médios

### Ticket Médio Geral
```DAX
Ticket Médio Carrinho :=
DIVIDE ( [Valor Total Carrinhos], [Total Carrinhos] )
```
Resumo: Ticket médio de todos os carrinhos.

### Ticket Médio Convertido
```DAX
Ticket Médio Carrinho Convertido :=
DIVIDE ( [Valor Carrinhos Convertidos], [Carrinhos Convertidos] )
```
Resumo: Ticket médio dos carrinhos que converteram.

### Ticket Médio Abandonado
```DAX
Ticket Médio Carrinho Abandonado :=
DIVIDE ( [Valor Carrinhos Abandonados], [Carrinhos Abandonados] )
```
Resumo: Ticket médio dos carrinhos que não converteram.

---

## Comportamento de Itens

### Quantidade Média de Itens por Carrinho
```DAX
Qtd Média Itens por Carrinho :=
AVERAGEX (
    VALUES ( vw_carrinhos_analitico[id_carrinho] ),
    CALCULATE ( SUM ( vw_carrinhos_analitico[qtde_itens] ) )
)
```
Resumo: Média de itens adicionados por carrinho.

### Quantidade Média de Produtos Distintos
```DAX
Qtd Média Produtos por Carrinho :=
AVERAGEX (
    VALUES ( vw_carrinhos_analitico[id_carrinho] ),
    CALCULATE ( DISTINCTCOUNT ( vw_carrinhos_analitico[id_produto] ) )
)
```
Resumo: Variedade média de produtos adicionados.




---

# 🖼️ 9. STORYTELLING DOS DASHBOARDS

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

1. KPIs gerais (Leads, Pedidos, Vendas, Contratos, MRR)  
2. Gráfico de conversão ao longo do tempo  
3. Funil Lead → Pedido → Venda → Contrato  
4. Campanhas com melhor e pior performance  
5. Origem com melhor e pior performance  
6. MRR por mês (usando `vw_mrr`)  
7. Visão 360° de clientes (usando `vw_cliente_360`)  

---

# 🧠 10. GLOSSÁRIO DO PROJETO, REGRAS DE NEGÓCIO e ASSUMPTIONS

## 10.1. Glossário

**Lead** – Registro de interesse de um potencial cliente, geralmente capturado via formulário.  
**Sessão (GA)** – Conjunto de interações de um usuário no site/app em um período.  
**Carrinho** – Estrutura criada quando o usuário seleciona um ou mais produtos para compra.  
**Pedido** – Confirmação de intenção de compra.  
**Venda** – Pedido aprovado/comercialmente concluído.  
**Contrato** – Relação formal ativa de serviço com o cliente.  
**Faturamento** – Emissão de faturas associadas a contratos.  
**MRR** – Monthly Recurring Revenue, receita recorrente mensal.  
**Abandono de Carrinho** – Carrinho sem pedido associado após determinada janela de tempo.  
**Origem / Canal** – De onde veio o tráfego (orgânico, pago, social, e-mail, etc.).  
**Campanha** – Grupo de esforços de marketing identificado por nome.  

---

## 10.2. Regras de Negócio (Resumo)

- Um **lead** é identificado por `id_lead` e pode estar associado a um `session_id` (GA) e a um CPF/CNPJ.  
- Um **carrinho** é considerado **convertido** quando possui `id_pedido` não nulo.  
- Um carrinho é **abandonado** quando **não** possui `id_pedido`.  
- Um **pedido** é a ponte entre carrinho e venda; se não houver venda, pode indicar problema de aprovação ou desistência.  
- Uma **venda** está associada a um **contrato** via `numero_contrato`.  
- Um **contrato** gera múltiplas faturas (tabela `fat_faturamento`).  
- **MRR** é calculado por competência (YYYY-MM) com base nas faturas (`vw_mrr`).  

---

## 10.3. Assumptions e Limitações

- Os dados são **sintéticos** (não reais).  
- IDs (id_cliente, id_pedido, id_venda etc.) são gerados artificialmente.  
- A camada GA (`fat_ga_sessoes` e `fat_ga_eventos`) é simulada.  
- Não há integração real com sistemas de billing/CRM.  
- As regras de abandono de carrinho não consideram janelas dinâmicas de tempo, apenas a existência ou não de pedido.  
- O modelo é focado em **análise** (BI), não em **processamento transacional**.  

---

# 🚀 11. PRÓXIMAS ETAPAS

- Criar pipelines ETL para alimentar automaticamente as tabelas FAT/DIM.  
- Implementar validações de qualidade de dados (data quality).  
- Criar modelos de machine learning para:  
  - Predição de abandono de carrinho  
  - Propensão de compra  
  - Churn de contrato  
- Expor KPIs via APIs para outros sistemas.  

---
