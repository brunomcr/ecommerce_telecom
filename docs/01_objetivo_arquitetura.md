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

---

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
