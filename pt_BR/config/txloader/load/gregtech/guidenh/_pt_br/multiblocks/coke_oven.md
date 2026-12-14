---
item_ids:
- gregtech:gt.blockmachines:236
- gregtech:gt.blockmachines:237
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAAGA=="}
- {type: "betterquesting", id: "XABK1llCToa6KKcF5Z69GA=="}
navigation:
  title: Forno de Coque
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:236
  position: -1
---
# Forno de Coque
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:236" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:236" showIcon="left" /> é um multibloco de nível Pedra que substitui um combustível por um combustível mais eficiente, como Tronco para Carvão Vegetal ou Carvão para Coque de Carvão, enquanto produz Óleo de Creosoto como subproduto, que também é útil como combustível ou fonte de lubrificante.

O Forno de Coque é substituído pelo [<ItemLink id="gregtech:gt.blockmachines:15546" showIcon="left" />](./pyrolyse_oven.md) e pelo [<ItemLink id="Railcraft:machine.alpha:12" showIcon="left">Forno de Coque Avançado</ItemLink>](./advanced_coke_oven.md) em MV.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | Pedra |
| Tamanho da Estrutura (CxLxA) | 3x3x3 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Nenhuma manutenção necessária |
| Poluição | Produz 10 gibbl/s de poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:236" />

<RecipesFor id="gregtech:gt.blockcasings12" />

Opcional: Se você quiser automação, pode usar <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" />.

<RecipesFor id="gregtech:gt.blockmachines:237" handlerBlacklist="bq_quest" />

Um Forno de Coque com três Escotilhas de Forno de Coque requer 114 <ItemLink id="dreamcraft:CokeOvenBrick" showIcon="left" />, 54 ferros e 18 bronzes para ser construído. Os tijolos custam 190 areias, 114 argilas e 38 usos da <ItemLink id="dreamcraft:WoodenBrickForm" showIcon="left" />.  
Se você planeja construir vários Fornos de Coque (e a maioria dos jogadores faz isso para atender à demanda inicial de combustível), ajudará estocar bastante desses materiais.

### Estrutura

O forno de coque pode ser rotacionado ou invertido.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:236" showIcon="left" /> | 1, Centro frontal, 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings12" showIcon="left" /> | 0-25, Formato de cubo 3x3x3 com centro vazio |
| <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" /> | 0+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings12" showIcon="left" /> |

### Compartilhamento de Paredes

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructure src="/assets/structures/coke_oven_wallshare.snbt" />
</GameScene>

Fornos de Coque podem compartilhar paredes em cada um de seus lados para economizar tijolos de forno de coque e escotilhas de forno de coque.  
Compartilhar paredes economiza uma quantidade significativa de recursos e reduz o número de escotilhas necessárias — o que pode ser um impulso inicial significativo.

O exemplo à direita mostra 6 Fornos de Coque compartilhando paredes entre si, compartilhando <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" /> para reduzir os custos de fabricação das Escotilhas e facilitar a automação.

## Uso

O Forno de Coque é usado principalmente para queimar troncos em carvão vegetal, mas também pode ser usado para refinar carvão em coque de carvão, que tem o dobro do tempo de queima e pode fundir ferro em aço 33% mais rápido no [<ItemLink id="gregtech:gt.blockmachines:140" showIcon="left" />](./bricked_blast_furnace.md).  
Coque de cacto e coque de açúcar são alternativas renováveis muito semelhantes, mas não são nem de longe tão densos em energia.  
Verifique o NEI para ver todas as receitas que o Forno de Coque processa.

### Óleo de Creosoto
<ItemLink id="NotEnoughItems:neiFluidDisplay:68" showIcon="left" /> é um subproduto de quase todas as receitas do Forno de Coque.  
Extraia óleo de creosoto manualmente com baldes, células de fluido, tanques chamuscados e supertanques, ou automaticamente com um tubo de fluido conectado à frente de uma <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" /> no modo Saída de Fluidos.

O óleo de creosoto pode ser usado como combustível em diversos lugares, incluindo fornalhas vanilla, a [<ItemLink id="Railcraft:machine.beta:5" showIcon="left" >Caldeira do Railcraft</ItemLink>](./railcraft_boiler.md) e a [<ItemLink id="gregtech:gt.blockmachines:15529" showIcon="left">Caldeira Grande</ItemLink>](./large_boiler.md).  
Ele também pode ser usado para fabricar tochas com muita eficiência e produzir lubrificante em uma destilaria, fermentadora ou [<ItemLink id="gregtech:gt.blockmachines:1126" showIcon="left" />](./distillation_tower.md).

O Forno de Coque para de processar automaticamente quando não há mais espaço para óleo de creosoto ou carvão vegetal/coque. Portanto, ele precisa ser esvaziado de tempos em tempos para continuar funcionando. Isso pode ser feito manual ou automaticamente — veja a seção a seguir para um guia sobre a segunda opção. O óleo de creosoto também pode ser descartado imediatamente quebrando e recolocando o controlador.

### Escotilha de Forno de Coque
A <ItemLink id="gregtech:gt.blockmachines:237" showIcon="left" /> tem sua própria GUI. Clique com o botão direito na escotilha para acessar seu único espaço de item no modo Entrada de Itens ou Saída de Itens, ou seu buffer de 8.000 L no modo Saída de Fluidos.

Clique com o botão direito com uma chave de fenda para alternar entre os modos. Cada mudança de modo derruba os itens armazenados e descarta o fluido armazenado. Use uma chave inglesa para alterar a direção da escotilha.

- **Entrada de Itens** aceita itens pela face frontal. Alimente-a com um funil ou um [módulo transportador](/misc/covers.md#conveyor-module).
- **Saída de Itens** requer um extrator na face frontal. Coloque a escotilha na camada inferior do forno e use uma chave inglesa para apontá-la para baixo. Coloque um funil diretamente abaixo da escotilha, apontando para um baú.
- **Saída de Fluidos** envia óleo de creosoto pela face frontal para um tubo de fluido ou tanque conectado a até 1.000 L/s.

### Solução de Problemas
1. **O multibloco não se forma.** A estrutura não está construída corretamente, muito provavelmente porque um bloco está ocupando o espaço de ar obrigatório bem no centro da estrutura. O Forno de Coque precisa ser oco para se formar.

1. **Não funciona ou para repentinamente.** As saídas estão cheias ou faltam entradas. O Forno de Coque para de processar automaticamente se não houver para onde as saídas irem.

1. **O módulo transportador não está puxando troncos para os Fornos de Coque.** O módulo transportador provavelmente está em um tubo de itens e, portanto, precisa ser configurado para IMPORTAR, pois não está acoplado ao baú ou barril onde os troncos provavelmente estão armazenados.

## Referências
- [Wiki do GTNH : Forno de Coque](https://wiki.gtnewhorizons.com/wiki/Coke_Oven)