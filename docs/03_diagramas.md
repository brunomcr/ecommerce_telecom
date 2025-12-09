# 📐 3.3 Diagramas – Modelo Estrela, Lógico e Físico

## 3.3.1 Diagrama Estrela (Visão Lógica)

```mermaid
erDiagram

    %% ===========================
    %% CAMADA DIGITAL (GA)
    %% ===========================
    fat_ga_sessoes {
        varchar session_id
    }

    fat_ga_eventos {
        bigint event_id
        varchar session_id
    }

    %% ===========================
    %% CAMADA COMERCIAL
    %% ===========================
    fat_leads {
        varchar id_lead
        varchar session_id
        varchar cpf_cnpj
    }

    fat_carrinhos {
        varchar id_carrinho
        varchar id_lead
        varchar cpf_cnpj
    }

    fat_carrinho_itens {
        bigint id_item
        varchar id_carrinho
        bigint id_produto
    }

    fat_pedidos {
        varchar id_pedido
        bigint id_cliente
        varchar id_carrinho
        varchar id_lead
    }

    fat_vendas_brutas {
        bigint id_venda
        varchar id_pedido
        varchar numero_contrato
        bigint id_cliente
    }

    fat_contratos {
        varchar numero_contrato
        bigint id_cliente
        bigint id_produto
    }

    fat_faturamento {
        bigint id_fatura
        varchar numero_contrato
        varchar competencia
    }

    %% ===========================
    %% DIMENSÕES
    %% ===========================
    dim_clientes {
        bigint id_cliente
        varchar cpf_cnpj
    }

    dim_produtos {
        bigint id_produto
    }

    dim_date {
        int date_key
        date date
    }

    dim_month {
        varchar year_month
    }

    %% ===========================
    %% RELACIONAMENTOS PRINCIPAIS
    %% ===========================

    %% GA
    fat_ga_sessoes ||--o{ fat_ga_eventos : "session_id"

    %% Jornada comercial
    fat_ga_sessoes ||--o{ fat_leads         : "session_id"
    fat_leads      ||--o{ fat_carrinhos     : "id_lead"
    fat_carrinhos  ||--o{ fat_pedidos       : "id_carrinho"
    fat_pedidos    ||--o{ fat_vendas_brutas : "id_pedido"
    fat_vendas_brutas ||--o{ fat_contratos  : "numero_contrato"
    fat_contratos  ||--o{ fat_faturamento   : "numero_contrato"

    %% Dimensões
    dim_clientes ||--o{ fat_pedidos       : "id_cliente"
    dim_clientes ||--o{ fat_vendas_brutas : "id_cliente"
    dim_clientes ||--o{ fat_contratos     : "id_cliente"

    dim_produtos ||--o{ fat_carrinho_itens : "id_produto"
    dim_produtos ||--o{ fat_contratos      : "id_produto"

    dim_date ||--o{ fat_leads         : "data_lead"
    dim_date ||--o{ fat_carrinhos     : "data_criacao"
    dim_date ||--o{ fat_pedidos       : "data_pedido"
    dim_date ||--o{ fat_vendas_brutas : "data_venda"
    dim_date ||--o{ fat_faturamento   : "data_vencimento"

    dim_month ||--o{ fat_faturamento : "competencia"

```

O diagrama ER acima representa o modelo lógico do DW.

---

## 3.3.2 Diagrama Físico (Tabelas, PK e FKs)

