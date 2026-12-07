---
item_ids:
- gregtech:gt.blockmachines:3018
bindings:
- {type: "betterquesting", id: "RLJR8nFySzSaZLeCRsabDg=="}
navigation:
  title: Beam Stabilizer
  parent: ./large_hadron_collider.md
  icon: gregtech:gt.blockmachines:3018
  position: -8001
---
# Beam Stabilizer
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:3018" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:3018" showIcon="left" /> é um multibloco de Nível UV que armazena temporariamente feixes de partículas em buffer e os libera novamente a uma taxa personalizada. O Beam Stabilizer não exige energia nem manutenção para funcionar, e os feixes de partículas que passam por ele também não sofrem penalidades nem perdem energia ou foco. Apenas a taxa (rate) é reduzida para o valor definido na interface (GUI) do controlador, mas nada é perdido.

O Beam Stabilizer é totalmente opcional, mas pode auxiliar na [Beam Line](./beam_line.md) e/ou no [<ItemLink id="gregtech:gt.blockmachines:3013" showIcon="left" />](./large_hadron_collider.md). Experimente também o [<ItemLink id="gregtech:gt.blockmachines:3016" showIcon="left" />](./beam_mirror.md) e o [<ItemLink id="gregtech:gt.blockmachines:3017" showIcon="left" />](./beam_splitter.md) antes de processar receitas no [<ItemLink id="gregtech:gt.blockmachines:3015" showIcon="left" />](./beam_crafter.md).

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UV |
| Tamanho da Estrutura (CxLxA) | 11x7x7 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:3018" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings3:10" />

<RecipesFor id="gtnhlanth:casing.shielded_accelerator" handlerBlacklist="bq_quest" />

### Estrutura

O Beam Stabilizer não possui componentes escalonados por nível. O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

O Beam Stabilizer pode ser girado ou espelhado.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:3018" showIcon="left" /> | 1, Centro frontal, 3ª camada |
| <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> | 95 |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 15 |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 9 |
| <ItemLink id="gregtech:gt.blockmachines:10503" showIcon="left" /> | 1, Acima do controlador |
| <ItemLink id="gregtech:gt.blockmachines:10504" showIcon="left" /> | 1, Centro do lado oposto ao controlador |

### Compartilhamento de Paredes (Wallsharing)
Beam Stabilizers podem compartilhar paredes em cada um de seus lados para economizar revestimentos. No entanto, não é possível compartilhar a escotilha de entrada de feixe nem a escotilha de saída de feixe devido às restrições em suas localizações.

## Uso
O Beam Stabilizer armazena temporariamente feixes de partículas em buffer e os libera novamente a uma taxa personalizada. Ele não exige energia nem manutenção para funcionar e nunca desliga, a menos que seja desativado manualmente. Os feixes de partículas também não sofrem penalidades nem perdem energia ou foco ao passar pela máquina. Apenas a taxa é reduzida para o valor definido na interface (GUI) do controlador, mas nada é perdido.  
Por exemplo, se um feixe de elétrons com taxa de 100 entrar em um Beam Stabilizer com taxa de feixe alvo de 40, a máquina primeiro emitirá dois feixes com taxa de 40 e depois um feixe com taxa de 20.

O buffer tem capacidade máxima de 100k partículas e ignora quaisquer feixes de partículas que não tenham o mesmo tipo de partícula, energia ou foco. A única estatística que pode ser diferente é a taxa do feixe de entrada, o que significa que o Beam Stabilizer pode usar o [<ItemLink id="gregtech:gt.blockmachines:3017" showIcon="left" />](./beam_splitter.md) para filtrar feixes de partículas antes que entrem na máquina. Partículas não são adicionadas ao buffer nem removidas dele enquanto a máquina estiver desativada.

## Referências
- [Wiki do GTNH : Beam Stabilizer](https://wiki.gtnewhorizons.com/wiki/Beam_Stabilizer)