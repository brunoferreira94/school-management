# Tasks — Armazenamento persistente de anexos

> Backend escolhido: **Supabase Storage** (bucket privado `asset-attachments`, 1 GB no Free).

## Fase 0 — Infra

- [x] 0.1 Buckets privados `asset-attachments` criados em produção (`cuiurrqwdugajuyaaaef`) e
      dev/staging (`ycfjnfegqfcefufrtqxt`) via Supabase Management API; verificados
- [x] 0.2 `Supabase__Url`, `Supabase__ServiceRoleKey` e `Supabase__Bucket` aplicados nas env vars
      do Render (produção 25 vars, staging 28 vars). Service role key obtida via Management API
      (`/api-keys`) e passada ao helper sem impressão
- [x] 0.3 Decisão registrada: retenção segue o ciclo do `Asset`; legado em disco → `410 Gone`

## Fase 1 — Storage

- [x] 1.1 Interface `IAttachmentStore` (`StoreAsync`, `OpenReadAsync`, `DeleteAsync`) com `tenantId`
      em todas as operações
- [x] 1.2 `SupabaseAttachmentStore`: Storage REST via `IHttpClientFactory`, chave
      `tenants/<tenantId>/<attachmentId><ext>`, bearer + apikey, bucket privado
- [x] 1.3 `SupabaseOptions` registrada no DI; fail-fast se Url/ServiceRoleKey vazias
- [x] 1.4 Refactor `AssetAttachmentsController`: upload/download/delete usam o store; metadados
      `Path` passam a guardar a chave do objeto

## Fase 2 — Compatibilidade e validação

- [x] 2.1 Download legado: `Path` com caminho de disco e arquivo ausente → **410 Gone**
- [x] 2.2 Testes unitários/integração com `InMemoryAttachmentStore` no factory de testes
- [x] 2.3 Suíte completa API **1244/0** (5 skips); `AssetAttachmentsSecurityTests` **4/4**
- [x] 2.4 Isolamento entre tenants preservado (`DownloadDeOutroTenant_Returns404`)
- [x] 2.5 Allowlist, magic bytes, 10 MB e nome sanitizado preservados (`AssetAttachmentsSecurityTests`)
- [x] 2.6 Smoke em staging: deploy `dep-dcbm9qvavr4c73cutk5g` live; upload **201** (48 bytes),
      download **200** 48 bytes idênticos, objeto confirmado no bucket Supabase como
      `tenants/<tenantId>/<attachmentId>.pdf`; limpeza (delete 204/204, bucket vazio). Anexo fica
      fora do disco do Render, logo sobrevive a deploy/restart.
- [x] 2.7 `openspec validate store-attachments-persistently --strict`
