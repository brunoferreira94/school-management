# Checklist de onboarding do piloto

> Change `go-to-market-piloto` task 4.2. Objetivo: primeiro valor em **até 10 minutos** e três
> momentos "aha" observáveis, com check-ins nos dias 7 e 30 antes de falar de renovação.

## Dia 0 (implantação)

| # | Passo | Evidência | Responsável |
|---|---|---|---|
| 1 | Criar tenant e aplicar trial de 14 dias | `GET /subscriptions/tenant` com `Status=Trial` | time |
| 2 | Importar alunos, responsáveis, turmas e notas | `SetupProgress.SeedApplied=true` + contagem de alunos > 0 | time + escola |
| 3 | Validar os dados com a secretaria | Confirmação por e-mail | escola |
| 4 | Abrir o primeiro boletim com dados reais | `SetupProgress.FirstReportCardViewed=true` | escola |
| 5 | Mostrar o portal do responsável com nota/boleto | Print ou resposta 200 do endpoint do portal | time |

**Aha #1**: boletim real gerado. **Aha #2**: responsável vê nota/boleto no celular.
**Aha #3**: painel financeiro com inadimplência visível (dia 1–2).

## Medição de TTV

Registrar `inicio` (primeiro acesso) e `primeiro_valor` (boletim ou portal com dado real). Meta:
**≤ 10 minutos**. O que já temos medido: latência de API < 1s; com navegação e renderização,
estimativa realista < 2s — ainda assim medir na mão no primeiro piloto.

## Check-in dia 7

- [ ] Alunos e turmas conferidos?
- [ ] Pelo menos uma nota/frequência lançada?
- [ ] Responsável acessou o portal?
- [ ] Financeiro/inadimplência aberto?
- [ ] Scorecard preenchido com uso real (não achismo).
- [ ] Próxima ação com data registrada.

## Check-in dia 30

- [ ] Uso semanal médio (secretaria e professores).
- [ ] Dúvidas recorrentes viraram melhoria ou doc?
- [ ] Plano definitivo apresentado com base nos dados reais de alunos/unidades.
- [ ] Decisão registrada: converter, ajustar ou encerrar.

## Regras

- Check-in é **ajuda**, não cobrança. Nunca condicionar suporte a pagamento.
- Se o cliente não atingiu o Aha #1 em 7 dias, o time age antes de falar de preço.
- Toda objeção vira linha no scorecard com dono e data.