```mermaid
erDiagram

    %% ===========================
    %% DIMENSÕES (FÍSICO)
    %% ===========================

    dim_clientes {
        bigint id_cliente PK
        varchar cpf_cnpj
        varchar nome
        date data_cadastro
        varchar telefone
        varchar email
        varchar origem_primeira_compra
    }

    dim_produtos {
        bigint id_produto PK
        varchar nome_produto
        varchar tipo_produto
        varchar velocidade
        numeric preco_lista
        text descricao
        boolean ativo
    }

    dim_date {
        int date_key PK
        date date
        int year
        int quarter
        int month
        varchar month_name
        int day
        int day_of_week
        varchar day_name
        int week_of_year
        smallint is_weekend
        varchar year_month
    }

    dim_month {
        varchar year_month
        int year
        int month
        varchar month_name
        int quarter
    }


    %% ===========================
    %% FATO – GA
    %% ===========================

    fat_ga_sessoes {
        varchar session_id PK
        timestamp data_sessao
        varchar source
        varchar medium
        varchar campaign
        varchar device
        varchar country
        varchar city
        varchar browser
        varchar landing_page
        int pageviews
        int engagement_time_sec
        int scroll_depth_percent
        smallint bounce
        smallint converteu_lead
        smallint converteu_carrinho
    }

    fat_ga_eventos {
        bigint event_id PK
        varchar session_id FK  "→ fat_ga_sessoes.session_id"
        varchar event_name
        timestamp event_timestamp
        varchar page_location
        numeric event_value
    }


    %% ===========================
    %% FATO – COMERCIAL
    %% ===========================

    fat_leads {
        varchar id_lead PK
        date data_lead
        varchar cpf_cnpj
        varchar nome
        varchar telefone
        varchar email
        varchar origem
        varchar nome_campanha
        varchar status_lead
        varchar id_pedido        "FK lógica → fat_pedidos.id_pedido"
        varchar session_id       "FK lógica → fat_ga_sessoes.session_id"
    }

    fat_carrinhos {
        varchar id_carrinho PK
        varchar session_id       "FK lógica → fat_ga_sessoes.session_id"
        varchar id_lead FK       "→ fat_leads.id_lead"
        varchar cpf_cnpj
        varchar origem
        varchar nome_campanha
        date data_criacao
        varchar status_carrinho
        varchar id_pedido        "FK lógica → fat_pedidos.id_pedido"
        numeric valor_carrinho
    }

    fat_carrinho_itens {
        bigint id_item PK
        varchar id_carrinho FK   "→ fat_carrinhos.id_carrinho"
        bigint id_produto FK     "→ dim_produtos.id_produto"
        int quantidade
        numeric valor_unitario
        numeric valor_total
    }

    fat_pedidos {
        varchar id_pedido PK
        date data_pedido
        bigint id_cliente FK     "→ dim_clientes.id_cliente"
        varchar cpf_cnpj
        varchar id_lead          "FK lógica → fat_leads.id_lead"
        varchar id_carrinho      "FK lógica → fat_carrinhos.id_carrinho"
        varchar origem
        varchar nome_campanha
        numeric valor_pedido
        numeric valor_produto
        varchar status_pedido
    }

    fat_vendas_brutas {
        bigint id_venda PK
        varchar id_pedido FK      "→ fat_pedidos.id_pedido"
        varchar numero_contrato   "FK lógica → fat_contratos.numero_contrato"
        date data_venda
        bigint id_cliente         "FK lógica → dim_clientes.id_cliente"
        varchar cpf_cnpj
        varchar origem
        varchar nome_campanha
        numeric valor_venda
        numeric valor_mensalidade
        varchar status_ativacao
    }

    fat_contratos {
        varchar numero_contrato PK
        bigint id_cliente FK      "→ dim_clientes.id_cliente"
        date data_inicio
        date data_fim
        varchar status_contrato
        bigint id_produto FK      "→ dim_produtos.id_produto"
        numeric valor_mensalidade
        numeric valor_instalacao
    }

    fat_faturamento {
        bigint id_fatura PK
        varchar numero_contrato FK  "→ fat_contratos.numero_contrato"
        varchar competencia
        numeric valor_fatura
        numeric valor_pago
        date data_vencimento
        date data_pagamento
        varchar status_fatura
    }


    %% ===========================
    %% RELACIONAMENTOS (PK → FK)
    %% ===========================

    %% GA
    fat_ga_sessoes ||--o{ fat_ga_eventos : "PK session_id → FK session_id"
    fat_ga_sessoes ||--o{ fat_leads      : "PK session_id → FK session_id"
    fat_ga_sessoes ||--o{ fat_carrinhos  : "PK session_id → FK session_id"

    %% Jornada Comercial
    fat_leads      ||--o{ fat_carrinhos     : "PK id_lead → FK id_lead"
    fat_leads      ||--o{ fat_pedidos       : "PK id_lead → FK id_lead"
    fat_carrinhos  ||--o{ fat_carrinho_itens: "PK id_carrinho → FK id_carrinho"
    fat_carrinhos  ||--o{ fat_pedidos       : "PK id_carrinho → FK id_carrinho"
    fat_pedidos    ||--o{ fat_vendas_brutas : "PK id_pedido → FK id_pedido"
    fat_contratos  ||--o{ fat_vendas_brutas : "PK numero_contrato → FK numero_contrato"
    fat_contratos  ||--o{ fat_faturamento   : "PK numero_contrato → FK numero_contrato"

    %% Dimensões → Fatos
    dim_clientes ||--o{ fat_pedidos       : "PK id_cliente → FK id_cliente"
    dim_clientes ||--o{ fat_contratos     : "PK id_cliente → FK id_cliente"
    dim_clientes ||--o{ fat_vendas_brutas : "PK id_cliente → FK id_cliente (lógico)"

    dim_produtos ||--o{ fat_carrinho_itens : "PK id_produto → FK id_produto"
    dim_produtos ||--o{ fat_contratos      : "PK id_produto → FK id_produto"

    %% Calendário
    dim_date ||--o{ fat_leads         : "date ↔ data_lead"
    dim_date ||--o{ fat_carrinhos     : "date ↔ data_criacao"
    dim_date ||--o{ fat_pedidos       : "date ↔ data_pedido"
    dim_date ||--o{ fat_vendas_brutas : "date ↔ data_venda"
    dim_date ||--o{ fat_faturamento   : "date ↔ data_vencimento"

    dim_month ||--o{ fat_faturamento  : "year_month ↔ competencia"
```

O diagrama ER acima representa o modelo físico do DW.
