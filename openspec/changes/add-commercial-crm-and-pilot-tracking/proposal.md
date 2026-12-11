# CRM comercial e acompanhamento de pilotos

Autor: Bruno Ferreira (assistente)
Data: 2026-12-11
Status: draft — aguarda aprovação do dono (escopo de MVP e permissões)

## Motivação

A estratégia de go-to-market (`go-to-market-piloto`) está pronta, mas sua operação ainda é manual:
planilha de ICP, scorecard semanal, checklist de onboarding e formulário da landing por `mailto:`.
Ao mesmo tempo, o produto já tem uma base sólida que **não foi conectada ao funil comercial**:

- `owner-dashboard` já mostra KPIs de tenants ativos, receita, inadimplência e retenção;
- `SetupProgress` já registra etapas de ativação da escola;
- `GET /subscriptions/tenant/usage` já devolve alunos, staff e unidades do tenant;
- landing e pricing já coletam intenção, mas descartam o lead no e-mail.

Sem um CRM, o fundador não consegue responder: *quantos leads entraram, em que estágio estão, qual
escola não atingiu o primeiro valor, quem precisa de check-in no dia 7*. Isso é exatamente o que o
primeiro cliente e os próximos 3 exigem.

## Escopo

- **Lead**: cadastro com dados do diagnóstico da landing, origem, score de ICP, estágio do funil,
  responsável, próxima ação com data e notas.
- **Funil comercial**: visão do Owner com contagem por estágio
  (`novo → abordado → reunião → demo → piloto → contrato → descartado`).
- **Saúde do piloto**: TTV medido, Aha #1/#2/#3 com data, check-ins dia 7/30, próxima ação.
- **Integração da landing**: o formulário passa a gravar o lead na API (mantendo o e-mail como
  fallback se a API falhar).
- **Acesso restrito ao perfil Owner**, reaproveitando as políticas existentes.

## Fora de escopo

- Disparo de e-mails automáticos, sequências de nutrição ou integração com CRM externo.
- Previsão de churn com IA além dos indicadores já existentes (`subscription-retention`).
- Permissões para usuários de escola verem funil (apenas Owner).
- Migração da planilha histórica (pode ser importada depois via CSV).

## Critérios de aceitação

- Enviar o formulário da landing cria um `Lead` com `source=landing` e `stage=novo`.
- O Owner vê o funil com contagem por estágio e consegue mover um lead de estágio.
- O Owner vê a saúde do piloto com TTV, Aha #1/#2/#3 e check-ins registrados.
- Dados de alunos/CPF **nunca** entram no CRM.
- `openspec validate add-commercial-crm-and-pilot-tracking --strict` passa.
