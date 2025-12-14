# 🟥 Tabelas Fato – Dicionário de Dados e Scripts

As tabelas fato estão separadas por domínio para refletir a realidade de telecom:

- **Residencial (Fixa)**: jornada com carrinho e instalação → prefixo `fat_res_`
- **Móvel**: jornada com ativação/linha (MSISDN) → prefixo `fat_mov_`
- **Digitais (GA)**: compartilhadas → prefixo `fat_ga_`

---

# 3.2 Fatos Digitais (GA) – Compartilhados

## 3.2.1 FAT_GA_SESSOES – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| session_id | varchar(50) | ID da sessão | PK |
| data_sessao | timestamp | Data/hora da sessão | |
| data_sessao_date | date | Data (derivada) da sessão | Usada para join com dim_date |
| source | varchar(50) | Source (UTM/GA) | |
| medium | varchar(50) | Medium (UTM/GA) | |
| campaign | varchar(100) | Campaign (UTM/GA) | |
| device | varchar(30) | Dispositivo | Desktop/Mobile |
| country | varchar(50) | País | |
| city | varchar(100) | Cidade | |
| browser | varchar(50) | Navegador | |
| landing_page | varchar(300) | Página de entrada | |
| pageviews | int | Pageviews na sessão | |
| engagement_time_sec | int | Tempo engajado (s) | |
| scroll_depth_percent | int | Profundidade de scroll (%) | |
| bounce | smallint | Indicador de bounce | 1/0 |
| converteu_lead | smallint | Sessão gerou lead | 1/0 |
| converteu_carrinho | smallint | Sessão gerou carrinho | 1/0 (Residencial) |

### Script SQL – `fat_ga_sessoes`
```sql
CREATE TABLE IF NOT EXISTS public.fat_ga_sessoes
(
    session_id varchar(50) NOT NULL,
    data_sessao timestamp,
    data_sessao_date date GENERATED ALWAYS AS (data_sessao::date) STORED,
    source varchar(50),
    medium varchar(50),
    campaign varchar(100),
    device varchar(30),
    country varchar(50),
    city varchar(100),
    browser varchar(50),
    landing_page varchar(300),
    pageviews int,
    engagement_time_sec int,
    scroll_depth_percent int,
    bounce smallint,
    converteu_lead smallint,
    converteu_carrinho smallint,
    CONSTRAINT fat_ga_sessoes_pkey PRIMARY KEY (session_id)
);

-- Índice recomendado para joins com dim_date
CREATE INDEX IF NOT EXISTS idx_fat_ga_sessoes_data_sessao_date
    ON public.fat_ga_sessoes (data_sessao_date);
```

---

## 3.2.2 FAT_GA_EVENTOS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| event_id | bigint | Identificador do evento | PK |
| session_id | varchar(50) | Sessão relacionada | FK |
| event_name | varchar(100) | Nome do evento | |
| event_timestamp | timestamp | Data/hora do evento | |
| event_date | date | Data (derivada) do evento | Usada para join com dim_date |
| page_location | varchar(300) | URL da página | |
| event_value | numeric(12,2) | Valor do evento | Opcional |

### Script SQL – `fat_ga_eventos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_ga_eventos
(
    event_id bigint NOT NULL,
    session_id varchar(50),
    event_name varchar(100),
    event_timestamp timestamp,
    event_date date GENERATED ALWAYS AS (event_timestamp::date) STORED,
    page_location varchar(300),
    event_value numeric(12,2),
    CONSTRAINT fat_ga_eventos_pkey PRIMARY KEY (event_id)
);

-- Índice recomendado para joins com dim_date
CREATE INDEX IF NOT EXISTS idx_fat_ga_eventos_event_date
    ON public.fat_ga_eventos (event_date);
