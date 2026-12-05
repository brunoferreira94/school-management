# Armazenamento persistente de anexos

Autor: Bruno Ferreira (assistente)
Data: 2026-12-05
Status: draft — aguarda decisão do dono (backend de storage) e aprovação

## Motivação

`AssetAttachmentsController` grava arquivos em disco local (`Storage:AttachmentsPath` ou
`App_Data/attachments`). No Render, o disco é **efêmero**: cada deploy reinicia a instância e
descarta os arquivos. Já fizemos dezenas de deploys neste ciclo — qualquer anexo enviado por um
cliente real desapareceria no próximo deploy.

A entidade `AssetAttachment` guarda apenas metadados (`Path`, `FileName`, `ContentType`, `Size`,
`TenantId`); o conteúdo vive fora do banco, no filesystem. É a última pendência técnica antes do
primeiro cliente (seção A do plano de pendências).

## Escopo

- Persistir o **conteúdo** dos anexos em storage durável, mantendo os metadados no banco.
- Upload, download e delete passam a usar a nova abstração de storage, com os mesmos controles
  atuais: allowlist de MIME, magic bytes, nome sanitizado, limite de 10 MB, gate de tenant e
  `Content-Disposition: attachment` no download.
- Migração/definição de política para anexos eventualmente gravados em disco (staging/produção).
- Nenhuma mudança na API pública de `/api/v1/assets/{assetId}/attachments`.

## Fora de escopo

- Aumentar o limite de 10 MB por arquivo.
- Novos formatos além da allowlist atual.
- Migração automática de arquivos já perdidos (não há como recuperá-los).
- Upgrade do Render para plano pago (decisão do dono: manter free tier).

## Critérios de aceitação

- Um anexo enviado sobrevive a um **deploy** e a um **restart** da instância.
- O download de tenant A nunca serve arquivo do tenant B (teste de isolamento).
- A suíte `AssetAttachmentsSecurityTests` continua verde, agora contra o storage persistente.
- `openspec validate store-attachments-persistently --strict` passa.
