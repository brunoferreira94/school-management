# Spec Delta — Capability `security`

## ADDED Requirements

### Requirement: Dados comerciais usam permissões dedicadas

As rotas de CRM e acompanhamento de pilotos SHALL exigir as permissões `crm.read` e `crm.write`,
distintas de `owner.read`/`owner.write`. O papel Owner SHALL manter ambas, mas um perfil comercial
futuro SHALL receber apenas `crm.*`, sem acesso aos KPIs financeiros do dashboard Owner.

#### Scenario: Perfil comercial não vê dashboard financeiro

- **GIVEN** um usuário com `crm.read` mas sem `owner.read`
- **WHEN** ele solicita `GET /api/owner/dashboard`
- **THEN** a API responde `403`
- **AND** `GET /api/owner/funnel` responde `200`

#### Scenario: Usuário de escola não acessa CRM

- **GIVEN** um diretor autenticado em um tenant escolar
- **WHEN** ele solicita qualquer rota `/api/owner/*` do CRM
- **THEN** a API responde `403`

### Requirement: Mutações comerciais são auditáveis

Toda criação de lead, troca de estágio, agendamento de próxima ação, registro de primeiro valor e
check-in SHALL gravar uma entrada de auditoria com ator, ação e data, na mesma transação da mutação.

#### Scenario: Troca de estágio gera auditoria atômica

- **GIVEN** um lead no estágio `novo`
- **WHEN** o Owner muda para `demo` com próxima ação datada
- **THEN** o lead e a entrada de auditoria são persistidos juntos
- **AND** a consulta de auditoria do lead retorna a entrada com ator e data

#### Scenario: Mutação rejeitada não gera auditoria

- **GIVEN** uma tentativa de trocar estágio sem próxima ação
- **WHEN** a validação falha
- **THEN** nenhuma entrada de auditoria é gravada
