# 🚀 Próximas Etapas do Projeto

## Versão 1.1 – Canal e Campanha

- Criar `dim_canais` e `dim_campanhas`.  
- Ajustar modelo dimensional, scripts SQL, views, relacionamentos no Power BI e documentação.  
- Permitir análises mais ricas de **ROI por canal e campanha**, com granularidade maior.

---

## Versão 1.2 – Instalações

- Criar `fat_instalacoes`.  
- Criar `vw_instalacoes` ou enriquecer `vw_funil_vendas` com status de instalação.  
- Permitir análises de **tempo entre venda e instalação**, taxa de instalação por canal/campanha e gargalos operacionais.

---

## Versão 1.3 – Cancelamentos (Churn)

- Criar `fat_cancelamentos`.  
- Criar `vw_churn` com KPIs de churn, como:
  - Taxa de churn por período, produto, canal, campanha.  
  - MRR perdido por churn.  
  - Perfil de clientes com maior probabilidade de cancelar.

---

## Roadmap de Evolução Analítica

- Implementar **validações de qualidade de dados** (data quality) no processo de carga.  
- Criar modelos de machine learning para:  
  - Predição de abandono de carrinho.  
  - Propensão de compra.  
  - Churn de contrato.  
- Expor principais KPIs via **APIs** para consumo por outras aplicações (ex.: portal interno, apps).  
- Automatizar cargas e orquestração utilizando ferramentas como **Airflow**, **dbt**, ou pipelines nativos do cloud provider.
