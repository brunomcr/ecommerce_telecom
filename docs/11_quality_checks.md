# ✅ 11. Quality Checks (Data Contracts) – Views e Modelo

Este arquivo define **checks executáveis** (SQL) para validar os **contratos de dados** da camada semântica (views).

Objetivo:
- Garantir **granularidade** (unicidade) conforme definido no modelo.
- Garantir **não-nulos** em chaves mínimas.
- Garantir **domínios** esperados (RESIDENCIAL / MOVEL).

> Execução: rode os SQLs abaixo no Postgres após criar tabelas e views. O resultado esperado é **zero linhas** (exceto onde indicado).

---

## 11.1 Unicidade de granularidade

### 11.1.1 `vw_res_funil_vendas` – 1 linha por `id_lead`

```sql
SELECT id_lead, COUNT(*) AS qt
FROM public.vw_res_funil_vendas
GROUP BY id_lead
HAVING COUNT(*) > 1;
```

### 11.1.2 `vw_mov_funil_vendas` – 1 linha por `id_pedido`

```sql
SELECT id_pedido, COUNT(*) AS qt
FROM public.vw_mov_funil_vendas
GROUP BY id_pedido
HAVING COUNT(*) > 1;
```

---

## 11.2 Não-nulos em chaves mínimas

### 11.2.1 `vw_res_mrr` – chaves mínimas

```sql
SELECT *
FROM public.vw_res_mrr
WHERE year_month IS NULL
   OR numero_contrato IS NULL;
```

### 11.2.2 `vw_mov_mrr` – chaves mínimas

```sql
SELECT *
FROM public.vw_mov_mrr
WHERE year_month IS NULL
   OR id_linha IS NULL;
```

---

## 11.3 Domínios esperados

### 11.3.1 `vw_funil_consolidado`

```sql
SELECT dominio, COUNT(*) AS qt
FROM public.vw_funil_consolidado
GROUP BY dominio;
```

**Resultado esperado:** apenas `RESIDENCIAL` e `MOVEL`.

---

## 11.4 Integridade referencial (checks operacionais)

### 11.4.1 Sessões GA sem data derivada (join com `dim_date`)

```sql
SELECT session_id, data_sessao
FROM public.fat_ga_sessoes
WHERE data_sessao IS NOT NULL
  AND data_sessao_date IS NULL;
```

### 11.4.2 Eventos GA sem data derivada (join com `dim_date`)

```sql
SELECT event_id, event_timestamp
FROM public.fat_ga_eventos
WHERE event_timestamp IS NOT NULL
  AND event_date IS NULL;
```
