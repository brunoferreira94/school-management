# Go-to-market do piloto — encontrar e encantar escolas

Autor: Bruno Ferreira (assistente)
Data: 2026-11-11
Status: draft — aguarda aprovação do dono (ICP, canais, copy da landing e modelo de indicação)

## Motivação

O produto está tecnicamente pronto para o primeiro cliente (pricing híbrido, cobrança real,
gating ético, anexos persistentes, webhook ativo), mas **não há estratégia de aquisição**. A landing
atual fala em "IA, automação e insights em tempo real" — mensagem genérica, igual à de dezenas de
concorrentes — e não comunica o que realmente nos difere: **migração gratuita, implantação rápida e
sincronização offline**.

Pesquisa de mercado (12/2026): venda para escolas é consultiva (conexão → diagnóstico → educação →
fechamento), ciclo de 6–9 meses, decisão envolve mantenedor/diretor/secretária, e **prova social do
mesmo perfil** é o principal destravador. Prospecção ativa fria converte ~7,5% (4.000 ligações →
298 contratos em case do setor). Sazonalidade é real: evitar fevereiro–março e dezembro.

## Escopo

- Definir ICP e personas, com critérios de exclusão (escolas low-cost e redes grandes no início).
- Priorizar canais: prospecção direta (Maps/LinkedIn), comunidades/associações, parcerias de
  indicação, conteúdo/SEO e pago com orçamento controlado.
- Reformar a landing com copy centrada em **migração sem dor**, oferta de **diagnóstico de 15 min**
  e diferenciais concretos (offline, portal do responsável, implantação rápida).
- Formulário de diagnóstico (nome, escola, e-mail, WhatsApp, nº de alunos).
- Programa de indicação (contadores, consultores, fornecedores) com comissão recorrente.
- Playbook de objeções e roteiro consultivo (4 etapas).
- Jornada de encantamento: TTV ≤ 10 min, Aha #1/#2/#3, check-ins dia 7/30.
- Funil e métricas: leads → reuniões → demos → pilotos → contratos; CAC e TTV como guardrails.

## Fora de escopo

- Contratação de equipe comercial (fundador solo por enquanto).
- Campanha paga em larga escala.
- CRM externo — registrar em planilha/documento versionado até o primeiro piloto.
- Promessas de SLA ou prova social sem evidência real.

## Critérios de aceitação

- Landing nova publicada em produção com headline de migração e CTA de diagnóstico.
- `openspec validate go-to-market-piloto --strict` passa.
- Nenhuma copy usa números de clientes, depoimentos ou prazos falsos.
