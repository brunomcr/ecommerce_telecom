# 🧠 Glossário, Regras de Negócio e Assumptions

## 10.1 Glossário

**Lead** – Registro de interesse de um potencial cliente, geralmente capturado via formulário.  
**Sessão (GA)** – Conjunto de interações de um usuário no site/app em um período.  
**Carrinho** – Estrutura criada quando o usuário seleciona um ou mais produtos para compra.  
**Pedido** – Confirmação de intenção de compra.  
**Venda** – Pedido aprovado/comercialmente concluído.  
**Contrato** – Relação formal ativa de serviço com o cliente.  
**Instalação** – Etapa operacional de ativação do serviço contratado (tabela `fat_instalacoes`).  
**Cancelamento** – Encerramento do contrato pelo cliente ou pela empresa (tabela `fat_cancelamentos`).  
**Churn** – Cliente ou contrato que deixa de gerar receita recorrente (cancelado).  
**Faturamento** – Emissão de faturas associadas a contratos.  
**MRR** – *Monthly Recurring Revenue*, receita recorrente mensal.  
**MRR Perdido** – Receita recorrente estimada que deixa de ser gerada após o churn (`valor_mrr_perdido`).  
**Abandono de Carrinho** – Carrinho sem pedido associado após determinada janela de tempo.  
**Origem / Canal** – De onde veio o tráfego (orgânico, pago, social, e-mail, etc.), normalizado em `dim_canais`.  
**Campanha** – Grupo de esforços de marketing identificado por nome (UTM, CRM, etc.), normalizado em `dim_campanhas`.  
**SLA de Instalação** – Tempo entre agendamento e conclusão da instalação (em dias).  

---

## 10.2 Regras de Negócio (Resumo)

- Um **lead** é identificado por `id_lead` e pode estar associado a um `session_id` (GA), a um CPF/CNPJ e a um **canal/campanha** (`id_canal`, `id_campanha`).  
- Um **carrinho** é considerado **convertido** quando possui `id_pedido` não nulo.  
- Um carrinho é **abandonado** quando **não** possui `id_pedido`.  
- Um **pedido** é a ponte entre carrinho e venda; se não houver venda, pode indicar problema de aprovação ou desistência.  
- Uma **venda** está associada a um **contrato** via `numero_contrato`.  
- Um **contrato** gera múltiplas faturas (tabela `fat_faturamento`).  
- Uma **instalação** está vinculada a um contrato (`numero_contrato`) e representa a ativação do serviço.  
- Um **cancelamento** está vinculado a um contrato (`numero_contrato`) e marca o churn.  
- **Churn** é caracterizado por contratos com registro em `fat_cancelamentos` e/ou `data_fim` preenchida em `fat_contratos`.  
- **MRR** é calculado por competência (YYYY-MM) com base nas faturas (`vw_mrr`).  
- **MRR Perdido** é calculado a partir de `valor_mrr_perdido` em `fat_cancelamentos`, consolidado em `vw_mrr` e `vw_churn`.  
- Canais e campanhas devem ser analisados a partir das dimensões `dim_canais` e `dim_campanhas` e não apenas pelo texto livre nas FATs.

---

## 10.3 Assumptions e Limitações

- Os dados são **sintéticos** (não reais).  
- IDs (`id_cliente`, `id_pedido`, `id_venda` etc.) são gerados artificialmente.  
- A camada GA (`fat_ga_sessoes` e `fat_ga_eventos`) é simulada.  
- Não há integração real com sistemas de billing/CRM.  
- As regras de abandono de carrinho não consideram janelas dinâmicas de tempo, apenas a existência ou não de pedido.  
- O **SLA de instalação** é calculado de forma simples (diferença em dias), não considerando reagendamentos múltiplos.  
- O **MRR perdido** é estimado com base na mensalidade vigente do contrato e pode não refletir descontos/promoções futuras.  
- O modelo é focado em **análise (BI)**, não em **processamento transacional**.
