# Spec Delta — Capability `data-compliance`

## ADDED Requirements

### Requirement: Dados de leads prospect são apagáveis e têm retenção explícita

O sistema SHALL permitir o apagamento/anonimização dos dados pessoais de um lead (nome, e-mail,
WhatsApp e notas) por solicitação do titular ou pelo Owner, preservando apenas identificadores e
dados agregados necessários às métricas do funil. A retenção SHALL ser configurável e aplicada por
política a leads não convertidos.

#### Scenario: Apagamento anonimiza o lead

- **GIVEN** um lead com nome, e-mail, WhatsApp e notas preenchidos
- **WHEN** o apagamento é solicitado pelo titular autenticado ou pelo Owner
- **THEN** nome, e-mail, WhatsApp e notas são substituídos por valores anônimos
- **AND** `Id`, `Source`, `Stage` e datas permanecem para estatística agregada

#### Scenario: Retenção anonimiza leads antigos

- **GIVEN** um lead não convertido mais antigo que `Crm:LeadRetentionDays`
- **WHEN** a política de retenção é aplicada
- **THEN** seus dados pessoais são anonimizados
- **AND** a ação é registrada na auditoria comercial

### Requirement: Trilha de auditoria comercial não contém dados pessoais

A auditoria de mutações comerciais SHALL registrar apenas identificadores, ação, estágio anterior e
novo, ator e data. Nomes, e-mails, WhatsApp e conteúdo de notas SHALL NOT ser gravados na auditoria.

#### Scenario: Auditoria de troca de estágio

- **GIVEN** um lead com e-mail e WhatsApp cadastrados
- **WHEN** o Owner muda o estágio de `novo` para `reuniao`
- **THEN** a auditoria registra `LeadId`, ator, ação, `from=novo`, `to=reuniao` e data
- **AND** nenhum campo de contato aparece no registro
