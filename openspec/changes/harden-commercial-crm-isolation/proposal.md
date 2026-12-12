# Hardening de isolamento do CRM comercial

Autor: Bruno Ferreira (assistente)
Data: 2026-12-12
Status: draft — aguarda aprovação do dono

## Motivação

O MVP do CRM (`add-commercial-crm-and-pilot-tracking`) colocou leads e pilotos no mesmo
`SchoolContext` e reutilizou as permissões `owner.read/write`. Funciona, mas deixa três riscos:

1. **LGPD incompleta**: leads são dados pessoais de prospects (nome, e-mail, WhatsApp) e hoje não
   são cobertos pelos endpoints `data-subject` nem por política de retenção explícita.
2. **Sem auditoria de mutação comercial**: troca de estágio e próxima ação não registram quem fez
   o quê. Com fundador solo é aceitável; com comercial contratado, não.
3. **Permissão ampla**: acessar o CRM hoje exige `owner.read`, que também abre KPIs financeiros de
   todas as escolas. Um futuro perfil comercial teria acesso além do necessário (least privilege).

A separação **física** (segundo serviço, segundo banco) não compensa antes do primeiro cliente:
dobro de deploy, segredos e auth0 no free tier. Este change propõe **separação lógica** agora e
deixa a porta aberta para separação física depois.

## Escopo

- Schema `crm` no Postgres (ou `DbContext` separado na mesma cadeia de migrations) para `Leads`,
  `PilotHealth` e `CommercialAudit`.
- Trilha de auditoria para criação, troca de estágio, próxima ação, primeiro valor e check-ins.
- Apagamento/anonimização de lead por e-mail, integrado ao fluxo LGPD, com retenção configurável.
- Permissões `crm.read` / `crm.write` separadas de `owner.read` / `owner.write`; Owner mantém ambas.
- Aviso de privacidade no formulário da landing (finalidade de contato comercial).

## Fora de escopo

- Segundo serviço no Render ou segundo banco de dados.
- Novo provedor de identidade ou troca de Auth0.
- Migração da planilha histórica de leads.
- Criação do perfil comercial em si (apenas a permissão que permitirá criá-lo depois).

## Critérios de aceitação

- `openspec validate harden-commercial-crm-isolation --strict` passa.
- Testes provam: lead apagado é anonimizado, mutação gera auditoria, papel sem `crm.read` recebe 403.
- Nenhuma tabela `Leads`/`PilotHealth` permanece no schema `public` após a migration.
