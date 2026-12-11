# Design — Go-to-market do piloto

Data: 2026-11-11
Status: draft

## 1. ICP e personas

| Dimensão | Alvo | Exclusão inicial |
|---|---|---|
| Porte | 80–500 alunos, 1–3 unidades | < 80 (suporte pesado) e > 1.000 (ciclo longo) |
| Gestão | Sem TI dedicado, secretaria sobrecarregada | Redes com internally-built systems |
| Momento | Insatisfeita com sistema atual ou renovação próxima | Escolas recém-migradas para outro ERP |
| Comprador | Mantenedor/dono (orçamento), diretor (dor), secretária (usuário) | Compras públicas/licitações |

**Regra de ouro**: vender para escolas com o **mesmo perfil** gera prova social reutilizável. Os 3
primeiros pilotos devem ser o mais parecidos possível.

## 2. Canais (ordem de prioridade)

1. **Prospecção direta** — Google Maps para listar escolas da região + LinkedIn para achar
   diretor/mantenedor. Abordagem com diagnóstico (2 perguntas sobre dor), sem preço no primeiro contato.
2. **Comunidades e associações** — grupos de gestão escolar, sindicatos de escolas particulares,
   consultores de gestão. Objetivo: reunião de diagnóstico, não demo imediata.
3. **Parcerias de indicação** — contadores/consultorias/fornecedores que já atendem escolas.
   ~~8% / 15% / 20%~~ → **revisado após análise de unit economics**:
   indicador 8% do 1º ano (teto R$ 800), revendedor 10% líquido por 12 meses (teto R$ 100/mês),
   representante 15% no 1º ano + 5% depois, somente para Enterprise/redes. **Zero comissão
   durante o piloto.** Detalhes e cálculos em `docs/gtm/analise-comissoes.md`.
4. **Conteúdo/SEO** — páginas para intenção de compra: "quanto custa sistema escolar", "como
   reduzir inadimplência escolar", "tabela de preços". A `/pricing` já é a página de conversão.
5. **Pago controlado** — Google Search com palavras de intenção; otimizar por **reunião agendada**,
   não por clique.

**Timing**: janelas abril–junho e agosto–outubro. Evitar fevereiro–março (início letivo) e
dezembro (finais). Oferta-piloto fora de época quebra sazonalidade.

## 3. Copy da landing (posicionamento)

- **Headline (duas linhas)**: "Troque de sistema escolar sem dor." / "Sem pagar pela migração."
- **Subhead (linhas curtas)**: "Notas, financeiro e portal do responsável." · "Pronto em até 10 minutos." · "Funciona mesmo sem internet."
- **Diferenciais (3 cards)**: *Migração sem custo* (levamos alunos, turmas e notas / você confere antes de usar), *Funciona offline* (cadastro sem internet / sincroniza depois), *Portal do responsável* (boletos, notas e avisos no celular / menos fila na secretaria).
- **CTA primário**: "Agendar diagnóstico de 15 min" → formulário.
- **CTA secundário**: "Ver planos e preços" → `/pricing`.
- **Prova**: somente quando houver cliente real. Até lá, "Sem cartão. Sem taxa de setup. Migração inclusa" (afirmações verdadeiras).
- **Direção visual (refinada em 11/12)**: sem travessões, frases curtas uma por linha, fundo claro, azul `#007aff` como cor de ação com acentos verde/laranja nos cards, fonte do sistema e cantos arredondados. Tom amigável, com hierarquia e contraste que passem credibilidade.
## 4. Formulário de diagnóstico

Campos: nome, escola, e-mail, WhatsApp, número de alunos (select: 50–100 / 100–300 / 300–500 / 500+).
Envio: por enquanto `mailto:` pré-preenchido para vendas, sem backend. No Change seguinte, ligar a
um endpoint de lead com persistência. Copy pós-envio: "Recebemos seu diagnóstico. Respondemos em até
1 dia útil com 2 perguntas e um horário." (sem promessa não cumprível).

## 5. Roteiro consultivo e objeções

Etapas: **conexão** (contexto da escola) → **diagnóstico** (2–3 perguntas) → **educação** (mostrar
Aha #1/#2/#3) → **fechamento** (piloto com próxima data marcada).

| Objeção | Resposta curta |
|---|---|
| "Já tenho sistema" | "Ótimo — o que vocês mais gostariam que ele fizesse e não faz?" (diagnóstico, não confronto) |
| "É caro" |Anchor: valor por aluno do concorrente vs. faixa inclusa do Premium; migração grátis. |
| "Não tenho tempo para trocar" | Migração assistida + implantação em minutos; SEM impacto no calendário letivo. |
| "Preciso pensar" | "Claro. Qual horário na semana que vem eu te ligo com 2 números da sua escola?" |
| "Preciso levar ao dono" | Convidar o mantenedor para o diagnóstico desde a segunda reunião. |

## 6. Jornada de encantamento

| Momento | Ação | Evidência |
|---|---|---|
| 0–10 min | Setup wizard + importação guiada | TTV ≤ 10 min (já medido como < 1s na API) |
| Semana 1 | Boletim real com notas importadas | Aha #1 |
| Semana 1 | Portal do responsável com boleto visível | Aha #2 |
| Semana 2 | Financeiro com inadimplência visível | Aha #3 |
| Dia 7 / 30 | Check-in proativo com scorecard de adoção | Renovação antecipada |
| Contínuo | Demo "sem internet" na apresentação | Diferencial único |

## 7. Métricas

Funil: `leads → reuniões → demos → pilotos → contratos`. Guardrails: CAC por piloto ≤ 1 mensalidade;
TTV ≤ 10 min; 0 promessas não cumpridas. Primeira meta: **1 piloto → 3 casos com mesmo perfil**.

## 8. Decisões abertas

1. Aprovar ICP (80–500 alunos) e exclusões.
2. Aprovar copy da landing (§3) e campos do formulário (§4).
3. Aprovar comissões do programa de indicação (§2.3).
4. Região inicial para prospecção (sugerido: cidade do fundador, para visitas presenciais).

## 9. Sequência resumida

1. Decisões → 2. landing + formulário → 3. download de material de prospecção →
4. programa de indicação → 5. playbook + checklist de onboarding → 6. acompanhamento do funil.
