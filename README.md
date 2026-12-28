# Dashboard de Vendas no Excel: assinaturas Xbox Game Pass

Dashboard que transforma uma base de 295 assinaturas em indicadores e gráficos de vendas, com filtros por tipo de assinatura e por plano. Projeto do desafio da DIO.

**Arquivo:** [dashboard-vendas-xbox.xlsx](dashboard-vendas-xbox.xlsx)

> Projeto de estudo, sem vínculo com a Microsoft. Os dados são os fornecidos pelo curso.

![Dashboard com todos os dados](images/dashboard.png)

## O que os dados mostram

- **O plano Ultimate gera 70,6% do faturamento** (R$ 5.388 de R$ 7.633), com 98 dos 295 assinantes. Core e Standard têm quantidade parecida de assinantes, mas faturam bem menos.
- **A renovação automática depende do tipo de assinatura:** 84,5% nos planos anuais (60 de 71) e 20,1% nos mensais (28 de 139).
- **Os passes de temporada valem mais que as assinaturas:** R$ 6.820 em EA Play e Minecraft, contra R$ 2.935 em assinaturas, antes dos R$ 2.122 em cupons.
- **O faturamento é estável de março a novembro**, entre R$ 770 e R$ 832 por mês.

**Decisão que os números sugerem:** o plano mensal reúne quase metade dos assinantes e tem a menor renovação automática. É o primeiro lugar para testar uma ação de retenção.

## Perguntas de negócio

| Pergunta | Resposta |
|---|---:|
| Faturamento dos planos anuais com renovação automática | R$ 1.537 |
| Faturamento dos planos anuais sem renovação automática | R$ 217 |
| Vendas de EA Play Season Pass, antes do cupom | R$ 2.940 |
| Vendas de Minecraft Season Pass, antes do cupom | R$ 3.880 |

## Dados utilizados

A base foi fornecida no desafio (`base.xlsx`). Cada linha é uma assinatura, com início entre 01/01/2024 e 16/12/2024.

| Coluna | O que é |
|---|---|
| Subscriber ID, Name | Identificação do assinante |
| Plan | Core, Standard ou Ultimate |
| Start Date | Início da assinatura |
| Auto Renewal | Renovação automática: Yes ou No |
| Subscription Price | Preço da assinatura |
| Subscription Type | Monthly, Quarterly ou Annual |
| EA Play Season Pass e Price | Se comprou o passe e o valor |
| Minecraft Season Pass e Price | Se comprou o passe e o valor |
| Coupon Value | Desconto do cupom |
| Total Value | Assinatura + passes − cupom |

**Conferência feita:** não há campos vazios nem IDs repetidos, e o `Total Value` das 295 linhas bate com a soma dos itens menos o cupom.

**Cuidados na leitura:**
- O arquivo original vem com um filtro ativo em `EA Play Season Pass = Yes`, que esconde 197 linhas. O dashboard usa todas.
- Janeiro e fevereiro têm só 2 assinaturas cada, e dezembro vai até o dia 16. Esses meses não servem para falar em crescimento ou queda.
- O preço depende só do plano: uma assinatura anual custa o mesmo que uma mensal na base. O faturamento considera uma única cobrança por linha.

## Como usar

1. Abra a aba **Dashboard**.
2. Escolha o tipo de assinatura e o plano nas listas amarelas.
3. Os indicadores e os gráficos mudam na hora. A tabela de perguntas usa sempre a base inteira.

![Dashboard filtrado por planos anuais](images/dashboard-filtro-anual.png)

## Como reproduzir

1. **Base:** cole os dados numa aba e transforme em tabela (`Ctrl + T`) com o nome `Base`. Limpe os filtros.
2. **Filtros:** crie duas listas com validação de dados. O "Todos" vira `*`, que o `SOMASES` entende como qualquer texto.
3. **Indicadores:** na aba Cálculos, some a base conforme os filtros:

   ```excel
   =SOMASES(Base[Total Value];Base[Subscription Type];crit_tipo;Base[Plan];crit_plano)
   ```

4. **Quebras:** repita a fórmula com mais um critério para mês, plano, tipo e renovação. Use `CONT.SES` para contar assinantes.
5. **Gráficos:** crie um gráfico para cada quebra e posicione na aba Dashboard.
6. **Conferência:** compare a soma de cada quebra com o faturamento total. A aba Cálculos mostra "OK" quando não há diferença.

Para atualizar, acrescente linhas no fim da tabela `Base`. O gráfico mensal mostra 12 meses a partir da data mais antiga.

## Estrutura

| Aba | Conteúdo |
|---|---|
| Dashboard | Filtros, indicadores, gráficos e perguntas de negócio |
| Cálculos | Fórmulas que alimentam o dashboard e a conferência |
| Base | Dados do desafio, sem alteração nos valores |

A aba Dashboard está protegida, sem senha. Para editar, use **Revisão > Desproteger Planilha**.
