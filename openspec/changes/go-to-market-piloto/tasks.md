# Tasks — Go-to-market do piloto

## Fase 0 — Decisões

- [ ] 0.1 Dono aprova ICP (80–500 alunos, 1–3 unidades) e exclusões (< 80 e > 1.000)
- [ ] 0.2 Dono aprova copy da landing e campos do formulário (`design.md` §3/§4)
- [ ] 0.3 Dono aprova comissões do programa de indicação e região inicial de prospecção

## Fase 1 — Landing e captura

- [ ] 1.1 Reescrever `landing-page.component.html`: headline de migração, subhead com offline e
      10 min, 3 cards de diferenciais concretos, CTA "Agendar diagnóstico" e "Ver planos"
- [ ] 1.2 Seção de formulário de diagnóstico (nome, escola, e-mail, WhatsApp, faixa de alunos)
      com validação e envio via `mailto:` pré-preenchido (sem backend neste change)
- [ ] 1.3 Remover promessas não verificáveis da landing (contagem de clientes/depoimentos)
- [ ] 1.4 Testes: Cypress da landing (copy, CTA, formulário) + `ng build` dev/prod
- [ ] 1.5 Publicar em produção e verificar bundle/alias

## Fase 2 — Prospecção

- [ ] 2.1 Planilha versionada de ICP com colunas: escola, cidade, alunos, sistema atual,
      contato, fonte, status no funil (sem dados pessoais sensíveis)
- [ ] 2.2 Roteiro de abordagem (2 perguntas de diagnóstico) para Maps/LinkedIn
- [ ] 2.3 Material de apresentação: 1 página com migração gratuita, offline e preço híbrido

## Fase 3 — Indicação

- [ ] 3.1 Documento do programa: 8% indicação / 15% revendedor / 20% representante recorrente
- [ ] 3.2 Termos mínimos (quando a comissão é devida, vigência, sem promise de exclusividade)
- [ ] 3.3 Página/CTA "Seja parceiro" na landing (link para e-mail, sem backend)

## Fase 4 — Encantamento e operação

- [ ] 4.1 Playbook de objeções (`design.md` §5) em `docs/runbooks/playbook-vendas.md`
- [ ] 4.2 Checklist de onboarding do piloto com TTV, Aha #1/#2/#3 e check-ins dia 7/30
- [ ] 4.3 Scorecard semanal do funil (leads → reuniões → demos → pilotos → contratos)
- [ ] 4.4 Validar `openspec validate go-to-market-piloto --strict`
