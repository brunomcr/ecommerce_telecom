# 📏 Modelo Semântico – Power BI

No Power BI, **não utilizamos as tabelas FAT diretamente**.  
O modelo semântico é construído usando:

- **Tabelas Dimensão (compartilhadas)**
  - `dim_clientes`
  - `dim_produtos`
  - `dim_date`
  - `dim_month`
  - `dim_canais`
  - `dim_campanhas`

- **Views Analíticas (Fatos Semânticos) – separadas por domínio**
  - **Residencial**
    - `vw_res_funil_vendas`
    - `vw_res_carrinhos_analitico`
    - `vw_res_mrr`
    - `vw_res_churn`
  - **Móvel**
    - `vw_mov_funil_vendas`
    - `vw_mov_mrr`
    - `vw_mov_churn`
  - **Executivo (opcional)**
    - `vw_funil_consolidado`

---

# ⭐ 7.1 Relacionamentos recomendados (Power BI)

Abaixo, um mapeamento padrão de relacionamentos **Dim → View**.

> Observação: as views já podem conter campos redundantes; priorize relacionamento por **chaves normalizadas** (`id_cliente`, `id_produto`, `id_canal`, `id_campanha`, `date_key`/datas).

| View | → | Dimensão | Chave de Relacionamento |
|------|---|----------|--------------------------|
| vw_res_funil_vendas | → | dim_clientes | id_cliente |
| vw_res_funil_vendas | → | dim_produtos | id_produto |
| vw_res_funil_vendas | → | dim_canais | id_canal |
| vw_res_funil_vendas | → | dim_campanhas | id_campanha |
| vw_res_carrinhos_analitico | → | dim_canais | id_canal |
| vw_res_carrinhos_analitico | → | dim_campanhas | id_campanha |
| vw_res_mrr | → | dim_clientes | id_cliente |
| vw_res_mrr | → | dim_produtos | id_produto |
| vw_res_mrr | → | dim_date / dim_month | year_month (competência) |
| vw_res_churn | → | dim_clientes | id_cliente |
| vw_res_churn | → | dim_produtos | id_produto |
| vw_res_churn | → | dim_date | data_cancelamento (ou date_key derivada) |
| vw_mov_funil_vendas | → | dim_clientes | id_cliente |
| vw_mov_funil_vendas | → | dim_produtos | id_produto |
| vw_mov_funil_vendas | → | dim_canais | id_canal |
| vw_mov_funil_vendas | → | dim_campanhas | id_campanha |
| vw_mov_mrr | → | dim_clientes | id_cliente |
| vw_mov_mrr | → | dim_produtos | id_produto |
| vw_mov_mrr | → | dim_date / dim_month | year_month (competência) |
| vw_mov_churn | → | dim_clientes | id_cliente |
| vw_mov_churn | → | dim_produtos | id_produto |
| vw_mov_churn | → | dim_date | data_cancelamento (ou date_key derivada) |
| vw_funil_consolidado (opcional) | → | dim_clientes | id_cliente |
| vw_funil_consolidado (opcional) | → | dim_produtos | id_produto |
| vw_funil_consolidado (opcional) | → | dim_canais | id_canal |
| vw_funil_consolidado (opcional) | → | dim_campanhas | id_campanha |

---

# ⭐ 7.2 Boas práticas (modelo tabular)

1. **Páginas separadas por domínio**
   - Residencial: funil + carrinhos + MRR + churn
   - Móvel: funil + MRR + churn
2. **Evitar relacionamento many-to-many**
   - Quando necessário, use chaves únicas e/ou tabelas ponte (no futuro).
3. **Calendário**
   - Preferir `dim_date` para visões diárias e `dim_month` (ou campo `year_month`) para visões mensais.
4. **Slicer padrão**
   - Domínio (quando usar `vw_funil_consolidado`), Canal, Campanha, Produto, Data.

---

# ⭐ 7.3 Dicionário (campos esperados nas views)

Abaixo, o “contrato” mínimo que as views entregam para o Power BI (campos variam por domínio):

