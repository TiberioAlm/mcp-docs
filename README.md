# mcp-docs

Documentação consolidada do conjunto de 10 MCPs fiscais BR mantidos em `~/mcp/`.

## Conteúdo

- [`mcp-review-20260515.md`](mcp-review-20260515.md) — Revisão completa contra best practices (skill `mcp-builder`) com roadmap Fases 1-5 e status final.
- [`mcp-pending-adjustments.md`](mcp-pending-adjustments.md) — Ajustes pós-roadmap aplicados (origin guard, permission gates, Pydantic, aliases, CI).

## MCPs cobertos (todos com tag `v1.0.0`)

| MCP | Repo |
|---|---|
| nfse_nacional | https://github.com/TiberioAlm/nfse_nacional |
| dirbi | https://github.com/TiberioAlm/dirbi |
| gclick | https://github.com/TiberioAlm/gclick |
| simples_nacional | https://github.com/TiberioAlm/simples_nacional |
| integra_contador | https://github.com/TiberioAlm/integra_contador |
| esocial | https://github.com/TiberioAlm/esocial |
| dominio | https://github.com/TiberioAlm/dominio |
| open_finance | https://github.com/TiberioAlm/open_finance |
| reinf | https://github.com/TiberioAlm/reinf |
| siscomex | https://github.com/TiberioAlm/siscomex |

## Roadmap entregue (v1.0.0, 2026-05-15)

- ✅ Fase 1 — Tool annotations (4 hints) em todas tools
- ✅ Fase 2 — Pagination canônica `{items, count, total_count, offset, limit, has_more, next_offset}`
- ✅ Fase 3 — Flag `response_format: "json" | "markdown"` em tools tabulares
- ✅ Fase 4 — Harmonização de prefixo (`.` em todos)
- ✅ Fase 5 — Pydantic validation, evento.enviar dry-run, siscomex standby, open_finance descriptions
- ✅ Ajustes pós-roadmap — origin guard edge cases, permission gates, aliases removed, CI GitHub Actions
