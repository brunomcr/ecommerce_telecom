# 📐 3.3 Diagramas – Modelo Estrela, Lógico e Físico

A seguir, diagramas Mermaid atualizados para refletir a separação de domínios **Residencial** e **Móvel**, mantendo dimensões compartilhadas e fatos digitais (GA).

---

## 3.3.1 Diagrama Estrela (Visão Lógica)

```mermaid
erDiagram

    %% =====================
    %% DIMENSOES CONFORMADAS
    %% =====================
    dim_clientes {
        bigint id_cliente PK
        varchar cpf_cnpj
    }

    dim_produtos {
        bigint id_produto PK
    }

    dim_canais {
        bigint id_canal PK
    }

    dim_campanhas {
        bigint id_campanha PK
    }

    dim_date {
        int date_key PK
        date date
        varchar year_month
    }

    dim_month {
        varchar year_month PK
        int year
        int month
        int quarter
    }

    %% =====================
    %% FATOS - GA4
    %% =====================
    fat_ga_sessoes {
        varchar session_id PK
        timestamp data_sessao
        date data_sessao_date
    }

    fat_ga_eventos {
        bigint event_id PK
        varchar session_id
        timestamp event_timestamp
        date event_date
    }

    %% =====================
    %% FATOS - RESIDENCIAL
    %% =====================
    fat_res_leads {
        varchar id_lead PK
        date data_lead
        bigint id_canal FK
        bigint id_campanha FK
        varchar session_id
    }

    fat_res_carrinhos {
        varchar id_carrinho PK
        date data_criacao
        bigint id_canal FK
        bigint id_campanha FK
        varchar session_id
        varchar id_lead
        varchar id_pedido
    }

    fat_res_carrinho_itens {
        bigint id_item PK
        varchar id_carrinho FK
        bigint id_produto FK
    }

    fat_res_pedidos {
        varchar id_pedido PK
        varchar id_lead
        varchar id_carrinho
        bigint id_cliente FK
        date data_pedido
    }

    fat_res_vendas_brutas {
        bigint id_venda PK
        varchar id_pedido FK
        varchar numero_contrato
        date data_venda
        numeric valor_venda
        numeric valor_mensalidade
    }

    fat_res_contratos {
        varchar numero_contrato PK
        bigint id_cliente FK
        bigint id_produto FK
        date data_inicio
    }

    fat_res_faturamento {
        bigint id_fatura PK
        varchar numero_contrato FK
        varchar competencia FK
    }

    fat_res_cancelamentos {
        bigint id_cancelamento PK
        varchar numero_contrato FK
        date data_cancelamento
    }

    fat_res_instalacoes {
        bigint id_instalacao PK
        varchar numero_contrato FK
        date data_agendamento
        date data_instalacao
        varchar status_instalacao
    }

    %% =====================
    %% FATOS - MOVEL
    %% =====================
    fat_mov_leads {
        varchar id_lead PK
        date data_lead
        bigint id_canal FK
        bigint id_campanha FK
        varchar session_id
    }

    fat_mov_pedidos {
        varchar id_pedido PK
        varchar id_lead
        bigint id_cliente FK
        date data_pedido
    }

    fat_mov_vendas_brutas {
        bigint id_venda PK
        varchar id_pedido FK
        date data_venda
        numeric valor_venda
        numeric valor_mensalidade
    }

    fat_mov_linhas_ativacoes {
        bigint id_linha PK
        bigint id_venda FK
        varchar msisdn
        bigint id_cliente FK
        bigint id_produto FK
        bigint id_canal FK
        bigint id_campanha FK
        date data_ativacao
    }

    fat_mov_faturamento {
        bigint id_fatura PK
        bigint id_linha FK
        varchar competencia FK
    }

    fat_mov_cancelamentos {
        bigint id_cancelamento PK
        bigint id_linha FK
        date data_cancelamento
    }

    %% =====================
    %% RELACIONAMENTOS
    %% =====================
    dim_clientes ||--o{ fat_res_pedidos : id_cliente
    dim_clientes ||--o{ fat_res_contratos : id_cliente
    dim_clientes ||--o{ fat_mov_pedidos : id_cliente
    dim_clientes ||--o{ fat_mov_linhas_ativacoes : id_cliente

    dim_produtos ||--o{ fat_res_carrinho_itens : id_produto
    dim_produtos ||--o{ fat_res_contratos : id_produto
    dim_produtos ||--o{ fat_mov_linhas_ativacoes : id_produto

    dim_canais ||--o{ fat_res_leads : id_canal
    dim_canais ||--o{ fat_res_carrinhos : id_canal
    dim_canais ||--o{ fat_mov_leads : id_canal
    dim_canais ||--o{ fat_mov_linhas_ativacoes : id_canal

    dim_campanhas ||--o{ fat_res_leads : id_campanha
    dim_campanhas ||--o{ fat_res_carrinhos : id_campanha
    dim_campanhas ||--o{ fat_mov_leads : id_campanha
    dim_campanhas ||--o{ fat_mov_linhas_ativacoes : id_campanha

    dim_month ||--o{ fat_res_faturamento : competencia
    dim_month ||--o{ fat_mov_faturamento : competencia

    dim_date ||--o{ fat_ga_sessoes : data_sessao_date
    dim_date ||--o{ fat_ga_eventos : event_date

    fat_ga_sessoes ||--o{ fat_ga_eventos : session_id
    fat_ga_sessoes ||--o{ fat_res_leads : session_id
    fat_ga_sessoes ||--o{ fat_res_carrinhos : session_id
    fat_ga_sessoes ||--o{ fat_mov_leads : session_id

    fat_res_leads ||--o{ fat_res_carrinhos : id_lead
    fat_res_carrinhos ||--o{ fat_res_pedidos : id_carrinho
    fat_res_pedidos ||--o{ fat_res_vendas_brutas : id_pedido
    fat_res_vendas_brutas ||--o{ fat_res_contratos : numero_contrato
    fat_res_contratos ||--o{ fat_res_faturamento : numero_contrato
    fat_res_contratos ||--o{ fat_res_cancelamentos : numero_contrato
    fat_res_contratos ||--o{ fat_res_instalacoes : numero_contrato
    fat_res_carrinhos ||--o{ fat_res_carrinho_itens : id_carrinho

    fat_mov_leads ||--o{ fat_mov_pedidos : id_lead
    fat_mov_pedidos ||--o{ fat_mov_vendas_brutas : id_pedido
    fat_mov_vendas_brutas ||--o{ fat_mov_linhas_ativacoes : id_venda
    fat_mov_linhas_ativacoes ||--o{ fat_mov_faturamento : id_linha
    fat_mov_linhas_ativacoes ||--o{ fat_mov_cancelamentos : id_linha
```

