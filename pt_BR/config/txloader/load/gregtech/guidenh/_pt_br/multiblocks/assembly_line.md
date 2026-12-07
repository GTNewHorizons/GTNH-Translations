---
item_ids:
- gregtech:gt.blockmachines:1170
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAFhA=="}
navigation:
  title: Assembly Line
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:1170
  position: -5001
---

# Assembly Line

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:1170" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" /> (assline ou AL) é um multibloco de Nível IV para fabricar componentes de Nível LuV+.

A máquina é construída como uma série de fatias e as entradas devem ser inseridas na ordem exata em que aparecem no NEI.

As receitas também NÃO são implícitas e devem ser compartilhadas explicitamente com a AL por meio de <ItemLink id="gregtech:gt.metaitem.01:32708" showIcon="left" />. Isso é diferente de qualquer multibloco que o jogador tenha encontrado até este ponto e exige técnicas mais avançadas para automação. Para receitas normais de montadora (assembler), veja o [<ItemLink id="gregtech:gt.blockmachines:32018" showIcon="left" />](./precise_auto_assembler_mt_3662.md) ou o [<ItemLink id="gregtech:gt.blockmachines:876" showIcon="left" />](./large_scale_auto_assembler_v101.md).

A AL é geralmente substituída pela [<ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" />](./advanced_assembly_line.md) por seu processamento paralelo e suporte a escotilhas de energia multi-amp e a laser, mas a capacidade de pular níveis (tier skipping) da AL impede que a AAL a substitua completamente, já que a AAL não consegue fazer tier skipping.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | IV |
| Tamanho da Estrutura (CxLxA) | 3x5-16x4 |
| Energia | Regular |
| Overclocks | Imperfeitos |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção

### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:1170" handlerBlacklist="gt.recipe.scanner" />

<RecipesFor id="gregtech:gt.blockcasings3:10" />

<RecipesFor id="gregtech:gt.blockcasings2" handlerBlacklist="codechicken.nei.recipe.ShapelessRecipeHandler" />

<RecipesFor id="gregtech:gt.blockcasings2:5" />

<RecipesFor id="gregtech:gt.blockcasings2:9" />

### Estrutura

A AL é construída como uma série de fatias com um barramento de entrada no centro inferior de cada uma para conter uma única entrada exclusiva. O número total de fatias necessárias depende, portanto, do número total de entradas na receita. Por exemplo, o motor LuV tem cinco entradas sólidas e, portanto, precisa de cinco fatias para ser fabricado. A ordem em que os ingredientes são inseridos é a mesma ordem em que aparecem no NEI.

A AL pode ser girada e espelhada, e a primeira fatia é onde o controlador fica.

O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

Escotilhas de energia multi-amp e a laser não são suportadas, mas pode haver múltiplas escotilhas de energia regulares para overclocking. A AL só pode pular níveis (tier skip) UMA vez (ou seja, escotilhas de energia IV podem rodar receitas de até LuV).

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro e o subcanal "length" para especificar o número de fatias $$(\text{Fatias} = \text{Comprimento} + 4)$$.

Os barramentos de entrada podem ser de qualquer nível, mas recomenda-se usar <ItemLink id="gregtech:gt.blockmachines:70" showIcon="left" /> porque sua capacidade limitada (1 espaço) é muito útil para a automação.

<ItemLink id="gregtech:gt.blockmachines:2711" showIcon="left" /> configurados para puxada automática (auto-pull) e barramentos de entrada vinculados <Color id="red">**NÃO**</Color> funcionam se tornarem visível mais de um tipo de item por fatia.

No comprimento máximo, o barramento de saída deve substituir um revestimento sólido de máquina de aço na 1ª camada da última fatia, em vez de substituir o barramento de entrada final.

Apenas quatro escotilhas de entrada são necessárias porque nenhuma receita usa mais de quatro fluidos, e escotilhas de entrada quádruplas <ItemImage id="gregtech:gt.blockmachines:200" noTooltip /> <Color id="red">**NÃO**</Color> funcionam, mas pode haver espaços entre as escotilhas de entrada se necessário.

#### Estrutura Base (Requisitos mínimos)
| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" /> | Primeira fatia, 3ª camada |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 10, Ambos os lados da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 8, Ambos os lados da 3ª camada |
| <ItemLink id="gregtech:gt.blockcasings2" showIcon="left" /> | 0-12, Ambos os lados da 1ª camada e centro da 4ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:5" showIcon="left" /> | 5, Centro da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:9" showIcon="left" /> | 5, Centro da 3ª camada |
| <ItemImage id="gregtech:gt.blockmachines:145" noTooltip />Escotilha de Acesso a Dados | 1, Qualquer um dos lados da 3ª camada, mas <Color id="red">**NÃO**</Color> na primeira fatia |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Apenas Escotilhas Regulares permitidas</Tooltip> | 1+, Qualquer Revestimento da 4ª camada |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Escotilha de Manutenção | 1+, Qualquer Revestimento lateral da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 5, Centro da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilha de Entrada | 0+, Qualquer Revestimento lateral da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída | 1, Revestimentos laterais da 1ª camada da última fatia |

#### Cada Fatia Adicional

<GameScene interactive={true} wrap="square" align="right" width="170" height="130">
  <Block id="gregtech:gt.blockmachines:71" />
  <Block id="gregtech:gt.blockcasings2" x="-1"/>
  <Block id="gregtech:gt.blockcasings2" x="1"/>
  <Block id="gregtech:gt.blockcasings2:5" y="1" />
  <Block id="gregtech:gt.blockglass1:10" y="1" x="-1" />
  <Block id="gregtech:gt.blockglass1:10" y="1" x="1" />
  <Block id="gregtech:gt.blockcasings2:9" y="2" />
  <Block id="gregtech:gt.blockcasings3:10" y="2" x="-1" />
  <Block id="gregtech:gt.blockcasings3:10" y="2" x="1" />
  <Block id="gregtech:gt.blockcasings2" y="3"/>
</GameScene>

Cada fatia adicional (1 de comprimento) requer estes blocos:

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 2, Ambos os lados da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 2, Ambos os lados da 3ª camada |
| <ItemLink id="gregtech:gt.blockcasings2" showIcon="left" /> | 0-3, Ambos os lados da 1ª camada e centro da 4ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:5" showIcon="left" /> | 1, Centro da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:9" showIcon="left" /> | 1, Centro da 3ª camada |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Apenas Escotilhas Regulares permitidas</Tooltip> | 0+, Qualquer Revestimento da 4ª camada |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 1, Centro da 1ª camada |

Observe que o <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída deve ser movido para a última fatia ao estender as fatias da AL.

### Compartilhamento de Paredes (Wallsharing)

ALs podem compartilhar paredes em cada um de seus lados para economizar revestimentos, vidro e barramentos/escotilhas. Isso inclui quaisquer escotilhas de entrada, escotilhas de manutenção, escotilhas de acesso a dados e barramentos de saída. Compartilhar uma escotilha de acesso a dados é particularmente valioso para economizar TPS e reduzir a quantidade de bastões de dados (data sticks) necessários.

## Uso

### Escaneando Receitas

Simplesmente inserir as entradas de uma receita na AL (e na ordem correta) não é o suficiente para que a máquina comece a processar. As receitas devem ser compartilhadas explicitamente com a AL por meio de <ItemLink id="gregtech:gt.metaitem.01:32708" showIcon="left" /> escaneados com as informações necessárias em um escâner de bloco único.

Para escanear a receita de um <ItemLink id="gregtech:gt.metaitem.01:32606" showIcon="left" />, por exemplo, insira um motor IV e um bastão de dados em um escâner, como visto na receita abaixo. A saída é um bastão de dados específico para motores LuV e vai na Escotilha de Acesso a Dados da AL. O motor IV é consumido no processo. Todas as receitas de bastões de dados e os itens a serem escaneados para obtê-las são visíveis pelo NEI. Observe que as receitas podem mudar com atualizações do GTNH e exigiriam que o jogador atualizasse seus bastões de dados.

<Recipe id="gregtech:gt.metaitem.01:32606" handlerId="gt.recipe.scanner" /> 

Mais adiante no jogo, o escâner é substituído pela [<ItemLink id="gregtech:gt.blockmachines:15331" showIcon="left" />](./research_station.md) e pelo [<ItemLink id="gregtech:gt.blockmachines:15311" showIcon="left" />](./quantum_computer.md). Esses dois multiblocos trabalham juntos para desbloquear as receitas de alguns dos itens mais avançados do GTNH.

### Escotilhas de Acesso a Dados
Existem quatro tipos de escotilhas de acesso a dados, listados abaixo. Só pode haver uma por AL, mas elas podem ser compartilhadas em paredes com segurança entre máquinas.

- <ItemLink id="gregtech:gt.blockmachines:145" showIcon="left" /> - Comporta até quatro bastões de dados
- <ItemLink id="gregtech:gt.blockmachines:146" showIcon="left" /> - Comporta até dezesseis bastões de dados
- <ItemLink id="gregtech:gt.blockmachines:147" showIcon="left" /> - Comporta até dezesseis bastões de dados e permite entrada/saída de bastões de dados.
- <ItemLink id="gregtech:gt.blockmachines:15442" showIcon="left" /> - Lê qualquer quantidade de bastões de dados a partir de um [<ItemLink id="gregtech:gt.blockmachines:15313" showIcon="left" />](./data_bank.md).

### Solução de Problemas

1. **No Valid Recipe Found.** Existem vários motivos para esse erro, como itens faltando, fluidos faltando, ingredientes na ordem errada, mais de um barramento de saída, etc. Verifique se todos os itens estão no barramento/escotilha de entrada correto.
1. **No Data Sticks Found.** O controlador não consegue encontrar nenhum bastão de dados. Ou a escotilha de acesso a dados está vazia ou os bastões de dados não estão escaneados com uma receita. Segurar Shift mostra com qual item o bastão de dados está escaneado, de forma semelhante a um padrão do AE2.
1. **Recipes keep overlapping.** Você provavelmente esqueceu de inserir um cartão de bloqueio (blocking card) ou de ativar o modo de bloqueio em uma interface que armazena padrões.

## Referências

- [Wiki do GTNH: Assembly Line](https://wiki.gtnewhorizons.com/wiki/Assembly_Line)