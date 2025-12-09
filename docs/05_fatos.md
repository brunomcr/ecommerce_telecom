# 🟥 Tabelas Fato – Dicionário de Dados e Scripts

## 3.2.1 FAT_LEADS – Dicionário de Dados

| Campo | Tipo | Descrição | Observações |
|--------|------|-----------|-------------|
| id_lead | varchar | Identificador único do lead | PK |
| data_lead | date | Data do lead | |
| cpf_cnpj | varchar | Documento informado | Pode conter erros |
| nome | varchar | Nome informado | Pode ter ruído |
| telefone | varchar | Telefone | Opcional |
| email | varchar | E-mail | Opcional |
| origem | varchar(50) | Canal (texto original) | Mantido para referência bruta |
| nome_campanha | varchar(100) | Nome da campanha (texto original) | Mantido para referência bruta |
| status_lead | varchar(50) | Status comercial | |
| id_pedido | varchar | Pedido gerado | Pode ser nulo |
| session_id | varchar | Sessão GA associada | |
| id_canal | bigint | Canal normalizado | FK → dim_canais |
| id_campanha | bigint | Campanha normalizada | FK → dim_campanhas |

### Script SQL – `fat_leads`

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
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_leads_pkey PRIMARY KEY (id_lead),
    CONSTRAINT fat_leads_id_canal_fkey FOREIGN KEY (id_canal)
        REFERENCES public.dim_canais (id_canal) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fat_leads_id_campanha_fkey FOREIGN KEY (id_campanha)
        REFERENCES public.dim_campanhas (id_campanha) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```

---

## 3.2.2 FAT_CARRINHOS – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| id_carrinho | varchar | Identificador do carrinho |
| session_id | varchar | Sessão GA |
| id_lead | varchar | Lead vinculado |
| cpf_cnpj | varchar | Documento informado |
| origem | varchar | Canal (texto original) |
| nome_campanha | varchar | Campanha (texto original) |
| data_criacao | date | Data do carrinho |
| status_carrinho | varchar | Aberto / Abandonado / Convertido |
| id_pedido | varchar | Pedido relacionado |
| valor_carrinho | numeric | Valor total do carrinho |
| id_canal | bigint | Canal normalizado | 
| id_campanha | bigint | Campanha normalizada |

### Script SQL – `fat_carrinhos`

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
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_carrinhos_pkey PRIMARY KEY (id_carrinho),
    CONSTRAINT fat_carrinhos_id_canal_fkey FOREIGN KEY (id_canal)
        REFERENCES public.dim_canais (id_canal) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fat_carrinhos_id_campanha_fkey FOREIGN KEY (id_campanha)
        REFERENCES public.dim_campanhas (id_campanha) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```

---

## 3.2.3 FAT_CARRINHO_ITENS – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| id_item | bigint | Identificador do item |
| id_carrinho | varchar | FK do carrinho |
| id_produto | bigint | Produto selecionado |
| quantidade | int | Quantidade adicionada |
| valor_unitario | numeric | Preço unitário |
| valor_total | numeric | Quantidade × Valor Unitário |

### Script SQL – `fat_carrinho_itens`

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

---

## 3.2.4 FAT_PEDIDOS – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| id_pedido | varchar | Identificador do pedido |
| data_pedido | date | Data de criação |
| id_cliente | bigint | Cliente associado |
| cpf_cnpj | varchar | Documento |
| id_lead | varchar | Lead de origem |
| id_carrinho | varchar | Carrinho de origem |
| origem | varchar | Canal (texto original) |
| nome_campanha | varchar | Campanha (texto original) |
| valor_pedido | numeric | Total financeiro |
| valor_produto | numeric | Total dos produtos |
| status_pedido | varchar | Aprovado / Cancelado / Pendente |
| id_canal | bigint | Canal normalizado |
| id_campanha | bigint | Campanha normalizada |

### Script SQL – `fat_pedidos`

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
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_pedidos_pkey PRIMARY KEY (id_pedido),
    CONSTRAINT fat_pedidos_id_cliente_fkey FOREIGN KEY (id_cliente)
        REFERENCES public.dim_clientes (id_cliente) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fat_pedidos_id_canal_fkey FOREIGN KEY (id_canal)
        REFERENCES public.dim_canais (id_canal) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fat_pedidos_id_campanha_fkey FOREIGN KEY (id_campanha)
        REFERENCES public.dim_campanhas (id_campanha) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
;
```

---

## 3.2.5 FAT_VENDAS_BRUTAS – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| id_venda | bigint | Identificador da venda |
| id_pedido | varchar | Pedido associado |
| numero_contrato | varchar | Contrato gerado |
| data_venda | date | Data da venda |
| id_cliente | bigint | Cliente |
| cpf_cnpj | varchar | Documento |
| origem | varchar | Canal (texto original) |
| nome_campanha | varchar | Campanha (texto original) |
| valor_venda | numeric | Valor da venda |
| valor_mensalidade | numeric | MRR previsto |
| status_ativacao | varchar | Ativado / Pendente |
| id_canal | bigint | Canal normalizado |
| id_campanha | bigint | Campanha normalizada |

### Script SQL – `fat_vendas_brutas`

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
    id_canal bigint,
    id_campanha bigint,
    CONSTRAINT fat_vendas_brutas_pkey PRIMARY KEY (id_venda),
    CONSTRAINT fat_vendas_brutas_id_canal_fkey FOREIGN KEY (id_canal)
        REFERENCES public.dim_canais (id_canal) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fat_vendas_brutas_id_campanha_fkey FOREIGN KEY (id_campanha)
        REFERENCES public.dim_campanhas (id_campanha) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```

