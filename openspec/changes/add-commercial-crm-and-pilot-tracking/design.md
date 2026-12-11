# Design — CRM comercial e acompanhamento de pilotos

Data: 2026-12-11
Status: draft

## 1. Inventário do que já existe

| Recurso | Onde | Reaproveitar? |
|---|---|---|
| Dashboard do Owner (KPIs, alertas, drill-down) | `owner-dashboard/spec.md`, `OwnerController`, `features/owner-dashboard/` | ✅ Base para o funil e a saúde |
| Checklist de ativação da escola | `SetupProgress` (`WelcomeCompleted`, `SeedApplied`, `FirstClassGroupCreated`, `ThreeTeachersInvited`, `FirstReportCardViewed`) | ✅ Aha #1 e #2 já têm sinal |
| Uso real do tenant | `GET /subscriptions/tenant/usage` (alunos, staff, unidades) | ✅ Para score e calibração de preço |
| Risco de retenção | `subscription-retention/spec.md`, `OwnerController` (`retention/health`) | ✅ Não duplicar |
| Formulário de diagnóstico | `landing-page.component.ts` com `mailto:` | ✅ Trocar envio por POST; manter fallback |
| Scorecard manual | `docs/gtm/scorecard-funil.md` | ✅ Define colunas e rituais a digitalizar |
| ICP e roteiro | `docs/gtm/icp-prospeccao.md`, `docs/runbooks/roteiro-abordagem.md` | ✅ Fonte do score e dos estágios |

**Não existe hoje**: entidade `Lead`, estágio de funil, próxima ação com data, notas comerciais,
registro de TTV/Aha/check-in por piloto e visão de funil para o fundador.

## 2. Modelo de dados

### Lead

| Campo | Tipo | Obs |
|---|---|---|
| `Id` | Guid | PK |
| `SchoolName` | string | obrigatório |
| `City` / `Uf` | string | opcional |
| `StudentsBand` | string | `50-100`, `100-300`, `300-500`, `500+` |
| `ContactName` | string | obrigatório |
| `Email` | string | obrigatório |
| `Whatsapp` | string | opcional |
| `Source` | string | `landing`, `google-maps`, `linkedin`, `comunidade`, `indicacao`, `pago` |
| `Score` | int | 0–5, calculado pelo ICP |
| `Stage` | enum | `novo, abordado, reuniao, demo, piloto, contrato, descartado` |
| `OwnerId` | Guid? | usuário Owner responsável |
| `NextActionAt` | DateTime? | **sempre com data** |
| `NextAction` | string? | descrição curta |
| `Notes` | string? | máx. 2000 |
| `TenantId` | Guid? | preenchido quando virar piloto |
| `CreatedAt` / `UpdatedAt` | DateTime | auditoria |

**Regra de privacidade**: nenhum CPF de aluno, senha ou dado financeiro da escola entra no Lead.

### PilotHealth

| Campo | Tipo | Obs |
|---|---|---|
| `TenantId` | Guid | PK, 1:1 com tenant |
| `StartedAtUtc` | DateTime | início do piloto |
| `FirstValueAtUtc` | DateTime? | para calcular TTV |
| `TtvMinutes` | int? | `FirstValueAt - StartedAt` |
| `Aha1AtUtc` / `Aha2AtUtc` / `Aha3AtUtc` | DateTime? | boletim / portal / financeiro |
| `Day7AtUtc` / `Day30AtUtc` | DateTime? | check-ins |
| `Day7Notes` / `Day30Notes` | string? | objeções e próximos passos |
| `NextActionAt` | DateTime? | próxima ação Commercial |

Quando o piloto virar `Free`/`Premium` ativo, o registro permanece para auditoria.

## 3. Endpoints (Owner)

| Método | Rota | Finalidade |
|---|---|---|
| POST | `/api/leads` | criar lead (público, originado da landing; rate-limited) |
| GET | `/api/owner/funnel` | contagem por estágio + total por fonte |
| GET | `/api/owner/leads` | lista filtrável por estágio/fonte/score |
| PATCH | `/api/owner/leads/{id}/stage` | mover estágio (com próxima ação obrigatória) |
| PATCH | `/api/owner/leads/{id}/next-action` | agendar próxima ação com data |
| GET | `/api/owner/pilots/{tenantId}/health` | TTV, Aha e check-ins |
| POST | `/api/owner/pilots/{tenantId}/checkin` | registrar dia 7/30 |
| POST | `/api/owner/pilots/{tenantId}/first-value` | registrar TTV e Aha #1 |

Todas as rotas `/owner/*` usam a política existente `Permission:owner.read/write`. `POST /leads`
é anônimo e valida tamanho/campos para evitar spam.

## 4. UI

- **`/owner/funil`**: colunas/estágios com contagem, filtros por fonte e score, clique abre detalhe do
  lead com notas e próxima ação.
- **`/owner/schools`**: tabela de pilotos com TTV, Aha #1/#2/#3, check-ins e próxima ação. Link para
  o detalhe do tenant já existente no owner dashboard.
- **Landing**: formulário passa a chamar `POST /leads`; se falhar, cai para o `mailto:` atual e
  mostra mensagem honesta ("Não conseguimos salvar agora. Abrimos seu e-mail.").
- **Owner dashboard**: adicionar 2 cards (leads novos, pilotos sem Aha #1) com link para as telas
  novas, sem alterar os KPIs existentes.

## 5. Decisões abertas

1. MVP com CRM **dentro do produto** ou integração externa (ex.: pipe simples via tabela)?
   Recomendado: dentro do produto, para não depender de vendor.
2. `POST /leads` público com rate limit e captcha? Recomendado: rate limit simples por IP; sem
   captcha no MVP (volume baixo).
3. Quem pode mover estágio? Recomendado: somente Owner (por enquanto).
4. Importar a planilha atual via CSV agora ou deixar para depois? Recomendado: deixar para depois.

## 6. Sequência resumida

1. Decisões → 2. entidades + migration → 3. repositório/serviços/endpoints → 4. telas Owner →
5. integração da landing → 6. testes (isolamento, validação, TTV) → 7. deploy e validação.
