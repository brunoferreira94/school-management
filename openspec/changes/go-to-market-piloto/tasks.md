# Tasks — Go-to-market do piloto

## Fase 0 — Decisões

- [x] 0.1 Dono aprovou ICP (80–500 alunos, 1–3 unidades) e exclusões (< 80 e > 1.000)
- [x] 0.2 Dono aprovou copy da landing e campos do formulário (`design.md` §3/§4) — "Sim" em 11/12
- [x] 0.3 Dono aprovou a revisão em 11/12: indicador 8% do 1º ano (teto R$ 800), revendedor 10%
      líquido por 12 meses (teto R$ 100/mês), representante 15% + 5% só Enterprise, zero comissão
      no piloto. Região inicial: cidade do fundador (visitas presenciais), registrada na planilha.
      Cálculos em `docs/gtm/analise-comissoes.md`.

## Fase 1 — Landing e captura

- [x] 1.1 `landing-page.component.html` reescrito: headline de migração, subhead com offline e
      10 min, 3 cards de diferenciais concretos, CTA "Agendar diagnóstico" e "Ver planos"
- [x] 1.2 Formulário de diagnóstico (nome, escola, e-mail, WhatsApp, faixa de alunos) com
      validação e envio via `mailto:` pré-preenchido (sem backend neste change)
- [x] 1.3 Promessas não verificáveis removidas (sem contagem de clientes/depoimentos)
- [x] 1.4 Testes: Cypress `public-landing.cy.ts` **3/3** (copy,CTA,formulário) + `ng build` dev/prod
      + Karma **832/832**
- [x] 1.5 Publicado em produção: Vercel `main` sha `59c189c7` READY, alias
      `school-management-ui-three.vercel.app` com chunk `chunk-BFOIlALO.js` contendo a nova copy.
      **Bug crítico corrigido no caminho**: `AppComponent` redirecionava visitante anônimo de `/`
      para `/login` (contrariando `public-presence`); removido — a landing agora é realmente pública.

## Fase 2 — Prospecção

- [x] 2.1 Planilha de ICP com colunas, critérios de score, fontes e regra dos 3 primeiros pilotos
      (`docs/gtm/icp-prospeccao.md`)
- [x] 2.2 Roteiro de abordagem: 4 etapas consultivas, 3 perguntas de diagnóstico, demo offline,
      cadência de follow-up e objeções (`docs/runbooks/roteiro-abordagem.md`)
- [x] 2.3 One-pager com migração sem custo, offline e tabela híbrida real (`docs/gtm/material-apresentacao.md`)

## Fase 3 — Indicação

- [x] 3.1 Programa de indicação com percentuais revisados e aprovados (`docs/gtm/programa-indicacao.md`)
- [x] 3.2 Termos mínimos: pagamento após recebimento, zero comissão no piloto, clawback 90 dias,
      tetos e limites de 25%/10% da margem, sem exclusividade
- [x] 3.3 CTA "Seja parceiro. Indique uma escola." na landing, com mailto para
      `parceiros@schoolmanagement.com.br`; Cypress 3/3

## Fase 4 — Encantamento e operação

- [x] 4.1 Playbook completo (`docs/runbooks/playbook-vendas.md`) com método das 6 etapas e portas
- [x] 4.2 Checklist de onboarding (`docs/gtm/checklist-onboarding-piloto.md`): dia 0, Aha #1/#2/#3,
      TTV ≤ 10 min, check-ins dia 7/30
- [x] 4.3 Scorecard semanal (`docs/gtm/scorecard-funil.md`): leads → reuniões → demos → pilotos →
      contratos, rituais e guardrails
- [x] 4.4 `openspec validate go-to-market-piloto --strict` OK