```

---

# 3.3 Fatos – Residencial (prefixo `fat_res_`)

## 3.3.1 FAT_RES_LEADS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_lead | varchar(20) | Identificador do lead | PK |
| data_lead | date | Data do lead | |
| cpf_cnpj | varchar(20) | Documento | |
| nome | varchar(150) | Nome do lead | |
| telefone | varchar(20) | Telefone | Opcional |
| email | varchar(150) | E-mail | Opcional |
| origem | varchar(50) | Origem bruta | UTM/source raw |
| nome_campanha | varchar(100) | Campanha bruta | UTM/campaign raw |
| status_lead | varchar(50) | Status do lead | |
| id_pedido | varchar(20) | Pedido associado | Opcional |
| session_id | varchar(50) | Sessão GA | FK fat_ga_sessoes |
| id_canal | bigint | Canal normalizado | FK dim_canais |
| id_campanha | bigint | Campanha normalizada | FK dim_campanhas |

### Script SQL – `fat_res_leads`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_leads
(
    id_lead varchar(20) NOT NULL,
    data_lead date,
    cpf_cnpj varchar(20),
    nome varchar(150),
    telefone varchar(20),
    email varchar(150),
    origem varchar(50),
    nome_campanha varchar(100),
    status_lead varchar(50),
    id_pedido varchar(20),
    session_id varchar(50),
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_res_leads_pkey PRIMARY KEY (id_lead)
);
```

---

## 3.3.2 FAT_RES_CARRINHOS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_carrinho | varchar(20) | Identificador do carrinho | PK |
| session_id | varchar(50) | Sessão GA | |
| id_lead | varchar(20) | Lead associado | FK |
| cpf_cnpj | varchar(20) | Documento | |
| origem | varchar(50) | Origem bruta | |
| nome_campanha | varchar(100) | Campanha bruta | |
| data_criacao | date | Data criação | |
| status_carrinho | varchar(50) | Status carrinho | |
| id_pedido | varchar(20) | Pedido associado | Se convertido |
| valor_carrinho | numeric(12,2) | Valor do carrinho | |
| id_canal | bigint | Canal normalizado | FK |
| id_campanha | bigint | Campanha normalizada | FK |

### Script SQL – `fat_res_carrinhos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_carrinhos
(
    id_carrinho varchar(20) NOT NULL,
    session_id varchar(50),
    id_lead varchar(20),
    cpf_cnpj varchar(20),
    origem varchar(50),
    nome_campanha varchar(100),
    data_criacao date,
    status_carrinho varchar(50),
    id_pedido varchar(20),
    valor_carrinho numeric(12,2),
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_res_carrinhos_pkey PRIMARY KEY (id_carrinho)
);
```

---

## 3.3.3 FAT_RES_CARRINHO_ITENS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_item | bigint | Identificador do item | PK |
| id_carrinho | varchar(50) | Carrinho | FK |
| id_produto | bigint | Produto | FK dim_produtos |
| quantidade | int | Quantidade | |
| valor_unitario | numeric(12,2) | Valor unitário | |
| valor_total | numeric(12,2) | Valor total | |

### Script SQL – `fat_res_carrinho_itens`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_carrinho_itens
(
    id_item bigint NOT NULL,
    id_carrinho varchar(50),
    id_produto bigint,
    quantidade int,
    valor_unitario numeric(12,2),
    valor_total numeric(12,2),
    CONSTRAINT fat_res_carrinho_itens_pkey PRIMARY KEY (id_item)
);
```

---

## 3.3.4 FAT_RES_PEDIDOS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_pedido | varchar(20) | Identificador do pedido | PK |
| data_pedido | date | Data do pedido | |
| id_cliente | bigint | Cliente | FK dim_clientes |
| cpf_cnpj | varchar(20) | Documento | |
| id_lead | varchar(20) | Lead | FK |
| id_carrinho | varchar(20) | Carrinho | FK |
| origem | varchar(50) | Origem bruta | |
| nome_campanha | varchar(100) | Campanha bruta | |
| valor_pedido | numeric(12,2) | Valor pedido | |
| valor_produto | numeric(12,2) | Valor produto | |
| status_pedido | varchar(50) | Status do pedido | |
| id_canal | bigint | Canal normalizado | FK |
| id_campanha | bigint | Campanha normalizada | FK |

