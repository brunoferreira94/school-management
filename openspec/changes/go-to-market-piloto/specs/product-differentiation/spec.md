# Spec Delta — Capability `product-differentiation`

## ADDED Requirements

### Requirement: Primeiro valor é alcançável em minutos

O onboarding do piloto SHALL guiar a escola até um resultado perceptível em até **10 minutos**
(importação de alunos/turmas e primeiro relatório ou portal com dados reais), com checkpoints
explícitos de valor que possam ser observados pelo cliente e pelo time (Aha #1 boletim, Aha #2
portal do responsável, Aha #3 financeiro/inadimplência).

#### Scenario: Escola chega ao primeiro valor no piloto

- **GIVEN** uma escola recém-cadastrada com dados importados
- **WHEN** o administrador completa o wizard guiado
- **THEN** um boletim ou painel com dados reais está disponível em até 10 minutos
- **AND** o time consegue apontar qual checkpoint de valor foi atingido

### Requirement: Acompanhamento de sucesso é proativo

O time SHALL realizar check-ins de adoção nos dias **7 e 30** do piloto com um scorecard de uso,
antes de qualquer cobrança de renovação, para tratar objeções enquanto ainda há tempo de ajuste.

#### Scenario: Check-in do dia 7

- **GIVEN** um piloto ativo há 7 dias
- **WHEN** o time abre o scorecard de adoção
- **THEN** há campos para uso de notas, portal do responsável e financeiro
- **AND** um próximo passo com data é registrado
