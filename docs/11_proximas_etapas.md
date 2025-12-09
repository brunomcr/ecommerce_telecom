# 🚀 11. PRÓXIMAS ETAPAS – Evolução do Data Warehouse & Analytics

Esta seção apresenta o roadmap de evolução do projeto, incluindo melhorias estruturais, expansão analítica, governança de dados e preparação para machine learning.  
As etapas foram reorganizadas para refletir uma jornada de maturidade de dados típica de e-commerces de telecom.

---

# 📌 11.1 Dimensões Avançadas (Canal e Campanha)

Hoje, `origem` e `nome_campanha` são textos livres dentro das tabelas fato.  
Para análises profissionais de marketing e atribuição, recomenda-se criar:

### **11.1.1 Criar `dim_canais`**
Campos sugeridos:
- id_canal  
- nome_canal  
- tipo_canal (Pago, Orgânico, Social, E-mail etc.)  
- categoria (Branding, Performance etc.)

### **11.1.2 Criar `dim_campanhas`**
Campos sugeridos:
- id_campanha  
- nome_campanha  
- data_inicio  
- data_fim  
- orçamento  
- custo_total  
- tipo_campanha (Branding, Performance, CRM etc.)

### Benefícios:
- Normalização dos dados de mídia  
- Melhor atribuição por canal/campanha  
- Suporte a ROI, CAC e eficiência comercial

---

# 📌 11.2 Expansão de Jornadas Operacionais (Instalações & Cancelamentos)

Telecom possui processos críticos além da venda. Por isso:

### **11.2.1 Criar `fat_instalacoes`**
Campos possíveis:
- id_instalacao  
- numero_contrato  
- data_agendamento  
- data_instalacao  
- status_instalacao  
- tecnico_responsavel  

KPI derivados:
- Tempo venda → instalação  
- Instalações atrasadas  
- Taxa de instalação por canal  

### **11.2.2 Criar `fat_cancelamentos`**
Campos possíveis:
- id_cancelamento  
- numero_contrato  
- data_cancelamento  
- motivo_cancelamento  
- valor_mrr_perdido  

KPI derivados:
- Churn rate  
- MRR perdido  
- Churn por campanha/origem  
- Perfil do cliente churnado  

---

# 📌 11.3 Views Analíticas Adicionais

Com as novas tabelas, criar novas estruturas semânticas:

### **11.3.1 `vw_instalacoes`**
- Distribuição de SLA  
- Percentual de instalações concluídas no prazo  
- Conversão Venda → Instalação  

### **11.3.2 `vw_churn`**
- Cálculo de churn mensal  
- MRR perdido  
- Reativação de contratos  
- Perfil de churn  

### **11.3.3 Ajustes nas views existentes**
Atualizar:
- `vw_funil_vendas`  
- `vw_cliente_360`  
- `vw_mrr`  

Para incorporar:
- id_canal / id_campanha  
- datas adicionais  
- rotinas de churn e instalação  

---

# 📌 11.4 Data Quality & Governança

Incluir checagens estruturadas para garantir a confiabilidade do DW:

### Exemplos de validações:
- Datas inconsistentes (data_venda < data_pedido)  
- IDs duplicados  
- Campos obrigatórios nulos  
- Códigos de campanha inválidos  
- Regras de negócio quebradas (ex.: venda sem pedido)  

### Recomendações:
- Criar `vw_data_quality` consolidando erros  
- Registrar score de qualidade por tabela  
- Automatizar validações no ETL

---

# 📌 11.5 Maturidade Analítica – Machine Learning

O DW já fornece dados prontos para modelos avançados.  
Próximas iniciativas:

### **11.5.1 Modelo de Propensão de Compra**
Objetivo: prever probabilidade de lead virar pedido/venda.  
Features: GA, carrinhos, origem, campanha, produto etc.

### **11.5.2 Modelo de Abandono de Carrinho**
Objetivo: prever carrinhos com maior risco de abandono.

### **11.5.3 Modelo de Churn**
Objetivo: prever clientes com maior chance de cancelar.

### **11.5.4 Atualizar DW com tabelas de scoring**
- fat_propensao  
- fat_churn_risco  
- fat_carrinho_score  

---

# 📌 11.6 Automação & Orquestração

Para profissionalizar o pipeline:

### **11.6.1 Migrar carga manual para pipeline**
Ferramentas sugeridas:
- Airflow  
- dbt  
- Prefect  

### **11.6.2 Criar camadas Bronze, Silver, Gold**
Padrões modernos de engenharia de dados.

### **11.6.3 Versionar DDLs e views**
Automatizar criação e atualização das estruturas.

---

# 📌 11.7 Power BI – Modelo Avançado

Melhorias adicionais:

- Mapa completo de relacionamentos para novas dimensões  
- KPIs para churn, CAC, LTV, ROI  
- Painel operacional de instalação  
- Painel de retenção (cohort analysis)  

---
