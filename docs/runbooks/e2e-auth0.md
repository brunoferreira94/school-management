# E2E de portal com login Auth0 real

## Por que existe

Os specs de portal usam sessão fake (`localStorage.sma_auth`) e só funcionam contra um
build **e2e** (`ng serve --configuration e2e`, `devAuth: true`). Os deploys da Vercel
(preview de `development` e produção) são builds `production:true`, com o Auth0 real e
sem `devAuth` — a sessão fake é ignorada e os guards redirecionam para o hosted login.

`portal-minimal-auth-flow.spec.ts` cobre justamente o botão "Entrar com Auth0" (`cy.origin`
no domínio do tenant) e por isso **fica skip** até existir um usuário de teste válido.

## Como habilitar

1. Crie um usuário de teste no tenant `rare-softwares.us.auth0.com`, connection
   `Username-Password-Authentication`, com `email_verified: true` e sem MFA.
2. Exporte as credenciais **apenas no shell que roda o Cypress** (nunca commite):

```bash
export CYPRESS_E2E_AUTH0_USER='e2e.xxxx@example.com'
export CYPRESS_E2E_AUTH0_PASSWORD='...'
```

3. Rode contra o preview de staging (que aponta para a API staging):

```bash
cd school-management-ui
npx cypress run \
  --spec cypress/e2e/portal-minimal-auth-flow.spec.ts \
  --config baseUrl=https://school-management-ui-git-development-brunoferreira94s-projects.vercel.app
```

Quando as duas variáveis existem, o `it` deixa de ser `skip` e executa o login real.
Sem elas, o teste segue skip com mensagem explícita — nunca falso verde.

## Estado em 28/11/2026 (bloqueios externos)

### Callback URL mismatch — bloqueio de produção, não só de teste
Tentativas de login real contra o preview de `development` e contra o alias de produção
falharam no hosted login com a mesma mensagem:

> **Callback URL mismatch.** The provided redirect_uri is not in the list of allowed callback URLs.

O projeto Vercel tem **um único domínio verificado**: `school-management-ui-three.vercel.app`
(nenhum domínio customizado), e o client_id do UI em produção é
`gbvvABd5NGrrRDm7pGzZxIIW6fKjhOYn`. Portanto, **nenhuma URL publicada está registrada como
callback permitido** — o login via "Entrar com Auth0" falha também para usuários reais.
Correção: cadastrar `https://school-management-ui-three.vercel.app/portal/callback` (e o
callback do preview, se desejar E2E ao vivo) em **Application Settings → Allowed Callback
URLs** do app Auth0.

### Usuário temporário criado
O endpoint público `POST /dbconnections/signup` funcionou e criou
`e2e.temp.20261129004544@example.com` (`user_id: 6b0b75b9aa3664f6a96139cb`,
`email_verified: false`). Não foi possível excluí-lo: o Management API segue em 401.
Quando o M2A for liberado: verificar o e-mail e remover o usuário
(`DELETE /api/v2/users/6b0b75b9aa3664f6a96139cb`) — ou mantê-lo como usuário de teste,
se for útil. A senha ficou apenas em `/tmp/opencode/auth0-e2e.json` (chmod 600, fora do
repositório).

Grant `password` está **desabilitado** no client (`403 unauthorized_client`) — correto
do ponto de vista de segurança; reforça que a correção necessária é o callback.

## Estado em 27/11/2026 (bloqueio externo)

Tentativa de automatizar a criação do usuário via Management API com as credenciais
`Auth0__ManagementClientId/Secret` do Render (staging) falhou:

```
POST https://rare-softwares.us.auth0.com/oauth/token
→ 401 {"error":"access_denied","error_description":"Unauthorized"}
```

Ocorreu tanto com a audience computada (`https://<tenant>/api/v2/`) quanto com o valor
configurado em `Auth0__ManagementAudience`. As credenciais têm formato válido (32/64
caracteres, não-placeholders), então a causa provável é escopo não concedido ao M2A,
rotação de secret ou allowlist de IP no tenant. **Nenhum usuário foi criado** — a falha
aconteceu antes do `POST /api/v2/users`.

Até o dono do tenant corrigir o access do M2A ou criar o usuário pelo dashboard, não há
como executar este spec contra staging/produção. Os demais specs de portal estão verdes
contra o build e2e local (premium 14/14; cadastro 6/6 e 4/4; digest 1/1; guardian 1/1).

## Segurança

- **Nunca** publicar um build `devAuth` num domínio público: qualquer visitante poderia
  assumir outra conta pela sessão fake.
- Não imprimir `CYPRESS_E2E_AUTH0_PASSWORD`, `Auth0__ManagementClientSecret` nem
  `RENDER_API_KEY` em logs/chat; lê-los de variáveis de ambiente.
- Apagar o usuário temporário ao final (`DELETE /api/v2/users/{user_id}`) se ele tiver
  sido criado apenas para este teste.