---

## 3.3.2 Diagrama Físico (PK e FKs – visão resumida)

```mermaid
erDiagram

    dim_clientes ||--o{ fat_res_pedidos : id_cliente
    dim_clientes ||--o{ fat_res_contratos : id_cliente
    dim_clientes ||--o{ fat_mov_pedidos : id_cliente
    dim_clientes ||--o{ fat_mov_linhas_ativacoes : id_cliente

    dim_produtos ||--o{ fat_res_contratos : id_produto
    dim_produtos ||--o{ fat_res_carrinho_itens : id_produto
    dim_produtos ||--o{ fat_mov_linhas_ativacoes : id_produto

    dim_canais ||--o{ fat_res_leads : id_canal
    dim_canais ||--o{ fat_res_carrinhos : id_canal
    dim_canais ||--o{ fat_mov_leads : id_canal
    dim_canais ||--o{ fat_mov_linhas_ativacoes : id_canal

    dim_campanhas ||--o{ fat_res_leads : id_campanha
    dim_campanhas ||--o{ fat_res_carrinhos : id_campanha
    dim_campanhas ||--o{ fat_mov_leads : id_campanha
    dim_campanhas ||--o{ fat_mov_linhas_ativacoes : id_campanha

    dim_month ||--o{ fat_res_faturamento : competencia
    dim_month ||--o{ fat_mov_faturamento : competencia

    dim_date ||--o{ fat_ga_sessoes : data_sessao_date
    dim_date ||--o{ fat_ga_eventos : event_date

    fat_ga_sessoes ||--o{ fat_res_leads : session_id
    fat_ga_sessoes ||--o{ fat_res_carrinhos : session_id
    fat_ga_sessoes ||--o{ fat_mov_leads : session_id
    fat_ga_sessoes ||--o{ fat_ga_eventos : session_id

    fat_res_leads ||--o{ fat_res_carrinhos : id_lead
    fat_res_carrinhos ||--o{ fat_res_carrinho_itens : id_carrinho
    fat_res_carrinhos ||--o{ fat_res_pedidos : id_carrinho
    fat_res_leads ||--o{ fat_res_pedidos : id_lead
    fat_res_pedidos ||--o{ fat_res_vendas_brutas : id_pedido
    fat_res_vendas_brutas ||--o{ fat_res_contratos : numero_contrato
    fat_res_contratos ||--o{ fat_res_faturamento : numero_contrato
    fat_res_contratos ||--o{ fat_res_cancelamentos : numero_contrato
    fat_res_contratos ||--o{ fat_res_instalacoes : numero_contrato

    fat_mov_leads ||--o{ fat_mov_pedidos : id_lead
    fat_mov_pedidos ||--o{ fat_mov_vendas_brutas : id_pedido
    fat_mov_vendas_brutas ||--o{ fat_mov_linhas_ativacoes : id_venda
    fat_mov_linhas_ativacoes ||--o{ fat_mov_faturamento : id_linha
    fat_mov_linhas_ativacoes ||--o{ fat_mov_cancelamentos : id_linha
```
