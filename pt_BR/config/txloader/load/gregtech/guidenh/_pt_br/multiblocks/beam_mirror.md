---
item_ids:
- gregtech:gt.blockmachines:3016
bindings:
- {type: "betterquesting", id: "_xupoCqbT52qN_3zQonWNg=="}
navigation:
  title: Beam Mirror
  parent: ./large_hadron_collider.md
  icon: gregtech:gt.blockmachines:3016
  position: -8001
---
# Beam Mirror
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:3016" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:3016" showIcon="left" /> é um multibloco de Nível UV para curvar feixes de partículas em ângulos de 90° ou 180°.

O Beam Mirror suporta apenas uma escotilha de entrada de feixe e uma escotilha de saída de feixe, mas não exige energia nem manutenção para funcionar. Os feixes de partículas também não sofrem penalidades nem perdem nenhuma de suas estatísticas ao passar pela máquina.

O Beam Mirror é totalmente opcional, mas pode auxiliar na [Beam Line](./beam_line.md) e/ou no [<ItemLink id="gregtech:gt.blockmachines:3013" showIcon="left" />](./large_hadron_collider.md). Confira o [<ItemLink id="gregtech:gt.blockmachines:3017" showIcon="left" />](./beam_splitter.md) e o [<ItemLink id="gregtech:gt.blockmachines:3018" showIcon="left" />](./beam_stabilizer.md) para modificar feixes antes de processar receitas no [<ItemLink id="gregtech:gt.blockmachines:3015" showIcon="left" />](./beam_crafter.md).

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UV |
| Tamanho da Estrutura (CxLxA) | 5x3x5 (90°) |
| ^^ | 5x3x6 (180°) |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:3016" />

<RecipesFor id="gregtech:gt.blockcasings3:10" />

<RecipesFor id="gtnhlanth:casing.shielded_accelerator" handlerBlacklist="bq_quest" />

### Estrutura
O Beam Mirror não possui componentes escalonados por nível.

O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

O Beam Mirror pode ser girado ou espelhado.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro e o tamanho de pilha do projetor para especificar o ângulo (1 para 90° e 2 para 180°).

<ContentTabs>
  <Tab title="Estrutura de 90°">
  | Componente | Quantidade e posicionamento |
  | --- | --- |
  | <ItemLink id="gregtech:gt.blockmachines:3016" showIcon="left" /> | 1, Centro inferior frontal |
  | <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> | 31 |
  | <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 9, Cobre ambas as extremidades da máquina |
  | <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 5 |
  | <ItemLink id="gregtech:gt.blockmachines:10503" showIcon="left" /> | 1, Acima do controlador |
  | <ItemImage id="gregtech:gt.blockmachines:10504" noTooltip /><Tooltip label="Escotilha de Saída de Feixe">Comum/Filtrada ambas suportadas</Tooltip> | 1, Topo do lado oposto ao controlador, deve ser girada de modo que sua parte traseira fique voltada para o vidro |
  </Tab>

  <Tab title="Estrutura de 180°">
  | Componente | Quantidade e posicionamento |
  | --- | --- |
  | <ItemLink id="gregtech:gt.blockmachines:3016" showIcon="left" /> | 1, Centro inferior frontal |
  | <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> | 52 |
  | <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 9, Cobre ambas as extremidades da máquina |
  | <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 8 |
  | <ItemLink id="gregtech:gt.blockmachines:10503" showIcon="left" /> | 1, Acima do controlador |
  | <ItemImage id="gregtech:gt.blockmachines:10504" noTooltip /><Tooltip label="Escotilha de Saída de Feixe">Comum/Filtrada ambas suportadas</Tooltip> | 1, Topo do lado oposto ao controlador, deve ser girada de modo que sua parte traseira fique voltada para o vidro |
  </Tab>
</ContentTabs>


### Compartilhamento de Paredes (Wallshare)

Beam Mirrors podem compartilhar paredes em cada um de seus lados para economizar revestimentos. Compartilhar é útil para curvar as saídas do [<ItemLink id="gregtech:gt.blockmachines:3017" showIcon="left" />](./beam_splitter.md), pois as escotilhas de saída de feixe ficam muito próximas umas das outras.

## Referências

- [Wiki do GTNH : Beam Mirror](https://wiki.gtnewhorizons.com/wiki/Beam_Mirror)