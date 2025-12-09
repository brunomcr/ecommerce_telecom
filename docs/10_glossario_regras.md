# 🧠 Glossário, Regras de Negócio e Assumptions

## 10.1 Glossário

**Lead** – Registro de interesse de um potencial cliente, geralmente capturado via formulário.  
**Sessão (GA)** – Conjunto de interações de um usuário no site/app em um período.  
**Carrinho** – Estrutura criada quando o usuário seleciona um ou mais produtos para compra.  
**Pedido** – Confirmação de intenção de compra.  
**Venda** – Pedido aprovado/comercialmente concluído.  
**Contrato** – Relação formal ativa de serviço com o cliente.  
**Faturamento** – Emissão de faturas associadas a contratos.  
**MRR** – *Monthly Recurring Revenue*, receita recorrente mensal.  
**Abandono de Carrinho** – Carrinho sem pedido associado após determinada janela de tempo.  
**Origem / Canal** – De onde veio o tráfego (orgânico, pago, social, e-mail, etc.).  
**Campanha** – Grupo de esforços de marketing identificado por nome (UTM, CRM, etc.).  

---

## 10.2 Regras de Negócio (Resumo)

- Um **lead** é identificado por `id_lead` e pode estar associado a um `session_id` (GA) e a um CPF/CNPJ.  
- Um **carrinho** é considerado **convertido** quando possui `id_pedido` não nulo.  
- Um carrinho é **abandonado** quando **não** possui `id_pedido`.  
- Um **pedido** é a ponte entre carrinho e venda; se não houver venda, pode indicar problema de aprovação ou desistência.  
- Uma **venda** está associada a um **contrato** via `numero_contrato`.  
- Um **contrato** gera múltiplas faturas (tabela `fat_faturamento`).  
- **MRR** é calculado por competência (YYYY-MM) com base nas faturas (`vw_mrr`).  

---

## 10.3 Assumptions e Limitações

- Os dados são **sintéticos** (não reais).  
- IDs (`id_cliente`, `id_pedido`, `id_venda` etc.) são gerados artificialmente.  
- A camada GA (`fat_ga_sessoes` e `fat_ga_eventos`) é simulada.  
- Não há integração real com sistemas de billing/CRM.  
- As regras de abandono de carrinho não consideram janelas dinâmicas de tempo, apenas a existência ou não de pedido.  
- O modelo é focado em **análise** (BI), não em **processamento transacional**.