```mermaid
erDiagram

    %% =========================
    %% FUNIL (RESIDENCIAL)
    %% =========================
    vw_res_funil_vendas {
        varchar id_lead
        varchar id_carrinho
        varchar id_pedido
        bigint id_venda
        varchar numero_contrato
        bigint id_cliente
        bigint id_produto
        bigint id_canal
        bigint id_campanha
        date data_lead
        date data_pedido
        date data_venda
        numeric valor_venda
        numeric valor_mensalidade
        varchar status_ativacao
        varchar dominio
    }

    %% =========================
    %% CARRINHOS (RESIDENCIAL)
    %% =========================
    vw_res_carrinhos_analitico {
        varchar id_carrinho
        varchar session_id
        date data_carrinho
        bigint id_canal
        bigint id_campanha
        varchar nome_canal
        varchar campanha_dim_nome
        int qt_itens
        int qt_total_produtos
        numeric valor_total_itens
        varchar id_pedido
        varchar status_carrinho_analitico
        varchar dominio
    }

    %% =========================
    %% FUNIL (MOVEL)
    %% =========================
    vw_mov_funil_vendas {
        varchar id_lead
        varchar id_pedido
        bigint id_venda
        bigint id_linha
        varchar msisdn
        bigint id_cliente
        bigint id_produto
        bigint id_canal
        bigint id_campanha
        date data_lead
        date data_pedido
        date data_venda
        date data_ativacao
        numeric valor_venda
        numeric valor_mensalidade
        varchar dominio
    }

    %% =========================
    %% MRR (RESIDENCIAL)
    %% =========================
    vw_res_mrr {
        int year
        int month
        varchar month_name
        int quarter
        varchar year_month
        varchar numero_contrato
        bigint id_cliente
        bigint id_produto
        numeric receita_real_mes
        numeric mrr_perdido_mes
        varchar dominio
    }

    %% =========================
    %% CHURN (RESIDENCIAL)
    %% =========================
    vw_res_churn {
        bigint id_cancelamento
        varchar numero_contrato
        date data_cancelamento
        varchar motivo_cancelamento
        numeric valor_mrr_perdido
        bigint id_cliente
        bigint id_produto
        int year
        int month
        varchar month_name
        varchar year_month
        varchar dominio
    }

    %% =========================
    %% MRR (MOVEL)
    %% =========================
    vw_mov_mrr {
        int year
        int month
        varchar month_name
        int quarter
        varchar year_month
        bigint id_linha
        varchar msisdn
        bigint id_cliente
        bigint id_produto
        numeric receita_real_mes
        numeric mrr_perdido_mes
        varchar dominio
    }

    %% =========================
    %% CHURN (MOVEL)
    %% =========================
    vw_mov_churn {
        bigint id_cancelamento
        bigint id_linha
        date data_cancelamento
        varchar motivo_cancelamento
        numeric valor_mrr_perdido
        varchar msisdn
        bigint id_cliente
        bigint id_produto
        int year
        int month
        varchar month_name
        varchar year_month
        varchar dominio
    }
```


---

# ⭐ 7.4 Curadoria de Medidas e Dicionário de KPIs (Recomendado)

## Measures Table
No Power BI, crie uma tabela dedicada para medidas (ex.: `tbl_measures`) para centralizar governança e facilitar manutenção.

Boas práticas:
- Medidas com prefixo por domínio (ex.: `Res ...`, `Mov ...`) **ou** pasta por domínio.
- Prefixo para KPIs (ex.: `KPI - ...`) quando fizer sentido no report.
- Separar medidas base (contagens/somas) de medidas derivadas (taxas, variações, churn).

## Dicionário de KPIs (mínimo)
Para cada KPI exibido:
- Definição de negócio
- Fórmula (DAX)
- View/tabela de origem
- Granularidade
- Filtros obrigatórios (ex.: domínio no consolidado)

Recomendação: manter esse dicionário no repositório (no arquivo de medidas ou como seção no glossário).