### Script SQL – `fat_res_pedidos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_pedidos
(
    id_pedido varchar(20) NOT NULL,
    data_pedido date,
    id_cliente bigint,
    cpf_cnpj varchar(20),
    id_lead varchar(20),
    id_carrinho varchar(20),
    origem varchar(50),
    nome_campanha varchar(100),
    valor_pedido numeric(12,2),
    valor_produto numeric(12,2),
    status_pedido varchar(50),
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_res_pedidos_pkey PRIMARY KEY (id_pedido)
);
```

---

## 3.3.5 FAT_RES_VENDAS_BRUTAS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_venda | bigint | Identificador da venda | PK |
| id_pedido | varchar(20) | Pedido | FK |
| numero_contrato | varchar(20) | Contrato | FK (quando aplicável) |
| data_venda | date | Data da venda | |
| id_cliente | bigint | Cliente | FK |
| cpf_cnpj | varchar(20) | Documento | |
| valor_venda | numeric(12,2) | Valor bruto | |
| valor_mensalidade | numeric(12,2) | Mensalidade estimada | |
| status_ativacao | varchar(50) | Status (venda/ativação) | |
| id_canal | bigint | Canal normalizado | FK |
| id_campanha | bigint | Campanha normalizada | FK |

### Script SQL – `fat_res_vendas_brutas`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_vendas_brutas
(
    id_venda bigint NOT NULL,
    id_pedido varchar(20),
    numero_contrato varchar(20),
    data_venda date,
    id_cliente bigint,
    cpf_cnpj varchar(20),
    origem varchar(50),
    nome_campanha varchar(100),
    valor_venda numeric(12,2),
    valor_mensalidade numeric(12,2),
    status_ativacao varchar(50),
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_res_vendas_brutas_pkey PRIMARY KEY (id_venda)
);
```

---

## 3.3.6 FAT_RES_CONTRATOS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| numero_contrato | varchar(20) | Número do contrato | PK |
| id_cliente | bigint | Cliente | FK dim_clientes |
| id_produto | bigint | Produto | FK dim_produtos |
| data_inicio | date | Início do contrato | |
| data_fim | date | Fim do contrato | Pode ser nulo |
| status_contrato | varchar(50) | Status | |
| valor_mensalidade | numeric(12,2) | Mensalidade do contrato | |
| valor_instalacao | numeric(12,2) | Valor de instalação | Opcional |

### Script SQL – `fat_res_contratos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_contratos
(
    numero_contrato varchar(20) NOT NULL,
    id_cliente bigint,
    id_produto bigint,
    data_inicio date,
    data_fim date,
    status_contrato varchar(50),
    valor_mensalidade numeric(12,2),
    valor_instalacao numeric(12,2),
    CONSTRAINT fat_res_contratos_pkey PRIMARY KEY (numero_contrato)
);
```

---

## 3.3.7 FAT_RES_FATURAMENTO – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_fatura | bigint | Identificador da fatura | PK |
| numero_contrato | varchar(20) | Contrato | FK |
| competencia | varchar(7) | Competência (YYYY-MM) | Join com dim_month/dim_date |
| valor_fatura | numeric(12,2) | Valor faturado | |
| valor_pago | numeric(12,2) | Valor pago | Pode ser nulo |
| data_vencimento | date | Vencimento | |
| data_pagamento | date | Pagamento | Pode ser nulo |
| status_fatura | varchar(50) | Status | Em aberto/Pago etc. |

### Script SQL – `fat_res_faturamento`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_faturamento
(
    id_fatura bigint NOT NULL,
    numero_contrato varchar(20),
    competencia varchar(7),
    valor_fatura numeric(12,2),
    valor_pago numeric(12,2),
    data_vencimento date,
    data_pagamento date,
    status_fatura varchar(50),
    CONSTRAINT fat_res_faturamento_pkey PRIMARY KEY (id_fatura)
);
```

