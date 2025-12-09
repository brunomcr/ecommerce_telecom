# ⭐ 3. MODELO DIMENSIONAL (STAR SCHEMA)

A modelagem segue o padrão **estrela**, com dimensões desnormalizadas e fatos granulares.

## 3.1 Dimensões principais

- `dim_clientes`: cadastro do cliente
- `dim_date`: calendário diário
- `dim_month`: visão de mês (agregações mensais)
- `dim_produtos`: catálogo de produtos
- `dim_canais`: canais de aquisição / origem de tráfego normalizados
- `dim_campanhas`: campanhas de marketing normalizadas

## 3.2 Fatos principais

- `fat_leads`: geração de leads
- `fat_carrinhos`: carrinhos criados
- `fat_carrinho_itens`: itens por carrinho
- `fat_pedidos`: pedidos realizados
- `fat_vendas_brutas`: vendas
- `fat_contratos`: contratos gerados
- `fat_faturamento`: faturamento recorrente
- `fat_instalacoes`: jornada operacional de instalação dos serviços
- `fat_cancelamentos`: jornada de cancelamento (churn)
- `fat_ga_sessoes`: sessões web (GA)
- `fat_ga_eventos`: eventos web (GA)

As dimensões `dim_canais` e `dim_campanhas` são utilizadas de forma consistente ao longo de toda a jornada comercial (lead → carrinho → pedido → venda → contrato), permitindo análises robustas de **canal**, **campanha**, **ROI**, **CAC** e **churn por origem/campanha**.

Este documento é complementar aos arquivos:

- **[04 – Dimensões (Scripts + Dicionário de Dados)](../docs/04_dimensoes.md)**  
  Detalhamento completo das tabelas de dimensão e scripts SQL.

- **[05 – Tabelas Fato (Scripts + Dicionário de Dados)](../docs/05_fatos.md)**  
  Explicações das tabelas fato, granularidade, chaves e scripts SQL.

- **[03 – Diagramas Lógico e Físico (Mermaid)](../docs/03_diagramas.md)**  
  Diagramas ER (lógico e físico) do Data Warehouse, incluindo PKs e FKs.
