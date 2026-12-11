# Spec Delta — Capability `public-presence`

## ADDED Requirements

### Requirement: Landing comunica migração sem dor antes de recursos genéricos

A landing pública SHALL apresentar primeiro o benefício concreto de **trocar de sistema sem pagar
pela migração** e com implantação em minutos, em vez de promessas genéricas de IA/automação. Os
diferenciais exibidos SHALL ser afirmações verificáveis sobre o produto (migração assistida,
funcionamento offline, portal do responsável).

#### Scenario: Visitante anônimo entende o diferencial

- **GIVEN** um diretor de escola abre `/` sem sessão
- **WHEN** a landing é renderizada
- **THEN** o headline cita migração sem custo/dor e o subhead cita implantação rápida e offline
- **AND** não há contagem de clientes ou depoimentos não verificados

#### Scenario: CTA de diagnóstico captura lead qualificado

- **GIVEN** o visitante preenche nome, escola, e-mail, WhatsApp e faixa de alunos
- **WHEN** ele envia o formulário de diagnóstico
- **THEN** o sistema abre um e-mail pré-preenchido com os dados para a equipe comercial
- **AND** a confirmação não promete prazo de resposta maior do que a operação consegue cumprir

### Requirement: Presença pública mantém coerência com o catálogo

Os CTAs da landing e da página de preços SHALL apontar para os mesmos destinos reais
(`/cadastro` para escola nova, `/pricing` para comparação, diagnóstico para contato comercial),
sem atalhos que levem a fluxo inexistente.

#### Scenario: CTA secundário leva aos preços reais

- **GIVEN** um visitante clica em "Ver planos e preços" na landing
- **WHEN** a navegação ocorre
- **THEN** ele chega em `/pricing` com os planos do catálogo (não uma página estática divergente)