---

## 3.3.8 FAT_RES_INSTALACOES – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_instalacao | bigint | Identificador da instalação | PK |
| numero_contrato | varchar(20) | Contrato | FK |
| data_agendamento | date | Data agendamento | |
| data_instalacao | date | Data instalação | |
| status_instalacao | varchar(50) | Status | |
| tecnico_responsavel | varchar(150) | Técnico | Opcional |

### Script SQL – `fat_res_instalacoes`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_instalacoes
(
    id_instalacao bigint NOT NULL,
    numero_contrato varchar(20),
    data_agendamento date,
    data_instalacao date,
    status_instalacao varchar(50),
    tecnico_responsavel varchar(150),
    CONSTRAINT fat_res_instalacoes_pkey PRIMARY KEY (id_instalacao)
);
```

---

## 3.3.9 FAT_RES_CANCELAMENTOS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_cancelamento | bigint | Identificador do cancelamento | PK |
| numero_contrato | varchar(20) | Contrato | FK |
| data_cancelamento | date | Data do cancelamento | |
| motivo_cancelamento | varchar(100) | Motivo | |
| valor_mrr_perdido | numeric(12,2) | MRR perdido estimado | Opcional |

### Script SQL – `fat_res_cancelamentos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_res_cancelamentos
(
    id_cancelamento bigint NOT NULL,
    numero_contrato varchar(20),
    data_cancelamento date,
    motivo_cancelamento varchar(100),
    valor_mrr_perdido numeric(12,2),
    CONSTRAINT fat_res_cancelamentos_pkey PRIMARY KEY (id_cancelamento)
);
```

---

# 3.4 Fatos – Móvel (prefixo `fat_mov_`)

## 3.4.1 FAT_MOV_LEADS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_lead | varchar(20) | Identificador do lead | PK |
| data_lead | date | Data do lead | |
| cpf_cnpj | varchar(20) | Documento | |
| nome | varchar(150) | Nome do lead | |
| telefone | varchar(20) | Telefone | Opcional |
| email | varchar(150) | E-mail | Opcional |
| origem | varchar(50) | Origem bruta | |
| nome_campanha | varchar(100) | Campanha bruta | |
| status_lead | varchar(50) | Status | |
| id_pedido | varchar(20) | Pedido associado | Opcional |
| session_id | varchar(50) | Sessão GA | FK |
| id_canal | bigint | Canal normalizado | FK |
| id_campanha | bigint | Campanha normalizada | FK |

### Script SQL – `fat_mov_leads`
```sql
CREATE TABLE IF NOT EXISTS public.fat_mov_leads
(
    id_lead varchar(20) NOT NULL,
    data_lead date,
    cpf_cnpj varchar(20),
    nome varchar(150),
    telefone varchar(20),
    email varchar(150),
    origem varchar(50),
    nome_campanha varchar(100),
    status_lead varchar(50),
    id_pedido varchar(20),
    session_id varchar(50),
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_mov_leads_pkey PRIMARY KEY (id_lead)
);
```

---

## 3.4.2 FAT_MOV_PEDIDOS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_pedido | varchar(20) | Identificador do pedido | PK |
| data_pedido | date | Data | |
| id_cliente | bigint | Cliente | FK dim_clientes |
| cpf_cnpj | varchar(20) | Documento | |
| id_lead | varchar(20) | Lead | FK |
| origem | varchar(50) | Origem bruta | |
| nome_campanha | varchar(100) | Campanha bruta | |
| valor_pedido | numeric(12,2) | Valor | |
| status_pedido | varchar(50) | Status | |
| id_canal | bigint | Canal normalizado | FK |
| id_campanha | bigint | Campanha normalizada | FK |

### Script SQL – `fat_mov_pedidos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_mov_pedidos
(
    id_pedido varchar(20) NOT NULL,
    data_pedido date,
    id_cliente bigint,
    cpf_cnpj varchar(20),
    id_lead varchar(20),
    origem varchar(50),
    nome_campanha varchar(100),
    valor_pedido numeric(12,2),
    status_pedido varchar(50),
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_mov_pedidos_pkey PRIMARY KEY (id_pedido)
);
```

---

## 3.4.3 FAT_MOV_VENDAS_BRUTAS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_venda | bigint | Identificador da venda | PK |
| id_pedido | varchar(20) | Pedido | FK |
| data_venda | date | Data da venda | |
| id_cliente | bigint | Cliente | FK |
| cpf_cnpj | varchar(20) | Documento | |
| valor_venda | numeric(12,2) | Valor bruto | |
| valor_mensalidade | numeric(12,2) | Mensalidade estimada | |
| status_ativacao | varchar(50) | Status | |
| id_canal | bigint | Canal normalizado | FK |
| id_campanha | bigint | Campanha normalizada | FK |

### Script SQL – `fat_mov_vendas_brutas`
```sql
CREATE TABLE IF NOT EXISTS public.fat_mov_vendas_brutas
(
    id_venda bigint NOT NULL,
    id_pedido varchar(20),
    data_venda date,
    id_cliente bigint,
    cpf_cnpj varchar(20),
    origem varchar(50),
    nome_campanha varchar(100),
    valor_venda numeric(12,2),
    valor_mensalidade numeric(12,2),
    status_ativacao varchar(50),
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_mov_vendas_brutas_pkey PRIMARY KEY (id_venda)
);
```

---

## 3.4.4 FAT_MOV_LINHAS_ATIVACOES – Dicionário de Dados (linha = ativação)

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_linha | bigint | Identificador da linha | PK |
| msisdn | varchar(20) | Número da linha | Opcional (simulação) |
| id_cliente | bigint | Cliente | FK dim_clientes |
| id_produto | bigint | Plano | FK dim_produtos (tipo_produto=MOVEL) |
| id_venda | bigint | Venda origem | FK fat_mov_vendas_brutas |
| data_ativacao | date | Data de ativação | |
| status_linha | varchar(30) | Status da linha | Ativa/Suspensa/Cancelada |
| tipo_chip | varchar(10) | Tipo de chip | SIM/eSIM |
| flag_portabilidade | smallint | Portabilidade | 1/0 |
| id_canal | bigint | Canal normalizado | FK |
| id_campanha | bigint | Campanha normalizada | FK |

### Script SQL – `fat_mov_linhas_ativacoes`
```sql
CREATE TABLE IF NOT EXISTS public.fat_mov_linhas_ativacoes
(
    id_linha bigint NOT NULL,
    msisdn varchar(20),
    id_cliente bigint,
    id_produto bigint,
    id_venda bigint,
    data_ativacao date,
    status_linha varchar(30),
    tipo_chip varchar(10),
    flag_portabilidade smallint,
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_mov_linhas_ativacoes_pkey PRIMARY KEY (id_linha)
);
```

---

## 3.4.5 FAT_MOV_FATURAMENTO – Dicionário de Dados (por linha)

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_fatura | bigint | Identificador da fatura | PK |
| id_linha | bigint | Linha | FK |
| competencia | varchar(7) | Competência (YYYY-MM) | |
| valor_fatura | numeric(12,2) | Valor faturado | |
| valor_pago | numeric(12,2) | Valor pago | Pode ser nulo |
| data_vencimento | date | Vencimento | |
| data_pagamento | date | Pagamento | Pode ser nulo |
| status_fatura | varchar(50) | Status | |

### Script SQL – `fat_mov_faturamento`
```sql
CREATE TABLE IF NOT EXISTS public.fat_mov_faturamento
(
    id_fatura bigint NOT NULL,
    id_linha bigint,
    competencia varchar(7),
    valor_fatura numeric(12,2),
    valor_pago numeric(12,2),
    data_vencimento date,
    data_pagamento date,
    status_fatura varchar(50),
    CONSTRAINT fat_mov_faturamento_pkey PRIMARY KEY (id_fatura)
);
```

---

## 3.4.6 FAT_MOV_CANCELAMENTOS – Dicionário de Dados (por linha)

| Campo | Tipo | Descrição | Observações |
|------|------|-----------|-------------|
| id_cancelamento | bigint | Identificador do cancelamento | PK |
| id_linha | bigint | Linha | FK |
| data_cancelamento | date | Data do cancelamento | |
| motivo_cancelamento | varchar(100) | Motivo | |
| valor_mrr_perdido | numeric(12,2) | MRR perdido estimado | Opcional |

### Script SQL – `fat_mov_cancelamentos`
```sql
CREATE TABLE IF NOT EXISTS public.fat_mov_cancelamentos
(
    id_cancelamento bigint NOT NULL,
    id_linha bigint,
    data_cancelamento date,
    motivo_cancelamento varchar(100),
    valor_mrr_perdido numeric(12,2),
    CONSTRAINT fat_mov_cancelamentos_pkey PRIMARY KEY (id_cancelamento)
);
```


---

# 3.5 Constraints e Índices (Recomendado)

Esta seção complementa o DW com **FKs** e **índices básicos** para melhorar consistência e performance de queries/views.

> Observação: os `CREATE TABLE` acima permanecem intencionais e simples.  
> Aplique os `ALTER TABLE` e `CREATE INDEX` abaixo conforme necessidade.

## 3.5.1 FKs principais (Dimensões)

```sql
-- =========================
-- FAT_RES_*
-- =========================

