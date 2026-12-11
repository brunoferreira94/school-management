# Spec Delta — Capability `owner-dashboard`

## ADDED Requirements

### Requirement: Visão de funil comercial para o Owner

O dashboard do Owner SHALL oferecer uma visão do funil comercial com contagem por estágio
(`novo, abordado, reuniao, demo, piloto, contrato, descartado`), filtros por origem e score, e
detalhe do lead com próxima ação datada. A movimentação de estágio SHALL exigir uma próxima ação
com data.

#### Scenario: Owner acompanha o funil

- **GIVEN** existem leads criados pela landing e por indicação
- **WHEN** o Owner abre `/owner/funil`
- **THEN** a contagem por estágio e por origem é exibida
- **AND** cada lead mostra score e próxima ação com data

#### Scenario: Estágio sem próxima ação é rejeitado

- **GIVEN** um lead no estágio `novo`
- **WHEN** o Owner tenta movê-lo para `reuniao` sem informar `NextActionAt`
- **THEN** a operação é rejeitada com erro de validação
- **AND** o estágio do lead permanece `novo`

### Requirement: Saúde do piloto é acompanhada pelo Owner

O sistema SHALL registrar para cada piloto o tempo até o primeiro valor (TTV), os marcos Aha #1
(boletim), Aha #2 (portal do responsável) e Aha #3 (financeiro), e os check-ins dos dias 7 e 30,
com próxima ação datada. A visão SHALL permitir ao Owner identificar pilotos que não atingiram o
primeiro valor.

#### Scenario: Piloto atinge o primeiro valor

- **GIVEN** um tenant em piloto com dados importados
- **WHEN** o primeiro boletim com dado real é registrado
- **THEN** `TtvMinutes` é calculado a partir de `StartedAtUtc`
- **AND** o marco Aha #1 aparece na visão de saúde do piloto

#### Scenario: Piloto sem Aha #1 gera alerta no dashboard

- **GIVEN** um piloto ativo há mais de 7 dias sem `Aha1AtUtc`
- **WHEN** o Owner abre o dashboard
- **THEN** um card de alerta exibe esse piloto com link para a saúde do piloto
- **AND** nenhum dado de aluno é incluído no alerta

#### Scenario: Check-in do dia 30 registrado

- **GIVEN** um piloto com check-in do dia 7 registrado
- **WHEN** o Owner registra o check-in do dia 30 com próxima ação
- **THEN** `Day30AtUtc` e `NextActionAt` são persistidos
- **AND** o registro aparece na linha do piloto
