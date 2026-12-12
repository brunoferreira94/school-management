# Design — Hardening de isolamento do CRM

Data: 2026-12-12

## 1. Estado atual

| Item | Hoje | Risco |
|---|---|---|
| Tabelas | `Leads` e `PilotHealth` no schema `public` do `SchoolContext` | Mesmo backup/retention dos dados escolares |
| Permissões | `owner.read/write` nas rotas `/owner/funnel`, `/leads`, `/pilots` | CRM + KPIs financeiros na mesma chave |
| Auditoria | `UpdatedAt` apenas | Sem "quem" e sem "de/para" |
| LGPD | `DataSubjectRightsController` cobre contas/alunos/responsáveis | Lead de prospect fora do fluxo |
| Landing | Formulário sem aviso de finalidade | Transparência insuficiente (LGPD art. 9º) |

## 2. Separação lógica de dados

- `Lead`, `PilotHealth` e a nova `CommercialAudit` passam a mapear para o schema `crm`:
  `entity.ToTable("Leads", "crm")` etc.
- Migration `MoveCrmToSchema`:
  1. `CREATE SCHEMA IF NOT EXISTS crm;`
  2. cria as tabelas no schema novo com as mesmas colunas;
  3. copia linhas existentes (`INSERT INTO crm."Leads" SELECT ... FROM public."Leads"`);
  4. drop das tabelas antigas em `public`.
- O `SchoolContext` continua sendo o contexto (sem segundo DbContext por enquanto). O schema
  separado já permite backup, retenção e apagamento independentes sem novo serviço.

## 3. Auditoria comercial

`CommercialAudit` no schema `crm`: `Id`, `LeadId` (nullable), `TenantId` (nullable),
`ActorSubject`, `Action` (`created`, `stage_changed`, `next_action`, `first_value`, `checkin`),
`FromStage`, `ToStage`, `AtUtc`.

- Escrita no mesmo `SaveChanges` da mutação (transação única).
- Nunca registrar e-mail, WhatsApp ou conteúdo de notas na auditoria — só identificadores e ação.
- Owner pode consultar `GET /api/owner/crm/audit?leadId=...` (com `crm.read`).

## 4. Permissões

- Novas permissões no `BaselineSeeder`: `crm.read`, `crm.write`.
- Papel Owner recebe `crm.read`/`crm.write` **além** de `owner.read/write` (sem perda de acesso).
- Rotas do CRM passam a exigir `crm.read` (GET) e `crm.write` (PATCH/POST).
- O dashboard Owner existente continua em `owner.read` — um perfil comercial futuro não enxerga
  receita/inadimplência de todas as escolas.
- `PlatformOnlyPermissions` inclui `crm.*` para não vazar para o papel Director.

## 5. LGPD de leads

- `ILeadErasureService.EraseByEmailAsync(email)`: anonimiza `ContactName`, `Email`, `Whatsapp`,
  `Notes` e `SchoolName` (mantém `Id`, `Source`, `Stage` e datas para estatística agregada);
  registra `CommercialAudit` com ação `erased` sem dado pessoal.
- Endpoint Owner `POST /api/owner/leads/erase` com `{ email }`.
- Extensão do `DataSubjectRightsController`: rota autenticada `POST /api/privacy/data-subject/leads/erase`
  para o titular solicitar; resposta segue o prazo/canal já definido em `data-compliance`.
- Política de retenção configurável `Crm:LeadRetentionDays` (padrão 365) e job de anonização de
  leads sem conversão após o prazo — reaproveita a política de retenção existente.
- Landing: texto "Usamos seus dados apenas para entrar em contato e agendar o diagnóstico."
  próximo ao botão.

## 6. Decisões abertas

1. Schema `crm` no mesmo banco ou `DbContext` separado? Recomendado: **schema `crm` no mesmo banco**
   (backup único agora, separação física depois).
2. Retenção de lead não convertido: 365 dias? Recomendado: 365, configurável.
3. O apagamento do titular precisa de verificação por e-mail ou basta a sessão autenticada?
   Recomendado: sessão autenticada, como os demais fluxos `data-subject`.

## 7. Sequência resumida

1. Decisões → 2. migration de schema + entidade `CommercialAudit` → 3. serviço de auditoria →
4. permissões `crm.*` → 5. apagamento LGPD + aviso na landing → 6. testes → 7. deploy.

## 8. Evidência de deploy (12/12/2026)

- API produção `dep-dcek840n74is738mp9v0` e staging `dep-dcek872vcj2c73chfa40` **live**.
- `GET /api/v1/subscriptions/plans` em produção → **200**.
- Tabelas `crm.CommercialAudit`, `crm.Leads`, `crm.PilotHealth` presentes nos projetos Supabase de
  produção e staging; **nenhuma** permanece no schema `public` (dados preservados via SET SCHEMA).
- Política das rotas CRM aceita `crm.read` **ou** `owner.read` (Owner não perdeu acesso).