ALTER TABLE public.fat_res_leads
  ADD CONSTRAINT fk_fat_res_leads_canal
  FOREIGN KEY (id_canal) REFERENCES public.dim_canais(id_canal);

ALTER TABLE public.fat_res_leads
  ADD CONSTRAINT fk_fat_res_leads_campanha
  FOREIGN KEY (id_campanha) REFERENCES public.dim_campanhas(id_campanha);

ALTER TABLE public.fat_res_leads
  ADD CONSTRAINT fk_fat_res_leads_session
  FOREIGN KEY (session_id) REFERENCES public.fat_ga_sessoes(session_id);

ALTER TABLE public.fat_res_pedidos
  ADD CONSTRAINT fk_fat_res_pedidos_cliente
  FOREIGN KEY (id_cliente) REFERENCES public.dim_clientes(id_cliente);

ALTER TABLE public.fat_res_pedidos
  ADD CONSTRAINT fk_fat_res_pedidos_canal
  FOREIGN KEY (id_canal) REFERENCES public.dim_canais(id_canal);

ALTER TABLE public.fat_res_pedidos
  ADD CONSTRAINT fk_fat_res_pedidos_campanha
  FOREIGN KEY (id_campanha) REFERENCES public.dim_campanhas(id_campanha);

ALTER TABLE public.fat_res_carrinho_itens
  ADD CONSTRAINT fk_fat_res_carrinho_itens_produto
  FOREIGN KEY (id_produto) REFERENCES public.dim_produtos(id_produto);

