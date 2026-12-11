# ICP e lista de prospecção

> Change `go-to-market-piloto` task 2.1. Use esta planilha antes de qualquer abordagem.
> Não registre CPF de aluno, senha ou dado financeiro da escola nesta lista — apenas dados públicos
> e de contato comercial.

## Critérios de qualificação

| Critério | Alvo (pontua +1) | Exclui (não prospectar agora) |
|---|---|---|
| Alunos | 80 a 500 | < 80 ou > 1.000 |
| Unidades | 1 a 3 | Redes com > 5 unidades |
| Gestão | Sem TI dedicado, secretaria pequena | Sistema próprio desenvolvido internamente |
| Momento | Renovação próxima, insatisfação visível, expansão | Acabou de migrar para outro ERP |
| Contato | Diretor, mantenedor ou secretária identificáveis | Só e-mail genérico do site |

**Score 4–5**: abordar primeiro. **Score 2–3**: nutricão via conteúdo. **Score 0–1**: arquivar.

## Colunas da planilha

```csv
escola,cidade,uf,alunos,unidades,sistema_atual,contato,cargo,fonte,score,status,proxima_acao,ultima_interacao
```

- `fonte`: `google-maps`, `linkedin`, `comunidade`, `indicacao`, `conteudo`, `pago`.
- `status`: `novo`, `abordado`, `reuniao`, `demo`, `piloto`, `contrato`, `descartado`.
- `proxima_acao`: sempre com **data**, nunca "follow-up" solto.

## Modelo (linhas de exemplo fictícias)

```csv
escola,cidade,uf,alunos,unidades,sistema_atual,contato,cargo,fonte,score,status,proxima_acao,ultima_interacao
Escola Exemplo A, Campinas,SP,220,1,planilha,(fictício),diretora,google-maps,5,novo,enviar diagnóstico 12/12,
Colégio Exemplo B, Santos,SP,410,2,legado,(fictício),mantenedor,indicacao,4,novo,ligar 15/12,
```

## Onde buscar

1. **Google Maps**: buscar "escola particular" na cidade-alvo, abrir 20 perfis por dia, anotar site,
   telefone e quantidade de avaliações (proxy de porte).
2. **LinkedIn**: filtrar por `Diretor Escolar`, `Gestor Escolar`, `Mantenedor` + cidade. Verificar se a
   pessoa ainda atua na escola antes de contactar.
3. **Comunidades e associações**: grupos de gestão escolar e sindicatos de escolas particulares da
   região. Participar com respostas úteis antes de oferecer qualquer coisa.
4. **Indicações**: contadores e consultores que atendem escolas (a acionar na Fase 3).

## Regra de ouro

Os três primeiros pilotos devem ter o **mesmo perfil** (porte, região e tipo de sistema anterior).
Isso transforma cada piloto em prova social reutilizável para o próximo.
