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

**Recomendação: A (Postgres `bytea`)** para o primeiro cliente. O volume é pequeno, o limite é
10 MB por arquivo e evita novo vendor/credencial antes do piloto. Se o volume crescer, migramos
para B com a mesma abstração `IAttachmentStore`.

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

Implementação `DatabaseAttachmentStore` usa uma tabela `AssetAttachmentContents`
(`AttachmentId` PK/FK, `TenantId`, `Content bytea`) no `SchoolContext`. O `tenantId` participa
de todas as queries — isolamento por construção.

### 3.2 Fluxos

- **Upload**: validações atuais → `StoreAsync` → inscription do `AssetAttachment` com
  `Path = "db://<id>"` (marcador, não caminho de disco) → `SaveChangesAsync`.
- **Download**: `OpenReadAsync(id, tenantId)` → `File(stream, contentType, sanitizedName)`.
  Se não houver conteúdo, `404` (não mais `File.Exists`).
- **Delete**: `DeleteAsync` + remoção dos metadados, ambos no mesmo fluxo.
- **List**: continua projetando só metadados — `bytea` nunca entra na query de listagem.

### 3.3 Compatibilidade

- Registros antigos com `Path` apontando para disco: o download tenta o legado primeiro e, se o
  arquivo não existir, responde `410 Gone` com mensagem clara (não `500`).
- Nenhuma mudança no contrato HTTP (`/api/v1/assets/{assetId}/attachments`).

## 4. Decisões abertas

1. Aprovar **Opção A (bytea)** ou escolher **B (Supabase Storage)**.
2. registro de `Storage:AttachmentsPath` antigo: manter como fallback legado ou remover de vez?
3. Política de retenção: os anexos seguem o ciclo de vida do `Asset` ou do tenant?

## 5. Sequência resumida

1. Decisão do storage → 2. entidade + migration → 3. `IAttachmentStore` + implementação →
4. refactor do controller (upload/download/delete) → 5. fallback legado → 6. testes →
7. deployment em staging com verificação **antes/depois de um deploy**.
