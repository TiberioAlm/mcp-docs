# Revisão dos MCPs contra best practices

**Data:** 2026-05-15
**Critério:** skill `mcp-builder` (Anthropic) — Phase 3 review, contra `reference/mcp_best_practices.md`
**Escopo:** 10 MCPs ativos em `/home/tiberioalm/mcp/`

---

## Adesão por MCP

| MCP | Stack | Tools | Naming | Validation | Pagination | Annotations | Response Fmt | Security |
|---|---|---|---|---|---|---|---|---|
| **dirbi** | TS/HTTP | 6 | ✅ `dirbi.*` | ✅ Zod | ✅ Fase 2 (2 tools) | ✅ Fase 1 (2026-05-15) | ✅ Fase 3 (1 tool) | ✅ |
| **esocial** | TS/HTTP | 27 | ✅ `esocial.*` | ✅ Zod+regex | ✅ Fase 2 (12 tools) | ✅ Fase 1 (2026-05-15) | ✅ Fase 3 (12 tools) | ⚠️ falta permission gate em portal |
| **gclick** | TS/HTTP | 11 | ✅ Fase 4 (`gclick_*` → `gclick.*`) | ✅ Zod | ✅ Fase 2 (3 tools) | ✅ Fase 1 (2026-05-15) | ✅ Fase 3 (3 tools) | ✅ |
| **integra_contador** | TS/HTTP | 107 | ✅ `serpro.*` | ✅ Zod + custom (CNPJ/CPF) | ✅ Fase 2 (14 tools) | ✅ Fase 1 (2026-05-15) | ✅ Fase 3 (14 tools) | ✅ |
| **simples_nacional** | TS/HTTP | 15 | ✅ `simples.*` | ✅ Zod | ✅ Fase 2 (3 tools) | ✅ Fase 1 (2026-05-15) | ✅ Fase 3 (2 tools) | ✅ |
| **nfse_nacional** | TS/HTTP | 22 | ✅ `nfse.*` (com aliases deprecated) | ✅ Zod | ✅ Fase 2 (consultar_periodo) | ✅ Fase 1 (piloto, 2026-05-15) | ✅ Fase 3 (3 tools, com override summary) | ✅ |
| **reinf** | TS/HTTP | 6 (Fase 5: +evento.enviar) | ✅ `reinf.*` | ✅ Zod | N/A (single-resource lookup) | ✅ Fase 1 (2026-05-15) | N/A (sem listagens) | ✅ |
| **siscomex** | TS/HTTP | 1 (Fase 5: standby) | ✅ `siscomex.status` | ✅ Zod | N/A (standby) | ✅ Fase 1 (2026-05-15) | N/A (standby) | ⚠️ standby |
| **dominio** | Py/FastMCP | 34 | ✅ Fase 4 (`dominio.*` explícito) | ✅ Fase 5 (Pydantic Annotated em 17 tools) | ✅ Fase 2 (MAX_ROWS removido) | ✅ Fase 1 (2026-05-15) | ✅ Fase 3 (8 tools) | ✅ |
| **open_finance** | TS/HTTP | 5 | ✅ `openfinance.*` | ✅ Zod | ✅ Fase 2 (2 tools) | ✅ Fase 1 (2026-05-15) | ✅ Fase 3 (2 tools) | ✅ |

**Pontos fortes universais:** transport correto (HTTP streamable ou stdio limpo), security sólida (env vars + redaction), validation Zod/Pydantic em quase todos, naming snake_case com prefixo de serviço.

---

## 5 issues sistêmicas (afetam todos os MCPs)

### 1. Tool annotations ausentes

Universal. Nenhum MCP (exceto `dominio` com `readOnlyHint` parcial) declara `readOnlyHint` / `destructiveHint` / `idempotentHint` / `openWorldHint`.

