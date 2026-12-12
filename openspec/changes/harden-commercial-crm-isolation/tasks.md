# Tasks — Hardening de isolamento do CRM

## Fase 0 — Decisões

- [ ] 0.1 Dono aprova schema `crm` no mesmo banco (recomendado) vs. DbContext separado
- [ ] 0.2 Dono aprova retenção de 365 dias para leads não convertidos
- [ ] 0.3 Dono aprova apagamento do titular por sessão autenticada (como os demais fluxos)

## Fase 1 — Dados

- [ ] 1.1 Entidade `CommercialAudit` no domínio, mapeada para o schema `crm`
- [ ] 1.2 `Lead`, `PilotHealth` e `CommercialAudit` com `ToTable(..., "crm")` no `SchoolContext`
- [ ] 1.3 Migration `MoveCrmToSchema`: cria schema, copia dados, remove tabelas de `public`
- [ ] 1.4 Repositório de auditoria com consulta por `LeadId`

## Fase 2 — Auditoria

- [ ] 2.1 Registrar `created`, `stage_changed`, `next_action`, `first_value`, `checkin` na mesma transação
- [ ] 2.2 Nenhum dado pessoal (e-mail/WhatsApp/notas) gravado na auditoria
- [ ] 2.3 Endpoint `GET /api/owner/crm/audit?leadId=...` com `crm.read`

## Fase 3 — Permissões

- [ ] 3.1 Permissões `crm.read`/`crm.write` no `BaselineSeeder` e em `PERMISSIONS` da UI
- [ ] 3.2 Papel Owner recebe `crm.*` mantendo `owner.*`
- [ ] 3.3 `PlatformOnlyPermissions` inclui `crm.*`
- [ ] 3.4 Rotas do CRM exigem `crm.read`/`crm.write`; dashboard Owner permanece `owner.read`

## Fase 4 — LGPD

- [ ] 4.1 `ILeadErasureService.EraseByEmailAsync` anonimiza campos pessoais e registra auditoria
- [ ] 4.2 Endpoint Owner `POST /api/owner/leads/erase` e rota autenticada em `data-subject`
- [ ] 4.3 Política `Crm:LeadRetentionDays` (padrão 365) e job de anonização por retenção
- [ ] 4.4 Aviso de finalidade no formulário da landing

## Fase 5 — Verificação

- [ ] 5.1 Testes: anonimização remove dados, auditoria não contém PII, papel sem `crm.read` → 403
- [ ] 5.2 Teste de migração em banco novo (tabelas apenas em `crm`, dados preservados)
- [ ] 5.3 Suítes API/Karma/Cypress verdes; `openspec validate harden-commercial-crm-isolation --strict`
