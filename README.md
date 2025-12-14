# 📊 E-COMMERCE TELECOM – Data Warehouse & Analytics

Este repositório contém um projeto completo de **DW analítico** para um e-commerce de telecomunicações, incluindo **modelagem dimensional**, **scripts SQL**, **views analíticas**, **medidas DAX** e **storytelling** dos dashboards.

Este README é apenas o índice principal.  
Todo o conteúdo detalhado está organizado na pasta **/docs**.

---

# 📁 Documentação Completa

## 1. Fundamentos do Projeto
- [01 – Objetivo e Arquitetura](docs/01_objetivo_arquitetura.md)

## 2. Modelagem
- [02 – Modelo Dimensional (Star Schema)](docs/02_modelo_dimensional.md)
- [03 – Diagramas Lógico e Físico (Mermaid)](docs/03_diagramas.md)

## 3. Estruturas do DW
- [04 – Dimensões (Scripts + Dicionário de Dados)](docs/04_dimensoes.md)
- [05 – Tabelas Fato (Scripts + Dicionário de Dados)](docs/05_fatos.md)

## 4. Camada Semântica
- [06 – Views Analíticas](docs/06_views_analiticas.md)

## 5. Power BI – Modelo Semântico
- [07 – Relacionamentos e Modelo Tabular](docs/07_modelo_powerbi.md)
- [08 – Medidas DAX](docs/08_medidas_dax.md)

## 6. Dashboards & Storytelling
- [09 – Storytelling dos Dashboards](docs/09_storytelling.md)

## 7. Documentação Geral
- [10 – Glossário, Regras de Negócio e Assumptions](docs/10_glossario_regras.md)

---

# 🚀 Objetivo

Fornecer uma base robusta para análises do funil digital, conversão comercial, comportamento dos carrinhos, performance de campanhas, **MRR** e **churn**, respeitando a **separação realista entre os domínios Residencial e Móvel**, conforme a prática de empresas de telecomunicações.

---

## 📌 Escopo e Premissas do Projeto

Este projeto foi concebido com o objetivo de **simular um ambiente realista de dados para e-commerce de telecom**, com foco em **modelagem analítica, camada semântica e geração de insights**, e não como um ambiente produtivo completo.

### Premissas adotadas

- Os dados são **flat**
  - Não há versionamento de registros
  - Não há implementação de SCD (Slowly Changing Dimensions)

- Não há **cargas incrementais**
  - O projeto não contempla ingestão contínua, CDC ou orquestração (Airflow, DBT, etc.)
  - As bases são carregadas de forma estática para fins analíticos

- Não há escopo de **LGPD, segurança ou governança de acesso**
  - Dados pessoais são utilizados apenas para simulação
  - Não há mascaramento, criptografia ou controle de permissões

- O foco é **didático e analítico**
  - Simular um cenário corporativo realista de telecom
  - Aplicar boas práticas de DW, SQL analítico e Power BI
  - Servir como base para evolução futura (ex.: modelos de machine learning)

### Fora do escopo

- Ambientes produtivos
- Orquestração de dados
- Versionamento histórico
- Atualização cadastral e precificação dinâmica
- Controles de segurança e compliance

---

# 🧱 Estrutura do Data Warehouse (visão rápida)

- PostgreSQL como Data Warehouse
- Dimensões compartilhadas (clientes, produtos, datas, canais, campanhas)
- Fatos separados por domínio:
  - **Residencial (Fixa)**: inclui carrinho e instalação
  - **Móvel**: inclui ativação/linha (MSISDN)
- Views analíticas como camada semântica
- Consumo analítico via Power BI
- Dados sintéticos para simulação realista do negócio