**Crítico em tools transmissoras:**
- `serpro.pgdasd.entregar_declaracao` (transmite DAS à Receita)
- `nfse.dps.emitir`, `nfse.evento.cancelar` (emite/cancela NF-e)
- `dirbi.lote.enviar` (transmite DIRBI)
- `simples.empresa.perfil_atualizar_decisao` (escreve em README.md)
- `gclick_resource_delete`, `gclick_resource_create`

### 2. Pagination não padronizada

Apenas `nfse_nacional.consultar_periodo` implementa `limit/offset`. Os demais:
- Retornam arrays inteiros (`dirbi.beneficios.listar`, `esocial.portal-tabelas-*`)
- Usam `limit` sem `offset` (`simples.tabelas.cnae_sn_consultar`)
- Hardcoded cap silencioso (`dominio` com `MAX_ROWS=1000`)

**Falta universal:** expor `has_more`, `total_count`, `next_offset` ao cliente.

### 3. Response format fixo em JSON

Nenhum MCP suporta parâmetro `response_format=markdown`. Tools que retornam tabelas/auditorias seriam muito mais legíveis em markdown:
- `simples.carteira.auditar_elegibilidade`
- `dirbi.beneficios.listar`
- `dominio.balancete`
- `nfse.insights.competencia`

### 4. Inconsistência de prefixo separator

- **Ponto (8 MCPs):** `nfse.*`, `simples.*`, `serpro.*`, `reinf.*`, `siscomex.*`, `dirbi.*`, `esocial.*`, `openfinance.*`
- **Underscore (2 MCPs):** `gclick_*`, `dominio_*`

Padronizar para um só facilita discovery pra agentes (tab completion, autocomplete, busca textual).

### 5. siscomex parado em skeleton

`notImplemented()` em 2 das 3 tools. Decidir: completar ou remover de produção.

---

## Issues específicas por MCP (prioridade alta)

### dirbi
- Pagination em `dirbi.beneficios.listar`
- Annotations
- Resposta hardcoded JSON em `src/mcp-server.ts:65`

### esocial
- Annotations em 29 tools (esforço alto, ganho alto)
- Pagination em `portal-tabelas-*` e `eventos-listar-*`
- Replicar `ensurePermission` do gclick para `esocial.read.portal`

### gclick
- Harmonizar prefixo `gclick_` → `gclick.` (alinha com resto do ecossistema)
- Documentar pagination contract em response de `gclick_resource_list`
- Annotations

### integra_contador (serpro)
- **Annotations (CRÍTICO):** 15 tools PGDASD são destructive transmissoras
- Pagination em 12 tools de listagem (MIT, PagToWeb, Parcelamentos, Caixapostais)
- Renomear pkg → `serpro-mcp-server` (minor)
- Esclarecer fluxo híbrido `autenticar_procurador` (cert do procurador) vs cert do escritório de `config/tenants.json`

### simples_nacional
- Annotations
- Pagination com `offset+has_more` em `tabelas.cnae_sn_consultar` e `atividades_consultar`
- Clarear semântica de `classificacao: classificacaoSchema.optional()` — null = reusar anterior ou redetectar?
- Documentar fallback quando `SIMPLES_DISABLE_SIBLING_MCPS=1`

### nfse_nacional
- Remover aliases deprecated (`nfse.notas.*` vs `nfse.*`) ou adicionar deprecation hint formal
- Adicionar `has_more` na response de paginação
- Annotations

### reinf
- **Falta tool principal `reinf.evento.enviar`** — atualmente só 5 tools de consulta
- Annotations
- Documentar XSD validation errors no schema

### siscomex
- Completar implementação real (Portal Único) ou marcar `disabled` no manifest
- Sair de `notImplemented()` para mock DB read-only, depois iterar
- Validation Zod superficial (apenas `z.string().min(1)`)

