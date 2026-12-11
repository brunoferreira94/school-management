# Análise de comissões de parceria — saúde financeira

> Change `go-to-market-piloto` task 0.3. Data: 11/12/2026.
> Pergunta: 8% (indicação) / 15% (revendedor) / 20% (representante recorrente) são praticáveis?

## 1. Premissas

| Item | Valor | Fonte |
|---|---|---|
| Receita Premium | R$ 149 base + R$ 2,50/aluno extra (teto 500) + R$ 49/unidade extra (até 5) | catálogo aprovado |
| Receita Enterprise | R$ 499 base + R$ 2/aluno extra + R$ 99/unidade extra, mín. R$ 1.499 | catálogo aprovado |
| Piloto | R$ 399 a R$ 499/mês por 6 meses | contrato-piloto |
| Infra marginal por cliente | R$ 10/mês (Render/Supabase/domínio diluídos) | auditoria §6 (R$ 50–150 fixos) |
| Taxa de pagamento | 2% do ticket (boleto; PIX ~1%) | auditoria §6 (~1%, confirmar painel) |
| Suporte steady state | 1,5 h/mês × R$ 150/h = **R$ 225/mês** por cliente (cenário "totalmente carregado") | tempo do fundador |
| Comissão | calculada sobre **receita bruta** nos cenários abaixo | proposta original |

**Dois cenários de custo**: *cash* (fundador não se paga) e *carregado* (fundador cobrado a R$ 150/h).
O cenário carregado é o que importa para decidir se a empresa é sustentável.

## 2. Unit economics por perfil (mensal)

| Cliente | MRR normal | Piloto | Margem bruta cash | Margem carregada | 20% rec. | Carregada após 20% |
|---|---:|---:|---:|---:|---:|---:|
| 220 alunos / 1 un. | 324 | 399 | 308 | 83 | 65 | **18** |
| 300 / 1 | 524 | 499 | 504 | 279 | 105 | **174** |
| 300 / 2 | 573 | 499 | 552 | 327 | 115 | **212** |
| 500 / 3 | 1.122 | 499 | 1.090 | 865 | 224 | **640** |
| 800 / 2 (Enterprise) | 1.499 | 499 | 1.459 | 1.234 | 300 | **934** |

**Dois achados críticos:**

1. **O piloto de R$ 399 é MAIS CARO que a mensalidade normal de uma escola de 220 alunos (R$ 324).**
   Isso inverte a promessa de "preço-piloto". Com comissão de 20% e suporte carregado sobram
   **R$ 18/mês** nesse perfil. O preço do piloto precisa ser por faixa: R$ 299 para 50–150 alunos,
   R$ 399 para 150–300, R$ 499 para 300+.
2. **20% recorrente é pesado no ticket baixo.** Em 300 alunos, a comissão consome 105 de 279 de
   margem carregada (38%); em 220 alunos, consome 65 de 83 (78%).

## 3. Cenários de comissão (cliente de 300 alunos, MRR 524)

| Modelo | Custo mensal | Margem carregada restante | % da margem entregue | Sustentável? |
|---|---:|---:|---:|---|
| Sem parceiro | 0 | 279 | 0% | baseline |
| **8% primeiro ano** (R$ 503 uma vez, ~42/mês médio) | 42 | 237 | 15% | ✅ Sim |
| **15% recorrente** | 79 | 200 | 28% | ⚠️ Só com trabalho real do parceiro |
| **20% recorrente** | 105 | 174 | 38% | ❌ Pesado para SMB |
| 10% recorrente com teto R$ 100 | 52 | 226 | 19% | ✅ Sim |

No piloto a situação piora: R$ 499 com 20% + suporte carregado deixa **R$ 154/mês**; a R$ 399
deixa **R$ 76/mês**. Ou seja, pagar 20% recorrente **durante o piloto** é o pior cenário possível:
desconto commercial + comissão alta + onboarding caro ao mesmo tempo.

## 4. Por que 20% recorrente é estruturalmente caro

- O produto tem margem bruta ~96%, mas **margem carregada ~53%** (suporte é o custo real).
- 20% da receita = **~38% da margem carregada**. Metade do esforço do fundador passa a pagar a
  indicação, para sempre.
- Em 50 clientes, 20% recorrente = **R$ 5.240/mês** entregues a parceiros — o suficiente para
  contratar 1–2 SDRs ou um time de suporte. O parceiro que só indicou não entrega esse valor.
- Benchmark de mercado (Toth): 8% indicação, 15% revendedor, 20% representante — mas a Toth vende
  para redes e órgãos públicos com ticket maior e tem estrutura para absorver. **Copiar os percentuais
  sem copiar o ticket é o erro.**

## 5. Recomendação

| Papel | Proposta original | **Recomendado** | Condição |
|---|---|---|---|
| Indicador | 8% do 1º ano | **8% do 1º ano, limitado a R$ 800 por cliente** | pago após o 1º pagamento recebido; sem recorrência |
| Revendedor | 15% recorrente | **10% da receita líquida (após taxas), por 12 meses, teto R$ 100/mês** | 15% só se o parceiro fizer onboarding e suporte |
| Representante | 20% recorrente | **15% no 1º ano + 5% nos seguintes** (ou 10% por 24 meses) |somente para Enterprise/redes; Premium SMB fica em 10% |

**Guardrails obrigatórios:**

1. Comissão calculada sobre **receita efetivamente recebida, líquida de taxas de pagamento**.
2. **Zero comissão durante o piloto** (o piloto já é subsidiado; a comissão começa na conversão).
3. Clawback de 100% se o cliente cancelar ou ficar `past_due` antes de 90 dias.
4. Total pago a parceiros ≤ **25% da margem bruta no 1º ano** e ≤ **10% depois**.
5. Sem exclusividade e sem promessa de região protegida neste momento.
6. Revisar os percentuais após os 3 primeiros clientes, com dados reais de suporte por cliente.

## 6. Impacto esperado

Com 10 clientes de 300 alunos:
- 20% recorrente: R$ 1.048/mês entregues, margem carregada total R$ 1.740/mês.
- 10% com teto: R$ 520/mês entregues, margem carregada total R$ 2.270/mês.
- Diferença: **R$ 528/mês** (~R$ 6.336/ano) que pode virar suporte, marketing ou lucro.

**Veredito**: 8% de indicação é praticável. 15% e 20% recorrentes **não são sustentáveis no perfil
SMB sem contrapartida de trabalho**; devem ser reduzidos e limitados no tempo, com comissão zerada
durante o piloto.
