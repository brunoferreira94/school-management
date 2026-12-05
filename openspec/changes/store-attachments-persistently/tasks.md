# Tasks — Armazenamento persistente de anexos

## Fase 0 — Decisão

- [ ] 0.1 Dono aprova o backend: **A (Postgres bytea, recomendado)** ou B (Supabase Storage)
- [ ] 0.2 Definir política de retenção (ciclo do `Asset` ou do tenant) e fallback para registros legados

## Fase 1 — Modelo

- [ ] 1.1 Entidade `AssetAttachmentContent` (AttachmentId, TenantId, Content bytea) mapeada no `SchoolContext`
- [ ] 1.2 Migration `AddAssetAttachmentContents` (FK para `AssetAttachments`, índice por TenantId)
- [ ] 1.3 Garantir que `ListByAssetIdAsync` **nunca** carrega a coluna `Content`

## Fase 2 — Storage

- [ ] 2.1 Interface `IAttachmentStore` (`StoreAsync`, `OpenReadAsync`, `DeleteAsync`) com `tenantId` em todas as operações
- [ ] 2.2 Implementação `DatabaseAttachmentStore` com EF Core + `bytea`
- [ ] 2.3 Registrar no DI; manter `Storage:AttachmentsPath` apenas como fallback legado
- [ ] 2.4 Refactor `AssetAttachmentsController`: upload, download e delete usam o store

## Fase 3 — Compatibilidade e validação

- [ ] 3.1 Download legado: se `Path` for caminho de disco e o arquivo não existir → **410 Gone**
- [ ] 3.2 Testes de integração: upload → download → **restart/deploy** → download ainda funciona
- [ ] 3.3 Teste de isolamento: tenant A não lê/exclui anexo do tenant B
- [ ] 3.4 Reexecutar `AssetAttachmentsSecurityTests` (allowlist, magic bytes, 10 MB, nome, tenant)
- [ ] 3.5 Smoke em staging: upload, deploy, download, delete; confirmar persistência
- [ ] 3.6 `openspec validate store-attachments-persistently --strict`
