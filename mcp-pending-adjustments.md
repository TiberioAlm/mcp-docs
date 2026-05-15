# Plano — Ajustes pendentes pós-roadmap

**Data:** 2026-05-15
**Contexto:** Roadmap inicial (Fases 1-5) entregue. Este documento consolida os 12 ajustes residuais identificados em reviews, agrupados por afinidade, com decisão sobre breaking changes, ordem e paralelização.

Exclusão explícita: **transmissão fiscal real** (SOAP/REST contra Receita/SERPRO/Portal Único) fora de escopo até decisão futura do usuário.

---

## Agrupamento

### Grupo A — Ajustes de documentação inline (não-breaking, baixo risco)

Pode rodar em paralelo. 1 orquestrador por MCP.

| # | MCP | Mudança | Arquivos |
|---|---|---|---|
| 1 | integra_contador | Esclarecer fluxo `autenticar_procurador` (cert procurador vs cert escritório) | `src/tools/autentica_procurador/*.ts` + `README.md` |
| 2 | simples_nacional | Clarear semântica de `classificacao: classificacaoSchema.optional()` em `apuracao.simular` (null = reusar anterior, redetectar, ou erro?) | `src/tools/index.ts` + decisão de comportamento + tests |
| 3 | simples_nacional | Documentar fallback `SIMPLES_DISABLE_SIBLING_MCPS=1` | `README.md` + description da tool `datamart.importar_evidencias` |

### Grupo B — Defesa em profundidade (não-breaking)

| # | MCP | Mudança |
|---|---|---|
| 4 | esocial | Replicar `ensurePermission` do gclick nas tools de scraping de portal (`esocial.read.portal`) — checagem em 2 pontos (tool edge + service) |

### Grupo C — Breaking changes coordenados (afetam consumidores)

| # | MCP | Mudança | Breaking |
|---|---|---|---|
| 5 | nfse_nacional | Remover aliases deprecated (`nfse.notas.*` que duplicam `nfse.*`) | ⚠️ SIM — quem usa nomes antigos quebra |
| 6 | integra_contador | Renomear pkg `serpro-mcp` → `serpro-mcp-server` em `package.json` | ⚠️ Minor — só afeta importadores do pkg |

### Grupo D — Pydantic restante no dominio (não-breaking, expansão)

| # | MCP | Mudança |
|---|---|---|
| 7 | dominio | Adicionar `Annotated[Field()]` nas ~17 tools restantes (catálogo, fluxos de revisão, dirbi_*, simples_apuracao_*) — completar cobertura iniciada na Fase 5 |

### Grupo E — Hardening do origin guard (não-breaking)

| # | MCPs | Mudança |
|---|---|---|
| 8 | Todos com `src/auth/origin.ts` (nfse_nacional, esocial, dirbi, reinf, simples_nacional, gclick, siscomex, integra_contador) | Edge cases: rejeitar `"null"` literal (sandboxed browsers), tratar `file://`, normalizar IPv4-mapped IPv6 (`::ffff:127.0.0.1`); adicionar nota no README sobre breaking de default |

### Grupo F — Infra de processo (cross-cutting)

| # | Item | Esforço |
|---|---|---|
| 9 | GitHub Actions CI nos 10 repos (typecheck + test + build em PRs e push pra main) | médio — template único reaplicado |
| 10 | Release tags `v1.0.0` em cada repo pós-roadmap | trivial — `git tag -a` em loop |
| 11 | Commitar/comitar `/home/tiberioalm/mcp/docs/` em algum lugar versionado (criar repo `mcp-docs` ou jogar em `dominio/docs/` que já tem `docs/`?) | baixo |
| 12 | Smoke test E2E via MCP Inspector pelo menos no piloto (nfse_nacional) — registrar comando + outputs esperados em README | baixo |

---

## Decisões pendentes do usuário (estimo respostas, mas confirmo se quiser)

1. **Aliases deprecated nfse**: deletar direto (consistente com diretiva "sem legacy") — assumo SIM.
2. **`classificacao` null em simples**: 3 opções
   - (a) null = redetectar (mais previsível, mas custo de chamada extra)
   - (b) null = reusar última (mais barato, mas estado escondido)
   - (c) null = erro (forçar caller a decidir)
   - **Recomendo (a)** — explícito > implícito.
3. **`mcp-docs` repo**: criar novo repo `TiberioAlm/mcp-docs` (recomendo) OU mover pra `mcp/dominio/docs/` (acopla).
4. **CI**: GitHub Actions canônico (`.github/workflows/ci.yml`) com matrix por node version? Ou simples (Node 24 only)?

Se não responder, vou tomar as decisões marcadas como "recomendo".

---

## Ordem de execução paralela (4 batches)

**Batch 1 (não-breaking docs/expansão):** Grupos A + D + E lançados em paralelo
- 3 orquestradores: integra_contador docs, simples_nacional docs+classificacao, dominio Pydantic-restante
- 1 orquestrador: edge cases origin guard nos 8 repos (pode iterar)

**Batch 2 (defesa em profundidade):** Grupo B sozinho
- 1 orquestrador: esocial permission gate

**Batch 3 (breakings):** Grupo C
- 2 orquestradores: nfse aliases out, integra_contador pkg rename

**Batch 4 (infra):** Grupo F
- 1 orquestrador: CI template + apply em 10 repos
- Manualmente eu: release tags + decisão sobre repo de docs + smoke test piloto

Tempo estimado total: ~30-45 minutos de execução paralela.

---

## Verificação por item

Cada orquestrador deve:
- typecheck + test + build verdes
- commit atômico
- branch + merge --no-ff em main local
- push pra origin/main no fim do batch

Doc tracker `mcp-review-20260515.md` atualizado ao final de cada grupo.
