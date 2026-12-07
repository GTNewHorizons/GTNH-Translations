---
item_ids:
- gregtech:gt.blockmachines:3017
bindings:
- {type: "betterquesting", id: "RLJR8nFySzSaZLeCRsabDg=="}
navigation:
  title: Beam Splitter
  parent: ./large_hadron_collider.md
  icon: gregtech:gt.blockmachines:3017
  position: -8001
---
# Beam Splitter
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:3017" />
</GameScene>
O <ItemLink id="gregtech:gt.blockmachines:3017" showIcon="left" /> é um multibloco de Nível UV para filtrar e/ou dividir feixes de partículas.

O Beam Splitter suporta apenas uma escotilha de entrada de feixe e quatro escotilhas de saída de feixe filtradas, mas não exige energia nem manutenção para funcionar.

O Beam Splitter é totalmente opcional, mas pode auxiliar na [Beam Line](./beam_line.md) e/ou no [<ItemLink id="gregtech:gt.blockmachines:3013" showIcon="left" />](./large_hadron_collider.md). Experimente também o [<ItemLink id="gregtech:gt.blockmachines:3016" showIcon="left" />](./beam_mirror.md) e o [<ItemLink id="gregtech:gt.blockmachines:3018" showIcon="left" />](./beam_stabilizer.md) antes de processar receitas no [<ItemLink id="gregtech:gt.blockmachines:3015" showIcon="left" />](./beam_crafter.md).

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UV |
| Tamanho da Estrutura (CxLxA) | 9x9x3 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:3017" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings3:10" />

<RecipesFor id="gtnhlanth:casing.shielded_accelerator" handlerBlacklist="bq_quest" />

### Estrutura
O Beam Splitter não possui componentes escalonados por nível. O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

O Beam Splitter pode ser girado ou espelhado.

O Beam Splitter suporta apenas <ItemLink id="gregtech:gt.blockmachines:3014" showIcon="left" />.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:3017" showIcon="left" /> | 1, Centro inferior frontal |
| <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> | 42 |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 27, Borda e canto de ambas as extremidades da máquina |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 9 |
| <ItemLink id="gregtech:gt.blockmachines:10503" showIcon="left" /> | 1, Acima do controlador |
| <ItemLink id="gregtech:gt.blockmachines:3014" showIcon="left" /> | 4, No lado oposto ao controlador, cada vão tem 1 bloco |

### Compartilhamento de Paredes (Wallsharing)

Beam Splitters podem compartilhar paredes em cada um de seus lados para economizar revestimentos e vidro. No entanto, não é possível compartilhar a escotilha de entrada de feixe nem as escotilhas de saída de feixe filtradas devido às restrições em suas localizações.

## Uso

<GameScene wrap="square" align="right" width="300" height="300">
  <ImportStructure src="/assets/structures/beam_splitter_example_ponder.snbt" />
  <ImportPonder src="/assets/ponders/multiblocks/beam_splitter/beam_splitter_example_ponder.json" />
</GameScene>

O Beam Splitter filtra e/ou divide um feixe de partículas de entrada em 1-4 partes e nunca desliga, a menos que seja desativado manualmente. Os feixes de partículas também não sofrem penalidades nem perdem energia/foco ao passar pela máquina. Apenas a taxa (rate) é dividida igualmente entre todas as saídas válidas. Taxas fracionárias são sempre arredondadas para baixo.

A cena à direita mostra a operação do Beam Splitter com um exemplo.

O Beam Splitter complementa perfeitamente o [<ItemLink id="gregtech:gt.blockmachines:3013" showIcon="left" />](./large_hadron_collider.md), pois este último gera muitos tipos diferentes de partículas a partir das mesmas escotilhas de saída de feixe, e seria um desperdício que todas fossem para o mesmo [<ItemLink id="gregtech:gt.blockmachines:3015" showIcon="left" />](./beam_crafter.md).

Não há nenhuma forma possível de unir feixes de partículas, portanto as receitas serão divididas entre as máquinas e, consequentemente, as partículas também devem ser.

## Referências
- [Wiki do GTNH : Beam Splitter](https://wiki.gtnewhorizons.com/wiki/Beam_Splitter)