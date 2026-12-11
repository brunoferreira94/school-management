# Spec Delta — Capability `public-presence`

## ADDED Requirements

### Requirement: Lead do diagnóstico é persistido na plataforma

O formulário de diagnóstico da landing SHALL criar um lead na API com os dados informados, origem
`landing` e estágio inicial `novo`. Se a API não responder, a experiência SHALL cair para o
`mailto:` existente e informar honestamente que o envio não foi salvo na plataforma. Nenhum dado de
aluno SHALL ser coletado nesse formulário.

#### Scenario: Lead criado com sucesso

- **GIVEN** um visitante preenche nome, escola, e-mail, WhatsApp e faixa de alunos
- **WHEN** ele envia o formulário da landing
- **THEN** um `Lead` é criado com `Source=landing` e `Stage=novo`
- **AND** a confirmação não promete prazo maior do que a operação cumpre

#### Scenario: API indisponível usa fallback honesto

- **GIVEN** `POST /api/leads` falha ou expira
- **WHEN** o visitante envia o formulário
- **THEN** o e-mail pré-preenchido é aberto como antes
- **AND** a mensagem informa que não foi possível salvar na plataforma

### Requirement: Formulário público não expõe dados sensíveis

O formulário de diagnóstico SHALL coletar apenas dados comerciais da escola (contato, cidade e
faixa de alunos), nunca CPF de aluno, notas ou informações financeiras.

#### Scenario: Campos do formulário

- **GIVEN** a landing é renderizada para um visitante anônimo
- **WHEN** o formulário de diagnóstico é inspecionado
- **THEN** existem apenas os campos de contato comercial e faixa de alunos
- **AND** não há campo de CPF, nota ou dados bancários
