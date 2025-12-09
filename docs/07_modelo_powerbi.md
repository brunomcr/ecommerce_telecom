# 📏 Modelo Semântico – Power BI

No Power BI, **não utilizamos as tabelas FAT diretamente**.  
O modelo semântico é construído usando:

- **Tabelas Dimensão**
  - `dim_clientes`
  - `dim_produtos`
  - `dim_date`
  - `dim_month`
  - `dim_canais`
  - `dim_campanhas`

- **Views Analíticas (Fatos Semânticos)**
  - `vw_carrinhos_analitico`
  - `vw_funil_vendas`
  - `vw_cliente_360`
  - `vw_vendas_analitico`
  - `vw_mrr`
  - `vw_instalacoes`
  - `vw_churn`

Essas views consolidam as tabelas fato do DW, fornecendo um modelo otimizado e apropriado para análises DAX.

---

## Tabela de Relacionamentos (Modelo Power BI)

| View (Fato Analítica)      | →   | Dimensão       | Chave de Relacionamento                               |
|----------------------------|-----|----------------|--------------------------------------------------------|
| **vw_carrinhos_analitico** | →   | `dim_date`     | `data_carrinho` → `date`                              |
| vw_carrinhos_analitico     | →   | `dim_clientes` | `id_cliente` *(se implementado)*                      |
| vw_carrinhos_analitico     | →   | `dim_produtos` | `id_produto`                                          |
| vw_carrinhos_analitico     | →   | `dim_canais`   | `id_canal`                                            |
| vw_carrinhos_analitico     | →   | `dim_campanhas`| `id_campanha`                                         |
| **vw_funil_vendas**        | →   | `dim_clientes` | `id_cliente` *(via joins indiretos)*                  |
| vw_funil_vendas            | →   | `dim_produtos` | `id_produto`                                          |
| vw_funil_vendas            | →   | `dim_date`     | `data_lead` / `data_pedido` / `data_venda`           |
| vw_funil_vendas            | →   | `dim_canais`   | `id_canal`                                            |
| vw_funil_vendas            | →   | `dim_campanhas`| `id_campanha`                                         |
| **vw_vendas_analitico**    | →   | `dim_clientes` | `id_cliente`                                          |
| vw_vendas_analitico        | →   | `dim_produtos` | `id_produto`                                          |
| vw_vendas_analitico        | →   | `dim_date`     | `data_venda`                                          |
| vw_vendas_analitico        | →   | `dim_canais`   | `id_canal`                                            |
| vw_vendas_analitico        | →   | `dim_campanhas`| `id_campanha`                                         |
| **vw_cliente_360**         | →   | `dim_clientes` | `id_cliente`                                          |
| vw_cliente_360             | →   | `dim_date`     | Filtros de data aplicados em data_lead, contrato etc. |
| **vw_mrr**                 | →   | `dim_month`    | `year_month`                                          |
| vw_mrr                     | →   | `dim_clientes` | `id_cliente`                                          |
| **vw_instalacoes**         | →   | `dim_clientes` | `id_cliente`                                          |
| vw_instalacoes             | →   | `dim_produtos` | `id_produto`                                          |
| vw_instalacoes             | →   | `dim_date`     | `data_instalacao` → `date`                            |
| **vw_churn**               | →   | `dim_clientes` | `id_cliente`                                          |
| vw_churn                   | →   | `dim_produtos` | `id_produto`                                          |
| vw_churn                   | →   | `dim_date`     | `data_cancelamento` → `date`                          |
| vw_churn                   | →   | `dim_month`    | `year_month`                                          |

---

## Observações Importantes

- As **views** funcionam como **tabelas fato** no Power BI.
- `dim_date` é o **calendário central** utilizado em todas as métricas temporais.
- `dim_month` é usada especificamente para análises de **MRR e faturamento mensal**, além de churn agregado.
- `dim_canais` e `dim_campanhas` tornam consistentes todas as análises de origem/campanha entre funil, carrinhos, vendas, instalação e churn.
- Os relacionamentos devem seguir o padrão **1 → N (Single Direction)** da dimensão para a view.
- Cada fato com data deve se relacionar com `dim_date.date` ou `dim_date.date_key`, conforme implementado.

---

## Diagrama Semântico (Mermaid)

```mermaid
erDiagram

    %% DIMENSÕES
    dim_clientes ||..o{ vw_funil_vendas      : cliente
    dim_clientes ||..o{ vw_cliente_360       : cliente
    dim_clientes ||..o{ vw_vendas_analitico  : cliente
    dim_clientes ||..o{ vw_mrr               : cliente
    dim_clientes ||..o{ vw_instalacoes       : cliente
    dim_clientes ||..o{ vw_churn             : cliente

    dim_produtos ||..o{ vw_funil_vendas      : produto
    dim_produtos ||..o{ vw_vendas_analitico  : produto
    dim_produtos ||..o{ vw_instalacoes       : produto
    dim_produtos ||..o{ vw_churn             : produto

    dim_canais ||..o{ vw_funil_vendas        : canal
    dim_canais ||..o{ vw_carrinhos_analitico : canal
    dim_canais ||..o{ vw_vendas_analitico    : canal

    dim_campanhas ||..o{ vw_funil_vendas        : campanha
    dim_campanhas ||..o{ vw_carrinhos_analitico : campanha
    dim_campanhas ||..o{ vw_vendas_analitico    : campanha

    dim_date ||..o{ vw_funil_vendas         : datas
    dim_date ||..o{ vw_vendas_analitico     : datas
    dim_date ||..o{ vw_carrinhos_analitico  : datas
    dim_date ||..o{ vw_cliente_360          : datas
    dim_date ||..o{ vw_instalacoes          : datas
    dim_date ||..o{ vw_churn                : datas

    dim_month ||..o{ vw_mrr  : competencia
    dim_month ||..o{ vw_churn: competencia


    %% VIEWS PRINCIPAIS DO POWER BI
    vw_carrinhos_analitico {
        varchar id_carrinho
        date data_carrinho
        numeric valor_total_itens
        varchar status_carrinho_analitico
        bigint id_canal
        bigint id_campanha
    }

    vw_funil_vendas {
        varchar id_lead
        varchar id_pedido
        varchar id_venda
        varchar numero_contrato
        bigint id_produto
        bigint id_canal
        bigint id_campanha
    }

    vw_cliente_360 {
        bigint id_cliente
        date primeira_interacao
        numeric receita_total_vendas
        numeric receita_faturada
        numeric mrr_perdido_total
        smallint flag_churn
    }

    vw_vendas_analitico {
        bigint id_venda
        bigint id_cliente
        bigint id_produto
        varchar numero_contrato
        bigint id_canal
        bigint id_campanha
    }

    vw_mrr {
        varchar numero_contrato
        varchar year_month
        numeric receita_real_mes
        numeric mrr_perdido_mes
    }

    vw_instalacoes {
        bigint id_instalacao
        varchar numero_contrato
        date data_instalacao
        int sla_instalacao_dias
    }

    vw_churn {
        bigint id_cancelamento
        varchar numero_contrato
        date data_cancelamento
        numeric valor_mrr_perdido
        varchar year_month
    }
```
