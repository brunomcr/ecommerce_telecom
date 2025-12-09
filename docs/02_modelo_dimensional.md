# ⭐ 3. MODELO DIMENSIONAL (STAR SCHEMA)

A modelagem segue o padrão **estrela**, com dimensões desnormalizadas e fatos granulares.

## 3.1 Dimensões principais

- `dim_clientes`: cadastro do cliente
- `dim_date`: calendário diário
- `dim_month`: visão de mês (agregações mensais)
- `dim_produtos`: catálogo de produtos

## 3.2 Fatos principais

- `fat_leads`: geração de leads
- `fat_carrinhos`: carrinhos criados
- `fat_carrinho_itens`: itens por carrinho
- `fat_pedidos`: pedidos realizados
- `fat_vendas_brutas`: vendas
- `fat_contratos`: contratos gerados
- `fat_faturamento`: faturamento recorrente
- `fat_ga_sessoes`: sessões web (GA)
- `fat_ga_eventos`: eventos web (GA)

Este documento é complementar aos arquivos:

- **[04 – Dimensões (Scripts + Dicionário de Dados)](../docs/04_dimensoes.md)**  
  Detalhamento completo das tabelas de dimensão e scripts SQL.

- **[05 – Tabelas Fato (Scripts + Dicionário de Dados)](../docs/05_fatos.md)**  
  Explicações das tabelas fato, granularidade, chaves e scripts SQL.

- **[03 – Diagramas Lógico e Físico (Mermaid)](../docs/03_diagramas.md)**  
  Diagramas ER (lógico e físico) do Data Warehouse, incluindo PKs e FKs.

