# Design — Armazenamento persistente de anexos

Data: 2026-12-05
Status: draft (decisão do backend de storage pendente)

## 1. Situação atual

| Aspecto | Hoje |
|---|---|
| Conteúdo | `System.IO.File.Create` em `Storage:AttachmentsPath` (padrão `App_Data/attachments/<tenantId>/<guid><ext>`) |
| Metadados | tabela `AssetAttachments` (`Path` = caminho absoluto no disco) |
| Validações | allowlist MIME + magic bytes + nome sanitizado + 10 MB + tenant |
| Download | `File.OpenRead(path)` com `Content-Disposition: attachment` |
| Persistência | **nenhuma** — disco efêmero do Render |

## 2. Opções de storage

| Opção | Vantagens | Custos/riscos |
|---|---|---|
| **A. Postgres `bytea` (recomendada)** | Zero infra nova; já temos o banco; transacional com os metadados; funciona no free tier; backup do próprio Postgres cobre os arquivos | Blobs no banco (10 MB por arquivo); precisa tabela separada para não carregar bytes nas listagens; crescimento monitorado |
| **B. Supabase Storage** | Bucket S3-like, já somos clientes Supabase; free tier generoso | Exige service-role key no Render, bucket criado, política de acesso; mais uma dependência externa |
| **C. Disco persistente do Render** | Mudança mínima no código | **Inválido no free tier** — decisão do dono de manter free tier; plano pago aumentaria custo fixo |
| **D. S3/R2 externo** | Escala bem | Exige conta, credenciais e custo |

**Decisão do dono (05/12/2026): Opção B — Supabase Storage.** Motivo: o Supabase Free dá
**1 GB de storage separado** (o banco tem apenas 500 MB); guardar `bytea` no banco comería o
orçamento dos dados acadêmicos. Ambos os projetos Supabase estão ativos, sem custo adicional.

## 3. Desenho proposto

### 3.1 Abstração

```csharp
public interface IAttachmentStore
{
    Task StoreAsync(Guid attachmentId, Guid tenantId, Stream content, CancellationToken ct);
    Task<Stream> OpenReadAsync(Guid attachmentId, Guid tenantId, CancellationToken ct);
    Task DeleteAsync(Guid attachmentId, Guid tenantId, CancellationToken ct);
}
```

Implementação `SupabaseAttachmentStore`: usa o Storage REST do Supabase comHttpClient
(`Authorization: Bearer <service_role_key>` + `apikey`), bucket privado e chave de objeto
`tenants/<tenantId>/<attachmentId><ext>`. O `TenantId` faz parte da chave — isolamento por construção.
Configuração em `Supabase:Url`, `Supabase:ServiceRoleKey` e `Supabase:Bucket` (Render env vars).

### 3.2 Fluxos

- **Upload**: validações atuais → `StoreAsync` → gravação do `AssetAttachment` com
  `Path = "tenants/<tenantId>/<id><ext>"` (chave do objeto, não caminho de disco).
- **Download**: `OpenReadAsync(id, tenantId)` → `File(stream, contentType, sanitizedName)`.
- **Delete**: `DeleteAsync` + remoção dos metadados.
- **List**: continua projetando só metadados — nenhum conteúdo é baixado do Storage.

### 3.3 Compatibilidade

- Registros antigos com `Path` apontando para disco: o download tenta o legado primeiro e, se o
  arquivo não existir, responde `410 Gone` com mensagem clara (não `500`).
- Nenhuma mudança no contrato HTTP (`/api/v1/assets/{assetId}/attachments`).

## 4. Decisões

1. ~~Backend de storage~~ → **Supabase Storage (Opção B)**, decidido em 05/12.
2. Bucket privado `asset-attachments` em produção e dev/staging; service role key por ambiente.
3. Registros legados em disco: download retorna `410 Gone` quando o arquivo não existe mais.
4. Política de retenção: os anexos seguem o ciclo de vida do `Asset` (exclusão do asset remove anexos).

## 5. Sequência resumida

1. Criar buckets + service role key → 2. `IAttachmentStore` + `SupabaseAttachmentStore` →
3. refactor do controller → 4. fallback legado → 5. testes → 6. deploy em staging com verificação
**antes/depois de um deploy**.
