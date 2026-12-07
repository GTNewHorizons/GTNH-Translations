---
item_ids:
- gregtech:gt.blockmachines:32025
navigation:
  title: Coolant Tower
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:32025
  position: -4001
---
# Coolant Tower
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:32025" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:32025" showIcon="left" /> é um multibloco de Nível EV para condensar vapor comum de volta em água destilada (distilled water).  

A Coolant Tower é, na prática, uma [<ItemLink id="gregtech:gt.blockmachines:15524" showIcon="left" />](./large_steam_turbine.md) sem a turbina ou a capacidade de gerar energia.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | EV |
| Tamanho da Estrutura (CxLxA) | 11x11x13 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:32025" />
<RecipesFor id="gregtech:gt.blockconcretes:8" handlerId="gt.recipe.fluidsolidifier" />
<RecipesFor id="gregtech:gt.blockframes:370" />

### Estrutura
A Coolant Tower não possui componentes escalonados por nível, mas o concreto claro (light concrete) pode ser substituído por quaisquer variações de concreto claro/escuro (Light/Dark concrete). Pesquise `stoneConcrete` no NEI para ver todas as variações disponíveis. 

Não há energy hatch, muffler hatch nem maintenance hatch, e a Coolant Tower pode ser girada ou espelhada (surpreendentemente).

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:32025" showIcon="left" /> | 1, Centro frontal, 2ª camada |
| <ItemImage id="gregtech:gt.blockconcretes:8" />Quaisquer variações de concreto Light/Dark | 252-277 |
| <ItemLink id="gregtech:gt.blockframes:370" showIcon="left" /> | 28 |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Input Hatch | 1+, Qualquer concreto da borda da 2ª camada |
| <ItemImage id="gregtech:gt.blockmachines:61" noTooltip />Output Hatch | 1+, Qualquer concreto da borda da 2ª camada |

### Compartilhamento de Paredes (Wallsharing)
A Coolant Tower pode compartilhar paredes para economizar alguns frames e concretos, embora não seja muito útil, já que a Coolant Tower processa todo o vapor de suas escotilhas em um tempo fixo de 1s — a vazão é determinada pela capacidade das escotilhas, e não pela quantidade de máquinas.

## Uso
A Coolant Tower converte TODO o vapor presente em suas input hatches em água destilada em um ciclo fixo de 1 segundo. Não há limite superior para a quantidade de vapor que pode ser condensada de uma vez, mas ela funciona apenas com o vapor comum do GregTech, e não com as versões superaquecida (superheated), supercrítica (supercritical) ou densa (dense). A proporção de conversão é sempre de 160L de vapor para 1L de água destilada.

> [!WARNING]
> A Coolant Tower descartará (void) toda a água destilada quando não houver espaço de saída. Certifique-se de que a capacidade das input hatches não seja maior que a das output hatches e de que toda a saída seja retirada antes que o próximo vapor seja convertido em água destilada.

A Coolant Tower é útil quando você precisa converter vapor em água destilada instantaneamente, em vez de gerar energia.  
Um exemplo ou aplicação é o [<ItemLink id="gregtech:gt.blockmachines:12791" showIcon="left" />](./high_temperature_gas_cooled_reactor.md), que é comumente usado para cultivar/produzir materiais raros em vez de gerar energia.  
Outro exemplo é pular a última etapa em uma grande cadeia de turbinas. A [<ItemLink id="gregtech:gt.blockmachines:15524" showIcon="left" />](./large_steam_turbine.md) gera menos energia em comparação à [<ItemLink id="gregtech:gt.blockmachines:15526" showIcon="left" />](./large_steam_turbine.md) e à [<ItemLink id="gregtech:gt.blockmachines:15525" showIcon="left" />](./large_steam_turbine.md), o que faz alguns jogadores pularem completamente a turbina a vapor para economizar recursos rodando menos turbinas.