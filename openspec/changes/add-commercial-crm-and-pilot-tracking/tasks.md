# Tasks — CRM comercial e acompanhamento de pilotos

## Fase 0 — Decisões

- [ ] 0.1 Dono aprova CRM interno (recomendado) vs. integração externa
- [ ] 0.2 Dono aprova `POST /leads` público com rate limit simples e sem captcha
- [ ] 0.3 Dono confirma que só Owner move estágios e que a planilha histórica fica de fora do MVP

## Fase 1 — Modelo

- [ ] 1.1 Entidades `Lead` e `PilotHealth` com campos do `design.md` §2
- [ ] 1.2 Migration `AddCommercialCrm` (índices por `Stage`, `Source`, `NextActionAt`, `TenantId`)
- [ ] 1.3 Repositórios `ILeadRepository` e `IPilotHealthRepository` tenant-safe (Owner vê todos)
- [ ] 1.4 Validadores: e-mail, tamanho de notas, `NextActionAt` obrigatório ao sair de `novo`

## Fase 2 — API

- [ ] 2.1 `POST /api/leads` público com rate limit e normalização de `Source=landing`
- [ ] 2.2 Endpoints Owner de funil: contagem por estágio/fonte, listagem, troca de estágio e
      próxima ação
- [ ] 2.3 Endpoints de saúde do piloto: registrar primeiro valor/TTV, Aha #1/#2/#3 e check-ins
- [ ] 2.4 Políticas Owner reaproveitadas; nenhuma rota nova acessível por usuário de escola
- [ ] 2.5 Telemetria de eventos comerciais sem dados pessoais de alunos

## Fase 3 — UI

- [ ] 3.1 Tela `/owner/funil` com estágios, filtros e detalhe do lead
- [ ] 3.2 Tela `/owner/schools` com TTV, Aha, check-ins e próxima ação
- [ ] 3.3 Cards no owner dashboard (leads novos, pilotos sem Aha #1) com link para as telas
- [ ] 3.4 Landing: formulário salva via API com fallback para `mailto:` e mensagem honesta

## Fase 4 — Verificação

- [ ] 4.1 Testes unitários (score ICP, cálculo de TTV, transições de estágio, validações)
- [ ] 4.2 Testes de integração: lead público → Owner vê funil → move estágio; isolamento de rotas
- [ ] 4.3 Cypress: formulário da landing cria lead; Owner visualiza funil e saúde do piloto
- [ ] 4.4 `ng build` + suítes verdes; `openspec validate add-commercial-crm-and-pilot-tracking --strict`
