---
item_ids:
- gregtech:gt.blockmachines:236
- gregtech:gt.blockmachines:237
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAAGA=="}
- {type: "betterquesting", id: "XABK1llCToa6KKcF5Z69GA=="}
navigation:
  title: Coke Oven
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:236
  position: -1
---
# Coke Oven
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:236" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:236" showIcon="left" /> é um multibloco de Nível Stone que converte combustíveis em versões mais eficientes, como Tronco (Log) em Carvão Vegetal (Charcoal) ou Carvão (Coal) em Coque de Carvão (Coal Coke), enquanto produz Óleo de Creosoto (Creosote Oil) como subproduto, que também é útil como combustível ou fonte de lubrificante.

O Coke Oven é substituído pelo [<ItemLink id="gregtech:gt.blockmachines:15546" showIcon="left" />](./pyrolyse_oven.md) e pelo [<ItemLink id="Railcraft:machine.alpha:12" showIcon="left">Advanced Coke Oven</ItemLink>](./advanced_coke_oven.md) em MV.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | Stone |
| Tamanho da Estrutura (CxLxA) | 3x3x3 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Produz 10 gibbl/s de poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:236" />

<RecipesFor id="gregtech:gt.blockcasings12" />

Opcional: se você quiser automação, pode usar <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" />.

<RecipesFor id="gregtech:gt.blockmachines:237" handlerBlacklist="bq_quest" />

Um Coke Oven com três Coke Oven Hatches exige 114 <ItemLink id="dreamcraft:CokeOvenBrick" showIcon="left" />, 54 de ferro e 18 de bronze para ser construído. Os tijolos custam 190 de areia, 114 de argila e 38 usos de <ItemLink id="dreamcraft:WoodenBrickForm" showIcon="left" />.  
Se você planeja construir vários Coke Ovens (e a maioria dos jogadores faz isso para atender à demanda inicial de combustível), ajudará estocar bastante desses materiais.

### Estrutura

O Coke Oven pode ser girado ou espelhado.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:236" showIcon="left" /> | 1, Centro frontal, 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings12" showIcon="left" /> | 0-25, Formato de cubo 3x3x3 com centro oco |
| <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" /> | 0+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings12" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructure src="/assets/structures/coke_oven_wallshare.snbt" />
</GameScene>

Coke Ovens podem compartilhar paredes em cada um de seus lados para economizar coke oven bricks e coke oven hatches.  
Compartilhar paredes economiza uma quantidade significativa de recursos e reduz o número de escotilhas necessárias - o que pode dar um ótimo impulso inicial.

O exemplo à direita mostra 6 Coke Ovens compartilhando paredes entre si, compartilhando <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" /> para reduzir os custos de fabricação das escotilhas e facilitar a automação.

## Uso

O Coke Oven é usado principalmente para queimar troncos em carvão vegetal, mas também pode ser usado para refinar carvão em coal coke, que tem o dobro do tempo de queima e consegue fundir ferro em aço 33% mais rápido no [<ItemLink id="gregtech:gt.blockmachines:140" showIcon="left" />](./bricked_blast_furnace.md).  
Cactus coke e sugar coke são alternativas renováveis bem semelhantes, mas nem de longe tão densas em energia.  
Confira no NEI todas as receitas que o Coke Oven processa.

### Óleo de Creosoto (Creosote Oil)
<ItemLink id="NotEnoughItems:neiFluidDisplay:68" showIcon="left" /> é um subproduto de quase todas as receitas do Coke Oven.  
Extraia o creosote oil manualmente com baldes, células de fluido, seared tanks e super tanks, ou automaticamente com canos de fluido conectados a uma <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" />.

O creosote oil pode ser usado como combustível em diversos lugares, incluindo fornalhas vanilla, a [<ItemLink id="Railcraft:machine.beta:5" showIcon="left" >Railcraft Boiler</ItemLink>](./railcraft_boiler.md) e a [<ItemLink id="gregtech:gt.blockmachines:15529" showIcon="left">Large Boiler</ItemLink>](./large_boiler.md).  
Ele também pode ser usado para fabricar tochas de forma muito eficiente e produzir lubrificante em uma distillery, brewery ou [<ItemLink id="gregtech:gt.blockmachines:1126" showIcon="left" />](./distillation_tower.md).

O Coke Oven para de processar automaticamente quando não há mais espaço para creosote oil ou carvão vegetal/coque. Portanto, ele precisa ser esvaziado de tempos em tempos para continuar funcionando. Isso pode ser feito manual ou automaticamente--veja a seção a seguir para um guia sobre a segunda opção. O creosote oil também pode ser descartado (voided) imediatamente quebrando e recolocando o controlador.

### Coke Oven Hatch
A <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" /> é necessária para automatizar o Coke Oven. A coke oven hatch não possui inventário interno próprio e, portanto, não dropa itens nem descarta fluidos quando quebrada--apenas o controlador faz isso.

A Coke Oven Hatch funciona em um de três modos disponíveis: entrada (input), saída de itens (output items) e saída de fluidos (output fluids). Alterne os modos clicando com o botão direito na escotilha com uma chave de fenda (screwdriver) e gire a escotilha clicando com o botão direito com uma chave inglesa (wrench).

Coke oven hatches não conseguem puxar automaticamente (auto-pull) de inventários adjacentes, mas conseguem empurrar automaticamente (auto-push), o que significa que um funil (hopper) ou [conveyor module](/misc/covers.md#conveyor-module) é tudo o que realmente é necessário.

### Solução de Problemas
1. **O multibloco não se forma.** A estrutura não está construída corretamente, muito provavelmente porque há um bloco ocupando o espaço de ar obrigatório bem no centro da estrutura. O Coke Oven precisa ser oco para se formar.

1. **Não funciona ou para de repente.** As saídas estão cheias ou faltam entradas. O Coke Oven para de processar automaticamente se não houver para onde as saídas irem.

1. **O conveyor module não está puxando troncos para os Coke Ovens.** O conveyor module provavelmente está em um cano de itens e, portanto, precisa ser configurado para IMPORT, pois não está anexado ao baú ou barril onde os troncos provavelmente estão armazenados.

## Referências
- [Wiki do GTNH : Coke Oven](https://wiki.gtnewhorizons.com/wiki/Coke_Oven)