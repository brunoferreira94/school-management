# Rollout de produção — modelo de preços híbrido (27/11/2026)

## Estado final

| Componente | Referência | Verificação |
|---|---|---|
| API (Render `school-management-api`, branch `main`) | merge `2e962e2`, deploy `dep-dc4vjq7f3r2c73cv0rk0` **live** | `GET /api/v1/subscriptions/plans` → Premium **149,00**, `includedStudents=150` |
| Gateway de pagamento | `Asaas__ApiBaseUrl=https://api.asaas.com/v3` + chave de produção | GET read-only ao Asaas → **200** (chave nunca exibida) |
| UI (Vercel `main`) | commit `4ecef1f`, deployment `dpl_9jwYvm7M6Z53jQQgjdD5sMs6sK1o` **READY/PROMOTED** | bundle `main-K5PB4J7C.js` contém `Simule o valor` e `feature_not_in_plan`, sem `Hero Title`/`Cta Start` |
| Cotação | `GET /api/v1/subscriptions/price-quote?plan=premium&cycle=Monthly&students=300&units=1` | `total=524`, `basePrice=149`, `studentSurcharge=375` |

## URLs corretas

- **API de produção (direta)**: `https://school-management-api-sik5.onrender.com`
- **UI de produção (aliases)**: `https://school-management-ui-three.vercel.app`,
  `https://school-management-ui-brunoferreira94s-projects.vercel.app`,
  `https://school-management-ui-git-main-brunoferreira94s-projects.vercel.app`
- URL de deployment avulso (ex.: `school-management-a6603y37o-...vercel.app`) **não é alias** —
  fica presa ao build daquele deploy. Usar sempre um alias para verificar produção.

## Armadilhas deste rollout

1. **RESOLVIDO — `vercel.json` por branch**: o merge `development → main` sobrescrevia o
   roteamento (`api-sik5` ↔ `api-dev`). Substituído por **`vercel.ts`** com
   `deploymentEnv('API_UPSTREAM')` (`@vercel/config/v1`), variável configurada por ambiente no
   Vercel: `production → api-sik5`, `preview/development → api-dev`. Ambientes verificados em
   05/12: produção e alias produção com **0** séries `offline_sync_` em `/metrics` (backend de
   produção), preview com **12** séries (backend de staging). Deployments: preview
   `dpl_9J84BboJ7ABUjHhsrqKZjKDuNf9t`, produção `dpl_39nvpxs4upsqTWujhHxyr7Pwtns5`.
   **Nunca recriar `vercel.json`** — só um arquivo de config é permitido por projeto.
   Nota: um primeiro `vercel.ts` com `process.env['API_UPSTREAM']` falhou no schema do Vercel
   (`rewrites[0] missing required property destination`); a forma aceita é `routes.rewrite()` +
   `deploymentEnv()` do `@vercel/config`.
2. **Env var no Render com `autoDeploy=no` não dispara deploy**: trocar `Asaas__ApiBaseUrl`/
   `Asaas__ApiKey` exigiu `POST /v1/services/{id}/deploys` explícito.
3. **`PUT /env-vars` substitui o conjunto e `GET` pagina em 20**: usar
   `scripts/render-set-env-var.py` (GET `?limit=100` → merge → PUT), sem imprimir valores.
4. **Chave de produção**: lida de `/home/bruno/workspace/secrets.prod.env` (`ASAAS_API_KEY`)
   direto para variável de shell — nunca impressa, nunca versionada.

## Promoções posteriores (27/11, tarde)

- **Nudges de upgrade** (`add-plan-upgrade-nudges`): commit `ea5fef1` promovido para `main` via
  **cherry-pick** (evita o `vercel.json` de staging entrar em produção). Vercel production
  READY (`main`, sha `ea5fef16`), bundle `main-56ZR5I4Y.js` com "Mensalidades sem planilha".
- **Pricing no staging**: deploy `dep-dc534pmc6qcc73fi40p0` **live** (branch `development`).
  Verificado: catálogo Free 0 / Premium 149 / Enterprise 499 e `price-quote` 300 alunos → 524.
- **Gate offline**: o deploy zerou os contadores; nova base em
  `offline-sync-gate-base-2026-11-27-postpricing.json` (6 séries). A janela de ≥7 dias recomeça
  deste deploy.
- **`Entitlement:Enforce = true` em produção**: env var adicionada (21 → 22 vars), deploy
  `dep-dc53a9p7lnhs73afou10` **live**, verificado `Entitlement__Enforce = true` e API 200 com
  catálogo 149/499. O modal de upgrade (402 `subscription_expired`) já está em produção desde o
  rollout de preços. **Não foi feito smoke 402 em produção** (criaria tenant/cobrança real) — o
  comportamento 200/402/201 foi validado no staging em 27/11 07:xx. `FeatureGating:Enforce`
  continua `false` em produção.

## Decisões de enforcement (07/12/2026)

- **`FeatureGating:Enforce = true` no staging** (28 → 29 vars), deploy
  `dep-dcbmcrafngtc73e0vjb0` **live**. Smoke com tenant Free: leitura `GET /students` → **200**,
  escrita gateada `POST /billing-cadence/rules` → **403** com
  `{error: feature_not_in_plan, feature: financial_module, upgradeUrl: /pricing}`, escrita livre
  `POST /assets` → **201**. Produção segue sem a flag (default false).
- **`Entitlement:Enforce = true` em produção** desde 27/11 (deploy `dep-dc53a9p7lnhs73a5fts0`).
- **Bloco 5.5 promovido em produção**: `OfflineSync__Idempotency__RequireKey=true`,
  `OfflineSync__Revision__Enforce=true`,
  `OfflineSync__Revision__EnforcedPaths__0=PUT /api/grading-formulas/{id}` (25 → 28 vars), deploy
  `dep-dcbmdbrm8hqs73fac6rg` **live**, flags verificadas via GET e API 200. Smoke de escrita
  400/428/200 **não** executado em produção (não há usuário real); validado no staging.

## Pendências após o rollout

- ~~**3.2**: cadastrar URL/token do webhook no painel Asaas~~ → **concluído 27/11**: token aplicado
  em produção (deploy `dep-dc50emh7lnhs73a5fts0`) e webhook `c17af91e-…` corrigido via API para
  `/api/v1/subscriptions/webhooks/asaas`, preservando os 29 eventos e o authToken. A URL registrada
  originalmente (`/api/v1/webhook`) não existe na API; o arquivo local de segredos foi corrigido.
  Smoke sem cobrança: POST sem token → **401**, com token → **200** `processed:false`.
  Webhook reativado manualmente pelo dono e verificado via API: `enabled=true`,
  `interrupted=false`, 29 eventos, authToken presente.
- **3.4**: smoke de cobrança real (checkout → webhook → `Active` → reconciliação `ok`) —
  **não executado**, pois criaria cobrança real sem cliente piloto. Fazer no primeiro cliente.
- **Feature gating**: `FeatureGating:Enforce` segue `false` em produção; ativar só com decisão
  explícita. `Entitlement:Enforce` também segue `false` em produção (ativado só no staging).
