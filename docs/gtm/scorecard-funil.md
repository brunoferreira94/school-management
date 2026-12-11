# Scorecard do funil comercial

> Change `go-to-market-piloto` task 4.3. Planilha semanal até existir CRM no produto.

## Colunas

```csv
semana,leads,reunioes,demos,pilotos,contratos,resposta_media_dias,ttv_medio_min,observacoes
```

## Cálculos

| Métrica | Fórmula | Meta inicial |
|---|---|---|
| Lead → reunião | reuniões / leads | ≥ 30% |
| Reunião → demo | demos / reuniões | ≥ 50% |
| Demo → piloto | pilotos / demos | ≥ 50% |
| Piloto → contrato | contratos / pilotos | ≥ 60% |
| TTV médio | medido no dia 0 do piloto | ≤ 10 min |
| Tempo de resposta | média de dias até o 1º contato | ≤ 1 dia útil |

Benchmark de mercado citado na pesquisa: prospecção fria com ~7,5% de conversão em ligações
(4.000 → 298 contratos). Nossa meta é maior porque atuamos com ICP estreito e indicação.

## Rituais

- **Segunda**: atualizar a planilha e revisar `proxima_acao` vencida na planilha de ICP.
- **Sexta**: 15 min para revisar objeções recorrentes e ajustar o playbook.
- Após o 3º cliente com o mesmo perfil: gerar o primeiro case (sem expor dados da escola sem
  autorização escrita).

## Guardrails

- Nenhum número de cliente ou depoimento entra na landing antes de existir autorização.
- CAC por piloto ≤ 1 mensalidade do plano híbrido.
- Se um lead ficar 14 dias sem próxima ação com data, mover para `descartado` ou reaquecer com valor.

## Evolução

Este scorecard é manual hoje. O próximo passo é um módulo de CRM/acompanhamento no produto —
planejado no change `add-commercial-crm-and-pilot-tracking`.