### dominio
- Pydantic models para validar `empresa>0`, `mes 1..12`, `ano≥2000`
- Expor `has_more`/`truncated`/`next_offset` no lugar do `MAX_ROWS=1000` silencioso (`src/db.py:41`)
- Completar annotations além de `readOnlyHint` (`destructiveHint`, `idempotentHint`, `openWorldHint`)

### open_finance
- **Descriptions genéricas** (`"Listar participantes Open Finance"` → enriquecer com filtros, retorno, exemplos)
- Annotations
- Pagination em `listParticipants`

---

## Roadmap sugerido (ordem de impacto)

### Fase 1 — Annotations (1 sprint)

Adicionar `annotations: { readOnlyHint, destructiveHint, idempotentHint, openWorldHint }` em **todas** as tools. Maior ganho de qualidade pelo menor esforço. Reduz risco de transmissões acidentais a Receita/SERPRO/Caixa.

**Padrão sugerido:**
```typescript
defineTool({
  name: "serpro.pgdasd.entregar_declaracao",
  description: "...",
  inputSchema: {...},
  annotations: {
    destructiveHint: true,
    idempotentHint: false,
    openWorldHint: true,
    readOnlyHint: false
  },
  handler: async (input) => {...}
})
```

### Fase 2 — Pagination padrão (1–2 sprints)

Criar helper compartilhado em `src/lib/pagination.ts` (TS) e `src/lib/pagination.py` (Python) com:

```typescript
// Schema input
export const paginationInput = {
  limit: z.number().int().min(1).max(200).default(50),
  offset: z.number().int().min(0).default(0)
};

// Response wrapper
export function paginatedResponse<T>(items: T[], total: number, limit: number, offset: number) {
  return {
    items,
    total_count: total,
    count: items.length,
    offset,
    limit,
    has_more: offset + items.length < total,
    next_offset: offset + items.length < total ? offset + limit : null
  };
}
```

Aplicar nas ~30 tools de listagem identificadas.

### Fase 3 — Response format flag (1 sprint)

Adicionar `response_format: "json" | "markdown"` (default `json`). Implementar renderer markdown em `_lib.ts`. Aplicar nas tools mais consumidas:
- `dominio.balancete`, `dominio.razao`, `dominio.folha_pagamento`
- `simples.carteira.auditar_elegibilidade`, `simples.apuracao.auditar_periodo`
- `dirbi.beneficios.listar`
- `nfse.danfse.baixar`, `nfse.insights.competencia`
- `serpro.pagtoweb.consultar_pagamentos`

### Fase 4 — Harmonização (curto, breaking)

Decidir ponto vs underscore. Migrar `gclick` e `dominio` (breakings — comunicar antes, manter aliases por 1 versão).

**Recomendação:** ponto (`.`), pois 8/10 MCPs já usam e segue padrão de namespaces hierárquicos.

### Fase 5 — Completar gaps

- `reinf.evento.enviar` (tool principal faltante)
- Decisão sobre `siscomex` (completar ou descontinuar)
- Descriptions enriquecidas no `open_finance`
- Pydantic no `dominio`

---

## Apêndice: como verificar conformidade

Para validar uma tool individualmente, checar:

- [ ] Nome em snake_case com prefixo do serviço
- [ ] `description` ≥ 1 frase explicando funcionalidade, filtros, retorno
- [ ] Input schema validado (Zod/Pydantic) com `.describe()` em cada campo
- [ ] Constraints específicas (CNPJ, CPF, intervalo de datas, enum)
- [ ] `annotations` declaradas (4 hints)
- [ ] Listagem tem `limit`/`offset` + retorna `has_more`/`total_count`
- [ ] Errors retornam mensagem actionable, sem stack trace, com sugestão de próximo passo
- [ ] Secrets em env/config, nunca hardcoded
- [ ] Logs em stderr (stdio) ou estruturados (HTTP)
- [ ] Operações destrutivas têm flag `dry_run` ou `confirm` quando aplicável

---

*Gerado via subagentes Explore paralelos aplicando a skill `mcp-builder`.*