---

## 3.2.6 FAT_CONTRATOS – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| numero_contrato | varchar | Identificador único | PK |
| id_cliente | bigint | Cliente associado |
| data_inicio | date | Início da vigência |
| data_fim | date | Cancelamento |
| status_contrato | varchar | Ativo / Cancelado |
| id_produto | bigint | Produto contratado |
| valor_mensalidade | numeric | Valor recorrente |
| valor_instalacao | numeric | Taxa de instalação |

### Script SQL – `fat_contratos`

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

---

## 3.2.7 FAT_FATURAMENTO – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| id_fatura | bigint | Identificador único | PK |
| numero_contrato | varchar | Contrato correspondente |
| competencia | varchar | Competência (YYYY-MM) |
| valor_fatura | numeric | Valor emitido |
| valor_pago | numeric | Valor pago |
| data_vencimento | date | Vencimento |
| data_pagamento | date | Pagamento |
| status_fatura | varchar | Pago / Aberto / Atrasado |

### Script SQL – `fat_faturamento`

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

---

## 3.2.8 FAT_GA_EVENTOS – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| event_id | bigint | Identificador do evento |
| session_id | varchar | Sessão associada |
| event_name | varchar | Nome do evento |
| event_timestamp | timestamp | Momento |
| page_location | varchar | URL onde ocorreu |
| event_value | numeric | Valor associado |

### Script SQL – `fat_ga_eventos`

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

---

## 3.2.9 FAT_GA_SESSOES – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| session_id | varchar | ID da sessão GA |
| data_sessao | timestamp | Início da sessão |
| source | varchar | Fonte (UTM) |
| medium | varchar | Meio (UTM) |
| campaign | varchar | Campanha (UTM) |
| device | varchar | Dispositivo |
| country | varchar | País |
| city | varchar | Cidade |
| browser | varchar | Navegador |
| landing_page | varchar | Página inicial |
| pageviews | int | Páginas vistas |
| engagement_time_sec | int | Tempo engajado |
| scroll_depth_percent | int | Profundidade de rolagem |
| bounce | smallint | Bounce (0/1) |
| converteu_lead | smallint | Criou lead |
| converteu_carrinho | smallint | Criou carrinho |

### Script SQL – `fat_ga_sessoes`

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

## 3.2.10 FAT_INSTALACOES – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| id_instalacao | bigint | Identificador único da instalação | PK |
| numero_contrato | varchar | Contrato associado | FK → fat_contratos |
| data_agendamento | date | Data de agendamento da instalação | |
| data_instalacao | date | Data de conclusão da instalação | Pode ser nula (pendente) |
| status_instalacao | varchar(50) | Status | Agendado, Concluído, Cancelado etc. |
| tecnico_responsavel | varchar(150) | Técnico / time responsável | Opcional |

### Script SQL – `fat_instalacoes`

```sql
CREATE TABLE IF NOT EXISTS public.fat_instalacoes
(
    id_instalacao bigint NOT NULL,
    numero_contrato character varying(20) COLLATE pg_catalog."default",
    data_agendamento date,
    data_instalacao date,
    status_instalacao character varying(50) COLLATE pg_catalog."default",
    tecnico_responsavel character varying(150) COLLATE pg_catalog."default",
    CONSTRAINT fat_instalacoes_pkey PRIMARY KEY (id_instalacao),
    CONSTRAINT fat_instalacoes_numero_contrato_fkey FOREIGN KEY (numero_contrato)
        REFERENCES public.fat_contratos (numero_contrato) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```

---

## 3.2.11 FAT_CANCELAMENTOS – Dicionário de Dados

| Campo | Tipo | Descrição |
|--------|------|-----------|
| id_cancelamento | bigint | Identificador único de cancelamento | PK |
| numero_contrato | varchar | Contrato cancelado | FK → fat_contratos |
| data_cancelamento | date | Data efetiva do cancelamento | |
| motivo_cancelamento | varchar(100) | Motivo principal | Ex.: Preço, Qualidade, Atendimento |
| valor_mrr_perdido | numeric(12,2) | MRR estimado perdido | |

### Script SQL – `fat_cancelamentos`

```sql
CREATE TABLE IF NOT EXISTS public.fat_cancelamentos
(
    id_cancelamento bigint NOT NULL,
    numero_contrato character varying(20) COLLATE pg_catalog."default",
    data_cancelamento date,
    motivo_cancelamento character varying(100) COLLATE pg_catalog."default",
    valor_mrr_perdido numeric(12,2),
    CONSTRAINT fat_cancelamentos_pkey PRIMARY KEY (id_cancelamento),
    CONSTRAINT fat_cancelamentos_numero_contrato_fkey FOREIGN KEY (numero_contrato)
        REFERENCES public.fat_contratos (numero_contrato) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
);
```