ALTER TABLE public.fat_res_vendas_brutas
  ADD CONSTRAINT fk_fat_res_vendas_brutas_cliente
  FOREIGN KEY (id_cliente) REFERENCES public.dim_clientes(id_cliente);

ALTER TABLE public.fat_res_vendas_brutas
  ADD CONSTRAINT fk_fat_res_vendas_brutas_canal
  FOREIGN KEY (id_canal) REFERENCES public.dim_canais(id_canal);

ALTER TABLE public.fat_res_vendas_brutas
  ADD CONSTRAINT fk_fat_res_vendas_brutas_campanha
  FOREIGN KEY (id_campanha) REFERENCES public.dim_campanhas(id_campanha);

ALTER TABLE public.fat_res_contratos
  ADD CONSTRAINT fk_fat_res_contratos_cliente
  FOREIGN KEY (id_cliente) REFERENCES public.dim_clientes(id_cliente);

ALTER TABLE public.fat_res_contratos
  ADD CONSTRAINT fk_fat_res_contratos_produto
  FOREIGN KEY (id_produto) REFERENCES public.dim_produtos(id_produto);

-- Competência mensal (MRR)
ALTER TABLE public.fat_res_faturamento
  ADD CONSTRAINT fk_fat_res_faturamento_competencia
  FOREIGN KEY (competencia) REFERENCES public.dim_month(year_month);

