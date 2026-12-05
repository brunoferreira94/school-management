# Spec Delta — Capability `application-layer`

## ADDED Requirements

### Requirement: Attachment content is stored durably

O conteúdo dos anexos SHALL ser persistido em object storage durável fora do filesystem da
instância (Supabase Storage), de modo que um upload **sobreviva a deploy e restart** do serviço.
Os metadados permanecem no banco, e a listagem de anexos SHALL NOT baixar o conteúdo dos arquivos.

#### Scenario: Upload sobrevive a um deploy

- **GIVEN** um anexo enviado por um tenant autenticado
- **WHEN** o serviço é deployado novamente e o download é solicitado
- **THEN** o conteúdo original é devolvido com status 200
- **E** o nome sanitizado e o `Content-Disposition: attachment` são preservados

#### Scenario: Listagem não baixa arquivos

- **GIVEN** um asset com vários anexos de até 10 MB
- **WHEN** `GET /api/v1/assets/{assetId}/attachments` é chamado
- **THEN** a resposta contém apenas metadados (id, nome, tipo, tamanho, data)
- **E** nenhum conteúdo é baixado do bucket

### Requirement: Anexos legados em disco falham de forma explícita

Registros cujo conteúdo ainda aponta para o filesystem efêmero e cujo arquivo não existe mais
SHALL responder `410 Gone`, nunca `500` ou um arquivo vazio.

#### Scenario: Anexo legado perdido

- **GIVEN** um `AssetAttachment` com `Path` apontando para disco, sem arquivo presente
- **WHEN** o download é solicitado
- **THEN** a API responde `410 Gone` com mensagem explicando que o arquivo não está mais disponível
