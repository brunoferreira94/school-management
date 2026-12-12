# Tasks — Hardening de isolamento do CRM

## Fase 0 — Decisões

- [x] 0.1 Dono aprovou schema `crm` no mesmo banco (recomendado)
- [x] 0.2 Dono aprovou retenção de 365 dias para leads não convertidos
- [x] 0.3 Dono aprovou apagamento do titular por sessão autenticada

## Fase 1 — Dados

- [x] 1.1 Entidade `CommercialAudit` no domínio, mapeada para o schema `crm`
- [x] 1.2 `Lead`, `PilotHealth` e `CommercialAudit` com `ToTable(..., "crm")` no `SchoolContext`
- [x] 1.3 Migration `MoveCrmToSchema` usa `RenameTable` (ALTER TABLE SET SCHEMA) — **dados preservados**
- [x] 1.4 Repositório de auditoria com consulta por `LeadId` e lista recente (200)

## Fase 2 — Auditoria

- [x] 2.1 `created`, `stage_changed`, `next_action`, `first_value`, `checkin` e `erased` registrados
      antes do `SaveChanges` da mutação (mesma transação EfCore)
- [x] 2.2 Auditoria registra só `LeadId`/`TenantId`/ator/ação/de→para/data — sem PII
- [x] 2.3 Endpoint `GET /api/owner/crm/audit?leadId=...` com `crm.read,owner.read`

## Fase 3 — Permissões

- [x] 3.1 Permissões `crm.read`/`crm.write` no `BaselineSeeder` e em `PERMISSIONS` da UI
- [x] 3.2 Owner mantém `owner.*`; rotas CRM aceitam `crm.*` **ou** `owner.*` (política Any de permissões)
- [x] 3.3 `PlatformOnlyPermissions` inclui `crm.*` (fora do papel Director)
- [x] 3.4 Dashboard Owner permanece `owner.read` — perfil `crm.*` não vê KPIs financeiros

## Fase 4 — LGPD

- [x] 4.1 `EraseLeadByEmailAsync` anonimiza contato e notas, registra auditoria `erased`
- [x] 4.2 Endpoint Owner `POST /api/owner/leads/erase` e rota autenticada em `data-subject`
- [x] 4.3 Política `Crm:LeadRetentionDays` (365) aplicada pelo job diário de retenção existente
- [x] 4.4 Aviso de finalidade no formulário da landing

## Fase 5 — Verificação

- [x] 5.1 Testes: anonimização remove dados, auditoria sem PII, papel sem `crm.*` → 403 — integração **3/3**
- [x] 5.2 Migration em banco novo aplica schema `crm` (validado pelo bootstrap de migrations)
- [x] 5.3 API **1247/0** (5 skips) · Karma **832/832** · Cypress **5/5**
- [x] 5.4 `openspec validate harden-commercial-crm-isolation --strict` OK
