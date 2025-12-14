# 🟦 Dimensões – Dicionário de Dados e Scripts

As dimensões são **compartilhadas** entre os domínios **Residencial** e **Móvel**.  
Isso garante consistência nas análises por cliente, produto, tempo e aquisição (canal/campanha).

---

## 3.1.1 DIM_CLIENTES – Dicionário de Dados

| Campo | Tipo | Descrição de Negócio | Observações |
|------|------|-----------------------|-------------|
| id_cliente | bigint | Identificador único do cliente | PK |
| cpf_cnpj | varchar(20) | Documento do cliente | Pode existir em ambos os domínios |
| nome | varchar(150) | Nome do cliente | |
| data_cadastro | date | Data do cadastro | |
| telefone | varchar(20) | Telefone | Opcional |
| email | varchar(150) | E-mail | Opcional |
| origem_primeira_compra | varchar(100) | Origem do primeiro relacionamento | Opcional |
| segmento_cliente | varchar(30) | Segmento do cliente | RESIDENCIAL / MOVEL / MIX (opcional) |

### Script SQL – `dim_clientes`
```sql
CREATE TABLE IF NOT EXISTS public.dim_clientes
(
    id_cliente bigint NOT NULL,
    cpf_cnpj character varying(20),
    nome character varying(150),
    data_cadastro date,
    telefone character varying(20),
    email character varying(150),
    origem_primeira_compra character varying(100),
    segmento_cliente character varying(30),
    CONSTRAINT dim_clientes_pkey PRIMARY KEY (id_cliente)
);
```

---

## 3.1.2 DIM_PRODUTOS – Dicionário de Dados

| Campo | Tipo | Descrição de Negócio | Observações |
|------|------|-----------------------|-------------|
| id_produto | bigint | Identificador do produto | PK |
| nome_produto | varchar(150) | Nome do produto | |
| tipo_produto | varchar(20) | Domínio do produto | RESIDENCIAL / MOVEL |
| categoria_produto | varchar(50) | Categoria | Ex.: Internet, TV, Pós, Controle |
| velocidade | varchar(20) | Velocidade do plano | Tipicamente residencial |
| preco_lista | numeric(12,2) | Preço de lista | |
| descricao | text | Descrição | Opcional |
| ativo | boolean | Flag de produto ativo | True/False |

### Script SQL – `dim_produtos`
```sql
CREATE TABLE IF NOT EXISTS public.dim_produtos
(
    id_produto bigint NOT NULL,
    nome_produto character varying(150),
    tipo_produto character varying(20),
    categoria_produto character varying(50),
    velocidade character varying(20),
    preco_lista numeric(12,2),
    descricao text,
    ativo boolean,
    CONSTRAINT dim_produtos_pkey PRIMARY KEY (id_produto)
);
```

---

## 3.1.3 DIM_DATE – Dicionário de Dados

| Campo | Tipo | Descrição |
|------|------|-----------|
| date_key | int | Chave substituta (YYYYMMDD) |
| date | date | Data real |
| year | int | Ano |
| quarter | int | Trimestre |
| month | int | Mês |
| month_name | varchar(20) | Nome do mês |
| day | int | Dia do mês |
| day_of_week | int | Dia da semana (1–7) |
| day_name | varchar(20) | Nome do dia |
| week_of_year | int | Semana do ano |
| is_weekend | smallint | 1 = sábado/domingo |
| year_month | varchar(7) | Competência mensal (YYYY-MM) |

### Script SQL – `dim_date`
```sql
CREATE TABLE IF NOT EXISTS public.dim_date
(
    date_key integer NOT NULL,
    date date NOT NULL,
    year integer,
    quarter integer,
    month integer,
    month_name character varying(20),
    day integer,
    day_of_week integer,
    day_name character varying(20),
    week_of_year integer,
    is_weekend smallint,
    year_month character varying(7),
    CONSTRAINT dim_date_pkey PRIMARY KEY (date_key)
);
```

---

## 3.1.4 DIM_MONTH – Dicionário de Dados

| Campo | Tipo | Descrição |
|------|------|-----------|
| year_month | varchar(7) | Competência mensal (YYYY-MM) | PK |
| year | int | Ano | |
| month | int | Mês | |
| month_name | varchar(20) | Nome do mês | |
| quarter | int | Trimestre | |

### Script SQL – `dim_month`
```sql
CREATE TABLE IF NOT EXISTS public.dim_month
(
    year_month character varying(7) NOT NULL,
    year integer,
    month integer,
    month_name character varying(20),
    quarter integer,
    CONSTRAINT dim_month_pkey PRIMARY KEY (year_month)
);
```

---

## 3.1.5 DIM_CANAIS – Dicionário de Dados

| Campo | Tipo | Descrição de Negócio | Observações |
|------|------|-----------------------|-------------|
| id_canal | bigint | Identificador do canal | PK |
| nome_canal | varchar(100) | Nome do canal | Ex.: Google Ads, Orgânico |
| tipo_canal | varchar(50) | Tipo de canal | Pago, Orgânico, Social, E-mail |
| categoria | varchar(50) | Categoria | Branding, Performance, Retenção |
| canal_grupo | varchar(50) | Grupo executivo de canal | Afiliados, Orgânico, Mídia Paga, Parceiros |
| midia_tipo | varchar(30) | Tipo de mídia | Search, Social, Display, Referral, E-mail |

### Script SQL – `dim_canais`
```sql
CREATE TABLE IF NOT EXISTS public.dim_canais
(
    id_canal bigint NOT NULL,
    nome_canal character varying(100),
    tipo_canal character varying(50),
    categoria character varying(50),
    canal_grupo character varying(50),
    midia_tipo character varying(30),
    CONSTRAINT dim_canais_pkey PRIMARY KEY (id_canal)
);
```

---

## 3.1.6 DIM_CAMPANHAS – Dicionário de Dados

| Campo | Tipo | Descrição de Negócio | Observações |
|------|------|-----------------------|-------------|
| id_campanha | bigint | Identificador da campanha | PK |
| nome_campanha | varchar(150) | Nome da campanha | UTM ou nome interno |
| data_inicio | date | Data de início | |
| data_fim | date | Data de fim | Pode ser nulo |
| orcamento | numeric(14,2) | Orçamento planejado | Opcional |
| custo_total | numeric(14,2) | Custo realizado | Opcional |
| tipo_campanha | varchar(50) | Tipo de campanha | Branding, Performance, CRM |
| campanha_objetivo | varchar(30) | Objetivo da campanha | Aquisição, Retenção, Upsell |

### Script SQL – `dim_campanhas`
```sql
CREATE TABLE IF NOT EXISTS public.dim_campanhas
(
    id_campanha bigint NOT NULL,
    nome_campanha character varying(150),
    data_inicio date,
    data_fim date,
    orcamento numeric(14,2),
    custo_total numeric(14,2),
    tipo_campanha character varying(50),
    campanha_objetivo character varying(30),
    CONSTRAINT dim_campanhas_pkey PRIMARY KEY (id_campanha)
);
```
