# 📊 Medidas DAX

As medidas abaixo compõem o modelo analítico utilizado nos dashboards de Funil de Vendas e Comportamento de Carrinhos. Estão organizadas em duas áreas funcionais: **Funil de Vendas** e **Carrinhos Analítico**.

---

# ⭐ 8.1 Medidas – Funil de Vendas (`vw_funil_vendas`)

## Leads, Pedidos, Vendas e Contratos

### Total Leads
```DAX
Total Leads :=
DISTINCTCOUNT ( vw_funil_vendas[id_lead] )
```
Resumo: Quantidade de leads únicos gerados no período.

### Total Pedidos
```DAX
Total Pedidos :=
DISTINCTCOUNT ( vw_funil_vendas[id_pedido] )
```
Resumo: Quantidade de pedidos associados aos leads.

### Total Vendas
```DAX
Total Vendas :=
DISTINCTCOUNT ( vw_funil_vendas[id_venda] )
```
Resumo: Número de vendas concluídas.

### Total Contratos
```DAX
Total Contratos :=
DISTINCTCOUNT ( vw_funil_vendas[numero_contrato] )
```
Resumo: Número de contratos efetivamente ativados.

---

## KPIs Financeiros

### Valor Total Vendas
```DAX
Valor Total Vendas :=
SUM ( vw_funil_vendas[valor_venda] )
```
Resumo: Soma total do valor das vendas fechadas.

### Valor Total Mensalidade Contrato
```DAX
Valor Total Mensalidade Contrato :=
SUM ( vw_funil_vendas[valor_mensalidade] )
```
Resumo: Soma das mensalidades dos contratos ativos (MRR potencial).

---

## Tickets Médios

### Ticket Médio de Venda
```DAX
Ticket Médio Venda :=
DIVIDE ( [Valor Total Vendas], [Total Vendas] )
```
Resumo: Valor médio das vendas realizadas.

### Ticket Médio de Mensalidade
```DAX
Ticket Médio Mensalidade :=
DIVIDE ( [Valor Total Mensalidade Contrato], [Total Contratos] )
```
Resumo: Mensalidade média dos contratos ativados.

---

## Taxas de Conversão do Funil

### Conversão Lead → Pedido (%)
```DAX
Conv Lead → Pedido (%) :=
DIVIDE ( [Total Pedidos], [Total Leads] )
```
Resumo: Mede a eficiência da etapa inicial do funil.

### Conversão Pedido → Venda (%)
```DAX
Conv Pedido → Venda (%) :=
DIVIDE ( [Total Vendas], [Total Pedidos] )
```
Resumo: Conversão entre intenção de compra e venda concluída.

### Conversão Venda → Contrato (%)
```DAX
Conv Venda → Contrato (%) :=
DIVIDE ( [Total Contratos], [Total Vendas] )
```
Resumo: Avalia o sucesso da ativação do serviço.

### Conversão Lead → Contrato (%)
```DAX
Conv Lead → Contrato (%) :=
DIVIDE ( [Total Contratos], [Total Leads] )
```
Resumo: Eficiência total do funil completo.

---

# ⭐ 8.2 Medidas – Carrinhos Analítico (`vw_carrinhos_analitico`)

## Volumes de Carrinhos

### Total Carrinhos
```DAX
Total Carrinhos :=
DISTINCTCOUNT ( vw_carrinhos_analitico[id_carrinho] )
```
Resumo: Total de carrinhos criados.

### Carrinhos Convertidos
```DAX
Carrinhos Convertidos :=
CALCULATE ( [Total Carrinhos], vw_carrinhos_analitico[status_carrinho] = "Convertido" )
```
Resumo: Carrinhos que se transformaram em pedido.

### Carrinhos Abandonados
```DAX
Carrinhos Abandonados :=
CALCULATE ( [Total Carrinhos], vw_carrinhos_analitico[status_carrinho] = "Abandonado" )
```
Resumo: Carrinhos encerrados sem conversão.

---

## Taxas de Conversão e Abandono

### Conversão Carrinho → Pedido (%)
```DAX
Taxa Conversão Carrinho → Pedido (%) :=
DIVIDE ( [Carrinhos Convertidos], [Total Carrinhos] )
```
Resumo: Percentual de carrinhos monetizados.

### Taxa de Abandono de Carrinho (%)
```DAX
Taxa Abandono Carrinho (%) :=
DIVIDE ( [Carrinhos Abandonados], [Total Carrinhos] )
```
Resumo: Percentual de carrinhos que não avançaram no funil.

---

## KPIs Financeiros do Carrinho

### Valor Total dos Carrinhos
```DAX
Valor Total Carrinhos :=
SUM ( vw_carrinhos_analitico[valor_total_itens] )
```
Resumo: Valor agregado de todos os carrinhos.

### Valor de Carrinhos Convertidos
```DAX
Valor Carrinhos Convertidos :=
CALCULATE ( [Valor Total Carrinhos], vw_carrinhos_analitico[status_carrinho] = "Convertido" )
```
Resumo: Valor total monetizado.

### Valor de Carrinhos Abandonados
```DAX
Valor Carrinhos Abandonados :=
CALCULATE ( [Valor Total Carrinhos], vw_carrinhos_analitico[status_carrinho] = "Abandonado" )
```
Resumo: Potencial financeiro perdido.

---

## Tickets Médios

### Ticket Médio Geral
```DAX
Ticket Médio Carrinho :=
DIVIDE ( [Valor Total Carrinhos], [Total Carrinhos] )
```
Resumo: Ticket médio de todos os carrinhos.

### Ticket Médio Convertido
```DAX
Ticket Médio Carrinho Convertido :=
DIVIDE ( [Valor Carrinhos Convertidos], [Carrinhos Convertidos] )
```
Resumo: Ticket médio dos carrinhos que converteram.

### Ticket Médio Abandonado
```DAX
Ticket Médio Carrinho Abandonado :=
DIVIDE ( [Valor Carrinhos Abandonados], [Carrinhos Abandonados] )
```
Resumo: Ticket médio dos carrinhos que não converteram.

---

## Comportamento de Itens

### Quantidade Média de Itens por Carrinho
```DAX
Qtd Média Itens por Carrinho :=
AVERAGEX (
    VALUES ( vw_carrinhos_analitico[id_carrinho] ),
    CALCULATE ( SUM ( vw_carrinhos_analitico[qtde_itens] ) )
)
```
Resumo: Média de itens adicionados por carrinho.

### Quantidade Média de Produtos Distintos
```DAX
Qtd Média Produtos por Carrinho :=
AVERAGEX (
    VALUES ( vw_carrinhos_analitico[id_carrinho] ),
    CALCULATE ( DISTINCTCOUNT ( vw_carrinhos_analitico[id_produto] ) )
)
```
Resumo: Variedade média de produtos adicionados.
