# Tasks — CRM comercial e acompanhamento de pilotos

## Fase 0 — Decisões

- [x] 0.1 Dono aprovou CRM **interno** (recomendado), sem vendor externo
- [x] 0.2 Dono aprovou `POST /api/leads` público com rate limit simples (5/min por IP) e sem captcha
- [x] 0.3 Dono confirmou que só Owner move estágios e que a planilha histórica fica de fora do MVP

## Fase 1 — Modelo

- [x] 1.1 Entidades `Lead` e `PilotHealth` (`SchoolManagement.Domain`)
- [x] 1.2 Migration `AddCommercialCrm` com índices em Stage/Source/NextActionAt e PK em TenantId
- [x] 1.3 Repositórios `ILeadRepository` e `IPilotHealthRepository` (Owner vê todos; sem escopo de tenant escolar)
- [x] 1.4 Validações: e-mail, faixa de alunos, origem, estágio e próxima ação obrigatória ao sair de `novo`

## Fase 2 — API

- [x] 2.1 `POST /api/leads` público com rate limit `Leads` e score ICP automático por faixa/origem
- [x] 2.2 Endpoints Owner: `GET /funnel`, `GET /leads`, `PATCH /leads/{id}/stage`,
      `PATCH /leads/{id}/next-action`
- [x] 2.3 Endpoints de piloto: `GET /pilots`, `GET /pilots/alerts`, `GET /pilots/{id}/health`,
      `POST /first-value` (TTV), `POST /checkin` (dia 7/30)
- [x] 2.4 Políticas `owner.read/write` reaproveitadas; rota pública isolada de terms/revisão
- [x] 2.5 Nenhum dado de aluno trafega no CRM (campos limitados a contato comercial)

## Fase 3 — UI

- [x] 3.1 Tela `/owner-dashboard/funil` com contagem por estágio e detalhe do lead
- [x] 3.2 Tela `/owner-dashboard/escolas` com TTV, Aha e check-ins
- [x] 3.3 Cards no owner dashboard com links para as telas novas
- [x] 3.4 Landing salva o lead via API com fallback para `mailto:` e mensagem honesta

## Fase 4 — Verificação

- [x] 4.1 Testes de integração: lead público aparece no funil, transição exige data, check-in 7/30,
      isolamento de rotas — **3/3**
- [x] 4.2 Cypress: landing cria lead e confirma; Owner vê funil e saúde do piloto — **5/5**
- [x] 4.3 API **1247/0** (5 skips) · Karma **832/832** · `ng build` OK
- [x] 4.4 `openspec validate add-commercial-crm-and-pilot-tracking --strict` OK