-- =========================
-- FAT_MOV_*
-- =========================

ALTER TABLE public.fat_mov_leads
  ADD CONSTRAINT fk_fat_mov_leads_canal
  FOREIGN KEY (id_canal) REFERENCES public.dim_canais(id_canal);

ALTER TABLE public.fat_mov_leads
  ADD CONSTRAINT fk_fat_mov_leads_campanha
  FOREIGN KEY (id_campanha) REFERENCES public.dim_campanhas(id_campanha);

ALTER TABLE public.fat_mov_leads
  ADD CONSTRAINT fk_fat_mov_leads_session
  FOREIGN KEY (session_id) REFERENCES public.fat_ga_sessoes(session_id);

ALTER TABLE public.fat_mov_pedidos
  ADD CONSTRAINT fk_fat_mov_pedidos_cliente
  FOREIGN KEY (id_cliente) REFERENCES public.dim_clientes(id_cliente);

ALTER TABLE public.fat_mov_pedidos
  ADD CONSTRAINT fk_fat_mov_pedidos_canal
  FOREIGN KEY (id_canal) REFERENCES public.dim_canais(id_canal);

ALTER TABLE public.fat_mov_pedidos
  ADD CONSTRAINT fk_fat_mov_pedidos_campanha
  FOREIGN KEY (id_campanha) REFERENCES public.dim_campanhas(id_campanha);

ALTER TABLE public.fat_mov_vendas_brutas
  ADD CONSTRAINT fk_fat_mov_vendas_brutas_cliente
  FOREIGN KEY (id_cliente) REFERENCES public.dim_clientes(id_cliente);

ALTER TABLE public.fat_mov_vendas_brutas
  ADD CONSTRAINT fk_fat_mov_vendas_brutas_canal
  FOREIGN KEY (id_canal) REFERENCES public.dim_canais(id_canal);

ALTER TABLE public.fat_mov_vendas_brutas
  ADD CONSTRAINT fk_fat_mov_vendas_brutas_campanha
  FOREIGN KEY (id_campanha) REFERENCES public.dim_campanhas(id_campanha);

ALTER TABLE public.fat_mov_linhas_ativacoes
  ADD CONSTRAINT fk_fat_mov_linhas_cliente
  FOREIGN KEY (id_cliente) REFERENCES public.dim_clientes(id_cliente);

ALTER TABLE public.fat_mov_linhas_ativacoes
  ADD CONSTRAINT fk_fat_mov_linhas_produto
  FOREIGN KEY (id_produto) REFERENCES public.dim_produtos(id_produto);

ALTER TABLE public.fat_mov_linhas_ativacoes
  ADD CONSTRAINT fk_fat_mov_linhas_canal
  FOREIGN KEY (id_canal) REFERENCES public.dim_canais(id_canal);

ALTER TABLE public.fat_mov_linhas_ativacoes
  ADD CONSTRAINT fk_fat_mov_linhas_campanha
  FOREIGN KEY (id_campanha) REFERENCES public.dim_campanhas(id_campanha);

-- Competência mensal (MRR)
ALTER TABLE public.fat_mov_faturamento
  ADD CONSTRAINT fk_fat_mov_faturamento_competencia
  FOREIGN KEY (competencia) REFERENCES public.dim_month(year_month);
```

## 3.5.2 Índices mínimos (performance)

```sql
-- Dimensões (PK já indexadas pelo PostgreSQL)

