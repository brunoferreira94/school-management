# Spec Delta — Capability `security`

## ADDED Requirements

### Requirement: Conteúdo de anexo é isolado por tenant

Toda operação de leitura ou remoção de conteúdo de anexo SHALL ser executada com o `TenantId`
do usuário autenticado. Um tenant SHALL NOT conseguir baixar, listar ou excluir o conteúdo de
outro tenant, mesmo conhecendo o identificador do anexo.

#### Scenario: Download entre tenants é negado

- **GIVEN** um anexo pertencente ao tenant A
- **WHEN** um usuário autenticado como tenant B solicita o download desse anexo
- **THEN** a API responde `404`
- **E** nenhum byte do arquivo do tenant A é devolvido

#### Scenario: Exclusão entre tenants é negada

- **GIVEN** um anexo pertencente ao tenant A
- **WHEN** um usuário do tenant B solicita a exclusão
- **THEN** a API responde `404` e o anexo do tenant A permanece intacto

### Requirement: Validação de upload permanece na fronteira

As validações existentes SHALL ser executadas antes de qualquer gravação no storage durável:
allowlist de tipo MIME, verificação de magic bytes, tamanho máximo de 10 MB e sanitização do
nome do arquivo. A extensão gravada SHALL ser canônica, nunca a fornecida pelo cliente.

#### Scenario: Conteúdo falsificado é rejeitado antes da gravação

- **GIVEN** um arquivo com `Content-Type: image/png` mas assinatura de outro formato
- **WHEN** o upload é enviado
- **THEN** a API responde `400` e nenhum byte é gravado no storage
