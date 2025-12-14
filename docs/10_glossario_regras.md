# 🧠 Glossário, Regras de Negócio e Assumptions

Este documento define conceitos e regras para manter coerência nas análises, principalmente após a separação de domínios **Residencial** e **Móvel**.

---

## 10.1 Glossário

**Lead** – Registro de interesse de um potencial cliente, geralmente capturado via formulário.  
**Sessão (GA)** – Conjunto de interações de um usuário no site/app em um período.  
**Carrinho (Residencial)** – Estrutura criada quando o usuário seleciona produtos/planos residenciais para compra.  
**Pedido** – Confirmação de intenção de compra.  
**Venda** – Pedido aprovado/comercialmente concluído.  

**Contrato (Residencial)** – Relação formal ativa de serviço residencial com o cliente (entidade recorrente).  
**Instalação (Residencial)** – Etapa operacional de ativação do serviço contratado.  
**Linha / Ativação (Móvel)** – Entidade recorrente móvel representada pela **ativação de linha** (tabela `fat_mov_linhas_ativacoes`), geralmente identificada por `id_linha` e opcionalmente por `msisdn`.  

**Cancelamento (Residencial)** – Encerramento do contrato (tabela `fat_res_cancelamentos`).  
**Cancelamento (Móvel)** – Encerramento da linha (tabela `fat_mov_cancelamentos`).  
**Churn** – Entidade recorrente que deixa de gerar receita recorrente: contrato (res) ou linha (mov).  

**Faturamento** – Emissão de faturas associadas à entidade recorrente (contrato/linha).  
**MRR** – *Monthly Recurring Revenue*, receita recorrente mensal.  
**MRR Perdido** – Receita recorrente estimada que deixa de ser gerada após churn (`valor_mrr_perdido`).  

**Canal** – Origem/canal de aquisição normalizado em `dim_canais`.  
**Campanha** – Campanha de marketing normalizada em `dim_campanhas`.  
**Produto** – Plano/serviço vendido, normalizado em `dim_produtos`, com `tipo_produto` = RESIDENCIAL/MOVEL.

---

## 10.2 Regras de Negócio (Resumo)

### Regras comuns
- Dimensões (`dim_*`) são **compartilhadas** e garantem consistência por cliente/produto/tempo/canal/campanha.
- Em análises temporais:
  - **diário**: preferir `dim_date`
  - **mensal**: usar `year_month` / `dim_month`

### Regras – Residencial
- Um **carrinho** é **convertido** quando possui `id_pedido` não nulo.
- Funil principal: **Lead → Carrinho → Pedido → Venda → Contrato**.
- Entidade recorrente: **Contrato** (`numero_contrato`).
- **Instalação** é etapa operacional vinculada ao contrato.
- Churn: cancelamento do contrato (`fat_res_cancelamentos`).
- MRR: calculado por competência a partir de `fat_res_faturamento` e enriquecido em `vw_res_mrr`.

### Regras – Móvel
- Funil principal: **Lead → Pedido → Venda → Linha Ativa**.
- Entidade recorrente: **Linha/Ativação** (`id_linha`, opcionalmente `msisdn`).
- Churn: cancelamento da linha (`fat_mov_cancelamentos`).
- MRR: calculado por competência a partir de `fat_mov_faturamento` e enriquecido em `vw_mov_mrr`.

---

## 10.3 Assumptions (para dados fictícios)

- Campanha e canal podem existir como texto “raw” nas fatos (origem/utm), mas a análise deve priorizar `id_canal` e `id_campanha` (normalizados).
- `msisdn` pode ser nulo/mascarado por privacidade em dados sintéticos.
- O vínculo entre venda e ativação/contrato pode ter latência (data_venda ≠ data_ativacao / data_instalacao).
- Em visão executiva cross-domínio, usar `vw_funil_consolidado` com filtro `dominio` para evitar comparações indevidas.


---

## 10.4 Padronização (Conformed Dimensions) – Canal e Campanha

Como os dados são sintéticos/flat, é esperado que existam campos **raw** (ex.: `origem`, `nome_campanha`) nas fatos.  
Para análises consistentes (e comparações executivo), a regra é:

- **Sempre priorizar** `id_canal` e `id_campanha` (normalizados) nas medidas e visuais.
- Usar `dim_canais.canal_grupo` e `dim_canais.midia_tipo` para visões executivas e segmentações estáveis.
- Usar `dim_campanhas.campanha_objetivo` para classificar performance por finalidade.

### Regra de mapeamento (padrão)
1. Padronizar valores raw (trim, lower, remover acentuação se aplicável).
2. Mapear para um único `id_canal`/`id_campanha`.
3. Manter o raw apenas como auditoria/diagnóstico.

### Exemplo (tabela de referência – mock)
| Raw (source/medium/origem) | Canal Dim (`nome_canal`) | `canal_grupo` | `midia_tipo` |
|---|---|---|---|
| google / cpc | Google Ads | Mídia Paga | Search |
| facebook / paid_social | Meta Ads | Mídia Paga | Social |
| afiliado_xyz / referral | Afiliados | Afiliados | Referral |
| (direct) / (none) | Direto | Orgânico | Referral |

---

## 10.5 Granularidade (Views de Funil)

Para evitar **inflar KPIs** em joins 1:N, as views de funil assumem granularidade “oficial”:

- `vw_res_funil_vendas`: **1 linha por lead** (deduplicação por pedido e venda via `ROW_NUMBER`)
- `vw_mov_funil_vendas`: **1 linha por pedido** (deduplicação por venda e linha via `ROW_NUMBER`)

