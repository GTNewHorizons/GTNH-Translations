---
item_ids:
- gregtech:gt.blockmachines:15545
bindings:
- {type: "betterquesting", id: "Ds_ok-hRS2ODJNs3LUP9kw=="}
navigation:
  title: Algae Farm
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:15545
  position: -2001
---

# Algae Farm

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15545" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:15545" showIcon="left" /> é um multibloco de Nível MV para cultivar diferentes tipos de algas. A Algae Farm não exige nenhuma entrada além de energia para funcionar e não produz poluição. O tipo e a quantidade de algas dependem do nível da escotilha de energia e podem ser impulsionados em mais um nível ao fornecer composto do GT++. As algas são usadas principalmente como matéria-prima renovável para a [<ItemLink id="gregtech:gt.blockmachines:998" showIcon="left" />](./exxonmobil_chemical_plant.md).

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | MV |
| Tamanho da Estrutura (CxLxA) | 10x3x6 |
| Energia | Regular |
| Overclocks | Único |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção

### Fabricação

<RecipesFor id="gregtech:gt.blockmachines:15545" handlerId="gt.recipe.assembler" />

<RecipesFor id="gregtech:gt.blockcasings12:15" />

<RecipesFor 
  id="gregtech:gt.blockframes:306" 
  handlerBlacklist="neicustomdiagram.diagramgroup.gregtech.materialtools, neicustomdiagram.diagramgroup.gregtech.materialparts" />

<RecipesFor id="gregtech:gt.blockcasings3:11" />

### Estrutura

A Algae Farm possui um componente escalonado por nível. O vidro determina o nível máximo da escotilha de energia. Vidro de nível UMV remove todas as restrições.

A Algae Farm não pode ser girada.

Barramentos/escotilhas podem substituir qualquer revestimento de alga em qualquer parte da estrutura.

Escotilhas de energia multi-amp e a laser não são suportadas e só pode haver UMA escotilha de energia regular.

A água é um custo único para preparar (prime) a máquina e é inserida na estrutura por meio de uma escotilha de reservatório ou escotilha de entrada.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15545" showIcon="left" /> | 1, Centro frontal, 3ª camada |
| <ItemImage id="bartworks:BW_TieredGlass" /><Color id="blue">Vidro</Color> Escalonado | 64 |
| <ItemLink id="gregtech:gt.blockcasings12:15" showIcon="left" /> | 20-25 |
| <ItemLink id="gregtech:gt.blockframes:306" showIcon="left" /> | 6 |
| <ItemLink id="gregtech:gt.blockcasings3:11" showIcon="left" /> | 5 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Apenas Escotilha regular permitida, nível limitado pelo vidro</Tooltip> | 1, Qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Escotilha de Manutenção | 1, Qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 0+, Qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilha de Entrada | 0+, Qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída | 1+, Qualquer revestimento |

### Compartilhamento de Paredes (Wallsharing)

As Algae Farms podem compartilhar paredes em cada um de seus lados para economizar revestimentos, vidros e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar uma escotilha de energia entre duas máquinas.

## Uso

A duração de cada iteração e o tipo/quantidade de algas produzidas dependem do nível da escotilha de energia, como visto na tabela a seguir. Muitas saídas não são garantidas e, em vez disso, têm 90% de chance de serem produzidas. Por exemplo, uma Algae Farm HV sempre produz 1 alga marrom e, em 90% das vezes, produz mais 4, totalizando 5 por iteração e uma média de 0,066 por segundo.

Observe o escalonamento aprimorado para LuV e superiores. A duração da receita é reduzida pela metade a cada nível em vez de ser reduzida em 10 segundos, o que aumenta drasticamente a média de algas produzidas. O último nível é atualmente impossível de obter, pois não existem escotilhas de energia fabricáveis acima de UXV.

Opcionalmente, forneça composto do GT++ por meio de um barramento de entrada para aumentar o nível da máquina em um. Por exemplo, uma Algae Farm MV poderia produzir algas marrons apesar de normalmente não conseguir, e a duração de sua receita seria reduzida de 80s para 70s. A quantidade de composto exigida por operação dobra a cada nível, até o máximo de 64.

A tabela abaixo mostra o tempo da receita, o composto necessário para o impulso e a média de algas produzidas por segundo em cada nível.

| Tensão | Tempo da Receita | Composto Necessário | <ItemImage id="miscutils:item.BasicAgrichemItem" /> Algas | <ItemImage id="miscutils:item.BasicAgrichemItem:1" /> Verde | <ItemImage id="miscutils:item.BasicAgrichemItem:2" /> Marrom | <ItemImage id="miscutils:item.BasicAgrichemItem:3" /> Marrom-Dourada | <ItemImage id="miscutils:item.BasicAgrichemItem:4" /> Vermelha |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ULV | 100.0s | 1 | 0.060 /s | 0.018 /s | - | - | - |
| LV | 90.0s | 1 | 0.111 /s | 0.082 /s | - | - | - |
| MV | 80.0s | 2 | 0.125 /s | 0.245 /s | - | - | - |
| HV | 70.0s | 4 | 0.143 /s | 0.337 /s | 0.066 /s | - | - |
| EV | 60.0s | 8 | 0.167 /s | 0.393 /s | 0.160 /s | 0.060 /s | - |
| IV | 50.0s | 16 | 0.200 /s | 0.472 /s | 0.272 /s | 0.112 /s | 0.072 /s |
| LuV | 25.6s | 32 | 0.391 /s | 1.078 /s | 0.648 /s | 0.453 /s | 0.539 /s |
| ZPM | 12.8s | 64 | 0.781 /s | 2.781 /s | 1.766 /s | 1.219 /s | 1.234 /s |
| UV | 6.40s | 64 | 1.563 /s | 7.438 /s | 4.938 /s | 3.375 /s | 2.938 /s |
| UHV | 3.20s | 64 | 3.125 /s | 19.88 /s | 13.63 /s | 9.250 /s | 7.125 /s |
| UEV | 1.60s | 64 | 6.250 /s | 52.25 /s | 36.63 /s | 24.75 /s | 17.38 /s |
| UIV | 0.80s | 64 | 12.50 /s | 134.5 /s | 95.75 /s | 64.50 /s | 42.25 /s |
| UMV | 0.40s | 64 | 25.00 /s | 339.0 /s | 244.0 /s | 164.0 /s | 102.0 /s |
| UXV | 0.20s | 64 | 50.00 /s | 838.0 /s | 608.0 /s | 408.0 /s | 244.0 /s |
| MAX | 0.10s | 64 | 100.0 /s | 2,036 /s | 1,486 /s | 996.0 /s | 578.0 /s |
| MAX+ | 0.05s | 64 | 200.0 /s | 4,872 /s | 3,572 /s | 2,392 /s | 1,356 /s |

As próprias algas são usadas principalmente na [<ItemLink id="gregtech:gt.blockmachines:998" showIcon="left" />](./exxonmobil_chemical_plant.md) como uma alternativa renovável para metano, ácido sulfúrico, etileno e amônia. A alga marrom também é usada para fazer cloreto de lítio para fundir lingotes de MAR-Ce-M200 e a alga vermelha é usada para fazer fragmentos de prismarinho.

## Referências

- [Wiki do GTNH: Algae Farm](https://wiki.gtnewhorizons.com/wiki/Algae_Farm)