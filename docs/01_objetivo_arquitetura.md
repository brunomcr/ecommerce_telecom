# 🧭 1. OBJETIVO DO PROJETO

Construir um **Data Warehouse analítico** para um e-commerce de telecomunicações, permitindo análise ponta a ponta do comportamento digital, conversão comercial e métricas financeiras como **MRR**, com **separação de domínios**:

- **Residencial (Fixa)**: jornada com **carrinho** e **instalação**.
- **Móvel**: jornada com **ativação de linha (MSISDN)**, sem instalação e, em geral, sem carrinho.

O DW serve como base única para dashboards Power BI e futuras integrações com modelos de machine learning.

---

## 1.1 Problema de Negócio

Na prática, operações telecom costumam manter **bases separadas** por domínio (móvel vs fixo), com diferenças de jornada, entidades operacionais e regras. Sem essa separação, o DW tende a gerar:

- colunas nulas e regras ambíguas;
- MRR/Churn inconsistentes (contrato vs linha);
- dificuldade de governança e evolução (novas regras por domínio).

Este projeto resolve o problema consolidando dados em um DW, porém respeitando os domínios.

---

# 🏛️ 2. ARQUITETURA DO PROJETO

Camadas principais:

1. **Camada de Dados (PostgreSQL / Data Warehouse)**
   - Dimensões compartilhadas (DIM)
   - Fatos por domínio (FAT_RES_* e FAT_MOV_*)
   - Fatos digitais (GA)

2. **Camada Semântica (Views SQL)**
   - Views analíticas **por domínio**
   - Views consolidadas (opcionais) para visão executiva

3. **Camada de Visualização (Power BI)**
   - Modelo tabular baseado em dimensões e views
   - Medidas DAX reutilizáveis
   - Páginas/visões separadas por domínio

---

## 2.1 Visão Macro (Arquitetura)

```mermaid
flowchart LR

subgraph Fontes
  GA["GA4 (sessoes e eventos)"]
  CSV_RES["CSVs Residencial"]
  CSV_MOV["CSVs Movel"]
  CRM["CRM/Billing (simulado)"]
end

subgraph DW["Data Warehouse - PostgreSQL"]
  subgraph DIM["Dimensoes (compartilhadas)"]
    DCLI["dim_clientes"]
    DPROD["dim_produtos"]
    DCAN["dim_canais"]
    DCAMP["dim_campanhas"]
    DDATE["dim_date"]
    DMONTH["dim_month"]
  end

  subgraph FAT_RES["Fatos - Residencial"]
    RES_LEADS["fat_res_leads"]
    RES_CARR["fat_res_carrinhos"]
    RES_CARR_IT["fat_res_carrinho_itens"]
    RES_PED["fat_res_pedidos"]
    RES_VENDAS["fat_res_vendas_brutas"]
    RES_CONTR["fat_res_contratos"]
    RES_INST["fat_res_instalacoes"]
    RES_FAT["fat_res_faturamento"]
    RES_CANC["fat_res_cancelamentos"]
  end

  subgraph FAT_MOV["Fatos - Movel"]
    MOV_LEADS["fat_mov_leads"]
    MOV_PED["fat_mov_pedidos"]
    MOV_VENDAS["fat_mov_vendas_brutas"]
    MOV_LIN["fat_mov_linhas_ativacoes"]
    MOV_FAT["fat_mov_faturamento"]
    MOV_CANC["fat_mov_cancelamentos"]
  end

  subgraph FAT_GA["Fatos - GA4"]
    GA_SESS["fat_ga_sessoes"]
    GA_EVT["fat_ga_eventos"]
  end

  subgraph VIEWS["Views Analiticas (camada semantica)"]
    VW_RES_FUNIL["vw_res_funil_vendas"]
    VW_RES_CARR["vw_res_carrinhos_analitico"]
    VW_RES_MRR["vw_res_mrr"]
    VW_RES_CHURN["vw_res_churn"]
    VW_MOV_FUNIL["vw_mov_funil_vendas"]
    VW_MOV_MRR["vw_mov_mrr"]
    VW_MOV_CHURN["vw_mov_churn"]
    VW_CLI360["vw_cliente_360"]
  end
end

subgraph Consumo
  PBI["Power BI (dim + views)"]
  ML["ML/Notebook (opcional)"]
end

GA --> DW
CSV_RES --> DW
CSV_MOV --> DW
CRM --> DW

DIM --> VIEWS
FAT_RES --> VIEWS
FAT_MOV --> VIEWS
FAT_GA --> VIEWS

VIEWS --> PBI
VIEWS --> ML
```

---

## 2.2 Jornadas por Domínio (alto nível)

### Residencial
```mermaid
flowchart LR
Lead --> Carrinho --> Pedido --> Venda --> Contrato --> Instalacao --> Faturamento --> Cancelamento
```

### Móvel
```mermaid
flowchart LR
Lead --> Pedido --> Venda --> Ativacao_Linha --> Faturamento --> Cancelamento
```
