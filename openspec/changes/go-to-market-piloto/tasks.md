# Tasks — Go-to-market do piloto

## Fase 0 — Decisões

- [x] 0.1 Dono aprovou ICP (80–500 alunos, 1–3 unidades) e exclusões (< 80 e > 1.000)
- [x] 0.2 Dono aprovou copy da landing e campos do formulário (`design.md` §3/§4) — "Sim" em 11/12
- [ ] 0.3 ~~Aprovar comissões 8/15/20%~~ → **análise entregue** em `docs/gtm/analise-comissoes.md`:
      veredito = 8% praticável; 15%/20% recorrentes insustentáveis no SMB sem contrapartida.
      Dono precisa aprovar a revisão (8% teto R$800 / 10% líquido 12 meses teto R$100 / 15%+5%
      Enterprise) e a região inicial de prospecção.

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

- [ ] 3.1 Documento do programa: 8% indicação / 15% revendedor / 20% representante recorrente
- [ ] 3.2 Termos mínimos (quando a comissão é devida, vigência, sem promise de exclusividade)
- [ ] 3.3 Página/CTA "Seja parceiro" na landing (link para e-mail, sem backend)

## Fase 4 — Encantamento e operação

- [ ] 4.1 Playbook de objeções (`design.md` §5) em `docs/runbooks/playbook-vendas.md`
- [ ] 4.2 Checklist de onboarding do piloto com TTV, Aha #1/#2/#3 e check-ins dia 7/30
- [ ] 4.3 Scorecard semanal do funil (leads → reuniões → demos → pilotos → contratos)
- [ ] 4.4 Validar `openspec validate go-to-market-piloto --strict`