-- FAT_RES
CREATE INDEX IF NOT EXISTS idx_fat_res_leads_id_canal       ON public.fat_res_leads(id_canal);
CREATE INDEX IF NOT EXISTS idx_fat_res_leads_id_campanha    ON public.fat_res_leads(id_campanha);
CREATE INDEX IF NOT EXISTS idx_fat_res_leads_session_id     ON public.fat_res_leads(session_id);

CREATE INDEX IF NOT EXISTS idx_fat_res_pedidos_id_cliente   ON public.fat_res_pedidos(id_cliente);
CREATE INDEX IF NOT EXISTS idx_fat_res_pedidos_id_lead      ON public.fat_res_pedidos(id_lead);
CREATE INDEX IF NOT EXISTS idx_fat_res_pedidos_id_carrinho  ON public.fat_res_pedidos(id_carrinho);
CREATE INDEX IF NOT EXISTS idx_fat_res_pedidos_data_pedido  ON public.fat_res_pedidos(data_pedido);

CREATE INDEX IF NOT EXISTS idx_fat_res_vendas_id_pedido     ON public.fat_res_vendas_brutas(id_pedido);
CREATE INDEX IF NOT EXISTS idx_fat_res_vendas_data_venda    ON public.fat_res_vendas_brutas(data_venda);
CREATE INDEX IF NOT EXISTS idx_fat_res_vendas_num_contrato  ON public.fat_res_vendas_brutas(numero_contrato);

CREATE INDEX IF NOT EXISTS idx_fat_res_contratos_id_cliente ON public.fat_res_contratos(id_cliente);
CREATE INDEX IF NOT EXISTS idx_fat_res_contratos_id_produto ON public.fat_res_contratos(id_produto);

CREATE INDEX IF NOT EXISTS idx_fat_res_faturamento_comp     ON public.fat_res_faturamento(competencia);
CREATE INDEX IF NOT EXISTS idx_fat_res_cancelamentos_data   ON public.fat_res_cancelamentos(data_cancelamento);

-- FAT_MOV
CREATE INDEX IF NOT EXISTS idx_fat_mov_leads_id_canal       ON public.fat_mov_leads(id_canal);
CREATE INDEX IF NOT EXISTS idx_fat_mov_leads_id_campanha    ON public.fat_mov_leads(id_campanha);
CREATE INDEX IF NOT EXISTS idx_fat_mov_leads_session_id     ON public.fat_mov_leads(session_id);

CREATE INDEX IF NOT EXISTS idx_fat_mov_pedidos_id_cliente   ON public.fat_mov_pedidos(id_cliente);
CREATE INDEX IF NOT EXISTS idx_fat_mov_pedidos_id_lead      ON public.fat_mov_pedidos(id_lead);
CREATE INDEX IF NOT EXISTS idx_fat_mov_pedidos_data_pedido  ON public.fat_mov_pedidos(data_pedido);

CREATE INDEX IF NOT EXISTS idx_fat_mov_vendas_id_pedido     ON public.fat_mov_vendas_brutas(id_pedido);
CREATE INDEX IF NOT EXISTS idx_fat_mov_vendas_data_venda    ON public.fat_mov_vendas_brutas(data_venda);

CREATE INDEX IF NOT EXISTS idx_fat_mov_linhas_id_venda      ON public.fat_mov_linhas_ativacoes(id_venda);
CREATE INDEX IF NOT EXISTS idx_fat_mov_linhas_id_cliente    ON public.fat_mov_linhas_ativacoes(id_cliente);
CREATE INDEX IF NOT EXISTS idx_fat_mov_linhas_id_produto    ON public.fat_mov_linhas_ativacoes(id_produto);
CREATE INDEX IF NOT EXISTS idx_fat_mov_linhas_data_ativacao ON public.fat_mov_linhas_ativacoes(data_ativacao);

CREATE INDEX IF NOT EXISTS idx_fat_mov_faturamento_comp     ON public.fat_mov_faturamento(competencia);
CREATE INDEX IF NOT EXISTS idx_fat_mov_cancelamentos_data   ON public.fat_mov_cancelamentos(data_cancelamento);
```
