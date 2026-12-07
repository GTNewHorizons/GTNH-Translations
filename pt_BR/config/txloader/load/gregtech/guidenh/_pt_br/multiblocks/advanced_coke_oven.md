---
item_ids:
- Railcraft:machine.alpha:12
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAMHw=="}
navigation:
  title: Advanced Coke Oven
  parent: ./multiblocks_index.md
  icon: Railcraft:machine.alpha:12
  position: -2001
---

# Advanced Coke Oven

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="Railcraft:machine.alpha:12" />
</GameScene>

O <ItemImage id="Railcraft:machine.alpha:12" /> Advanced Coke Oven (ACO) é um multibloco de Nível MV para queimar troncos e transformá-los em carvão vegetal.

O ACO é uma melhoria direta em relação ao [<ItemLink id="gregtech:gt.blockmachines:236" showIcon="left" />](./coke_oven.md) básico por ser 90x mais rápido, mas exige um combustível queimável, como o próprio carvão vegetal que produz, e não produz óleo de creosoto. Portanto, a saída máxima do ACO é de 1 carvão vegetal por segundo, mas sua saída líquida é de 15 carvões vegetais a cada 16 segundos.

O ACO não consome energia e é inicialmente mais rápido que o [<ItemLink id="gregtech:gt.blockmachines:15546" showIcon="left" />](./pyrolyse_oven.md), mas isso muda rapidamente à medida que melhores bobinas de aquecimento e escotilhas de energia são desbloqueadas.

O ACO é substituído pelo [<ItemLink id="gregtech:gt.blockmachines:15543" showIcon="left" />](./industrial_coke_oven.md) em EV.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | MV |
| Tamanho da Estrutura (CxLxA) | 3x3x4 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Produz 80 gibbl/s de poluição |

## Fabricação e Construção

### Fabricação

<RecipesFor id="dreamcraft:AdvancedCokeOvenBrick" handlerId="gt.recipe.blastfurnace" />

<RecipesFor id="Railcraft:machine.alpha:12" />

### Estrutura

O ACO consiste em um único tipo de bloco e não possui controlador nem barramentos/escotilhas. O <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> não visualiza/constrói a estrutura, mas ela é muito fácil de montar.

O ACO não pode ser girado de forma alguma.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="Railcraft:machine.alpha:12" showIcon="left" /> | 34, 3x3x4 com centro oco de 1x1x2 |

### Compartilhamento de Paredes (Wallsharing)

Como um multibloco do Railcraft, **o ACO <Color id="red">não pode compartilhar paredes</Color> em nenhuma parte de sua estrutura** e deve ficar a pelo menos um bloco de distância de outros ACOs para se formar.

## Uso

<GameScene wrap="square" align="right" width="300" height="300">
  <ImportStructure src="/assets/structures/aco_loop.snbt" />
</GameScene>

O ACO produz um carvão vegetal por segundo a partir de troncos. Isso é 90x mais rápido que o [<ItemLink id="gregtech:gt.blockmachines:236" showIcon="left" />](./coke_oven.md) básico, mas exige um combustível queimável, como o próprio carvão vegetal que produz, e não produz óleo de creosoto. O carvão vegetal tem um tempo de queima de 1600 ticks, o que alimenta o ACO por 16 segundos, resultando em uma perda líquida de apenas 1/16 da produção total. O ACO também pode transformar carvão mineral em coque de carvão, carvão vegetal de açúcar em coque de açúcar e carvão vegetal de cacto em coque de cacto (1 segundo cada).

As entradas podem ser inseridas em qualquer bloco em qualquer lado da estrutura e as saídas podem ser extraídas de qualquer bloco em qualquer lado da estrutura. O ACO não puxa automaticamente de inventários adjacentes, mas empurra automaticamente para eles.

A cena ao lado mostra um exemplo de ciclo de autoalimentação usando conduítes do EnderIO.

### Comparação da Taxa de Carvão Vegetal

O [<ItemLink id="gregtech:gt.blockmachines:15546" showIcon="left" />](./pyrolyse_oven.md) é outra opção para transformar troncos em carvão vegetal no início do jogo que pode receber overclock, ser impulsionado com nitrogênio e escala com o nível de suas bobinas de aquecimento.

Para ajudar o jogador a decidir entre o ACO e o Forno de Pirólise (Pyrolyse Oven), a tabela a seguir compara a média de carvão vegetal por segundo de ambos para várias receitas, bobinas de aquecimento e overclocks. As células destacadas em verde significam que o Forno de Pirólise é mais rápido que o ACO e as células destacadas em vermelho significam que o Forno de Pirólise é mais lento. Observe que o ACO não consome nenhum EU, mas também não produz subprodutos fluidos, o que também pode ser um fator decisivo dependendo da sua situação atual.

| Overclocks | Forno de Pirólise (Normal) ||| Forno de Pirólise (Com Nitrogênio) ||| ACO |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ^^ | Cuproníquel | Kanthal | Nicromo | Cuproníquel | Kanthal | Nicromo | ^^ |
| 0(MV) | <Color id="red">0.313/s</Color> | <Color id="red">0.625/s</Color> | <Color id="green">0.939/s</Color> | <Color id="red">0.625/s</Color> | <Color id="green">1.250/s</Color> | <Color id="green">1.887/s</Color> | 0.938/s |
| 1(HV) | <Color id="red">0.625/s</Color> | <Color id="green">1.250/s</Color> | <Color id="green">1.887/s</Color> | <Color id="green">1.250/s</Color> | <Color id="green">2.500/s</Color> | <Color id="green">3.774/s</Color> | ^^ |
| 2(EV) | <Color id="green">1.250/s</Color> | <Color id="green">2.500/s</Color> | <Color id="green">3.774/s</Color> | <Color id="green">2.500/s</Color> | <Color id="green">5.000/s</Color> | <Color id="green">7.692/s</Color> | ^^ |

## Referências

- [Wiki do GTNH: Advanced Coke Oven](https://wiki.gtnewhorizons.com/wiki/Advanced_Coke_Oven)