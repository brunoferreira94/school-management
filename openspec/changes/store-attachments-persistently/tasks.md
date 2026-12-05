# Tasks — Armazenamento persistente de anexos

> Backend escolhido: **Supabase Storage** (bucket privado `asset-attachments`, 1 GB no Free).

## Fase 0 — Infra

- [x] 0.1 Buckets privados `asset-attachments` criados em produção (`cuiurrqwdugajuyaaaef`) e
      dev/staging (`ycfjnfegqfcefufrtqxt`) via Supabase Management API; verificados
- [ ] 0.2 Gerar service role key por projeto e adicionar `Supabase__Url`, `Supabase__ServiceRoleKey`
      e `Supabase__Bucket` nas env vars do Render (produção + staging), via helper sem imprimir valores
- [ ] 0.3 Decisão registrada: retenção segue o ciclo do `Asset`; legado em disco → `410 Gone`

## Fase 1 — Storage

- [ ] 1.1 Interface `IAttachmentStore` (`StoreAsync`, `OpenReadAsync`, `DeleteAsync`) com `tenantId`
      em todas as operações
- [ ] 1.2 `SupabaseAttachmentStore`: Storage REST via `IHttpClientFactory`, chave
      `tenants/<tenantId>/<attachmentId><ext>`, bearer + apikey, bucket privado
- [ ] 1.3 Registrar no DI; `SupabaseOptions` validada no startup (fail-fast se faltar config)
- [ ] 1.4 Refactor `AssetAttachmentsController`: upload/download/delete usam o store; metadados
      `Path` passam a guardar a chave do objeto

## Fase 2 — Compatibilidade e validação

- [ ] 2.1 Download legado: `Path` com caminho de disco e arquivo ausente → **410 Gone**
- [ ] 2.2 Testes unitários do store (upload/download/delete, chave por tenant, falha do Storage)
- [ ] 2.3 Teste de integração: upload → download → **deploy** → download ainda funciona
- [ ] 2.4 Teste de isolamento: tenant A não lê/exclui anexo do tenant B
- [ ] 2.5 Reexecutar `AssetAttachmentsSecurityTests` (allowlist, magic bytes, 10 MB, nome, tenant)
- [ ] 2.6 Smoke em staging: upload, deploy, download, delete; confirmar persistência no bucket
- [ ] 2.7 `openspec validate store-attachments-persistently --strict`
