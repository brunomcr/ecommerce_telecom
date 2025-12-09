# 🟦 Dimensões – Dicionário de Dados e Scripts

## 3.1.1 DIM_CLIENTES – Dicionário de Dados

| Campo | Tipo | Descrição de Negócio | Observações |
|-------|------|-----------------------|-------------|
| id_cliente | bigint | Identificador único do cliente | Chave primária |
| cpf_cnpj | varchar(20) | Documento informado pelo cliente | Usado para reconciliação com leads |
| nome | varchar(150) | Nome completo | |
| data_cadastro | date | Data da primeira compra | Preenchido via venda |
| telefone | varchar(20) | Telefone informado | Pode ser nulo |
| email | varchar(150) | E-mail cadastrado | Pode ser nulo |
| origem_primeira_compra | varchar(100) | Canal que originou a primeira venda | Ex.: Google Ads |

### Script SQL – `dim_clientes`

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

---

## 3.1.2 DIM_PRODUTOS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|--------|------|-----------|-------------|
| id_produto | bigint | Identificador do produto | PK |
| nome_produto | varchar(150) | Nome comercial | |
| tipo_produto | varchar(50) | Categoria | Internet, Móvel |
| velocidade | varchar(20) | Velocidade do plano | Apenas internet |
| preco_lista | numeric(12,2) | Preço público | |
| descricao | text | Descritivo do produto | |
| ativo | boolean | Produto ativo ou não | True/False |

### Script SQL – `dim_produtos`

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

---

## 3.1.3 DIM_DATE – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| date_key | int | Chave substituta (YYYYMMDD) |
| date | date | Data real |
| year | int | Ano |
| quarter | int | Trimestre |
| month | int | Mês |
| month_name | varchar | Nome do mês |
| day | int | Dia |
| day_of_week | int | 1–7 |
| day_name | varchar | Nome do dia |
| week_of_year | int | Semana do ano |
| is_weekend | smallint | 1 = sábado/domingo |
| year_month | varchar | Competência YYYY-MM |

### Script SQL – `dim_date`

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

---

## 3.1.4 DIM_MONTH – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| year_month | varchar | Competência mensal |
| year | int | Ano |
| month | int | Mês |
| month_name | varchar | Nome do mês |
| quarter | int | Trimestre |

### Script SQL – `dim_month`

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

## 3.1.5 DIM_CANAIS – Dicionário de Dados

Dimensão de canais de aquisição, normalizando as origens de tráfego utilizadas nas tabelas fato.

| Campo | Tipo | Descrição de Negócio | Observações |
|--------|------|----------------------|-------------|
| id_canal | bigint | Identificador único do canal | Chave primária |
| nome_canal | varchar(100) | Nome do canal | Ex.: Google Ads, Orgânico, Social |
| tipo_canal | varchar(50) | Tipo de canal | Pago, Orgânico, Social, E-mail etc. |
| categoria | varchar(50) | Categoria de marketing | Branding, Performance, Retenção etc. |

### Script SQL – `dim_canais`

```sql
CREATE TABLE IF NOT EXISTS public.dim_canais
(
    id_canal bigint NOT NULL,
    nome_canal character varying(100) COLLATE pg_catalog."default",
    tipo_canal character varying(50) COLLATE pg_catalog."default",
    categoria character varying(50) COLLATE pg_catalog."default",
    CONSTRAINT dim_canais_pkey PRIMARY KEY (id_canal)
);
```

---

## 3.1.6 DIM_CAMPANHAS – Dicionário de Dados

Dimensão de campanhas de marketing, permitindo análises de ROI, CAC e performance por campanha.

| Campo | Tipo | Descrição de Negócio | Observações |
|--------|------|----------------------|-------------|
| id_campanha | bigint | Identificador único da campanha | Chave primária |
| nome_campanha | varchar(150) | Nome da campanha | Geralmente UTM ou nome interno |
| data_inicio | date | Início da campanha | |
| data_fim | date | Fim da campanha | Pode ser nulo (campanha em aberto) |
| orcamento | numeric(14,2) | Orçamento planejado | Opcional |
| custo_total | numeric(14,2) | Custo realizado | Opcional |
| tipo_campanha | varchar(50) | Tipo | Branding, Performance, CRM, Retenção etc. |

### Script SQL – `dim_campanhas`

```sql
CREATE TABLE IF NOT EXISTS public.dim_campanhas
(
    id_campanha bigint NOT NULL,
    nome_campanha character varying(150) COLLATE pg_catalog."default",
    data_inicio date,
    data_fim date,
    orcamento numeric(14,2),
    custo_total numeric(14,2),
    tipo_campanha character varying(50) COLLATE pg_catalog."default",
    CONSTRAINT dim_campanhas_pkey PRIMARY KEY (id_campanha)
);
```
