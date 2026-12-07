---
item_ids:
- gregtech:gt.blockmachines:140
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAAQQ=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAATA=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAACuQ=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAACug=="}
navigation:
  title: Bricked Blast Furnace
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:140
  position: -501
---
# Bricked Blast Furnace
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:140" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:140" showIcon="left">Bricked Blast Furnace (BBF)</ItemLink> é um multibloco de Nível Steam para fundir ferro em aço. 

Fabricar os firebricks necessários exige coletar gypsum dust de veios de basaltic mineral sand e calcite dust de veios de lapis, entre outras coisas. 

Os jogadores costumam operar de 4 a 8 BBFs continuamente para acompanhar a alta demanda por aço no início do jogo. 

O BBF é substituído pelo [<ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" />](./electric_blast_furnace.md), mas pode ser útil manter alguns por perto para produção barata e fácil de aço enquanto o EBF funde outros materiais.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | Steam |
| Tamanho da Estrutura (CxLxA) | 3x3x4 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Produz 200 gibbl/s de poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:140" />

<Row>
<RecipesFor id="gregtech:gt.blockcasings4:15" handlerId="codechicken.nei.recipe.ShapedRecipeHandler" input="dreamcraft:clayBucketConcrete" />
<RecipesFor id="gregtech:gt.blockcasings4:15" handlerId="gt.recipe.assembler" input="NotEnoughItems:neiFluidDisplay:224" />
</Row>

### Estrutura
O BBF consiste em um bloco controlador e várias camadas de firebrick ao redor de um interior oco. 

Não há barramentos/escotilhas (buses/hatches), pois todos os itens são inseridos e extraídos manualmente pelo controlador. 

Diferente de outros multiblocos, não há mensagem de aviso ou erro quando não está formado - a única forma de saber se o BBF está formado é iniciando uma receita; o controlador acende e fumaça é liberada pelo topo da estrutura. 

O BBF não pode ser girado - a chaminé deve apontar para cima.

Use a dica estendida (extended tooltip) e a pré-visualização de estrutura no NEI para saber mais sobre seus requisitos estruturais no jogo, e o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura no mundo.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:140" showIcon="left" /> | 1, Centro frontal, 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings4:15" showIcon="left" /> | 32, Em todos os lugares exceto no controlador e no centro oco das 2ª a 4ª camadas |

### Compartilhamento de Paredes (Wallsharing)
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructure src="/assets/structures/bbf_wallshare.snbt" />
</GameScene>

BBFs podem compartilhar paredes em cada um de seus lados para economizar firebricks. Isso é extremamente valioso no início do jogo, pois os firebricks são muito caros e demorados de fabricar. 

Note que um Controlador não pode ser incluído no Wallsharing, o que normalmente faz com que os compartilhamentos de BBF tenham formato de coluna 2xN.

Veja a cena à direita para um exemplo de compartilhamento de paredes de BBF.

## Uso

O BBF possui muitas receitas diferentes para fundir ferro em aço. A única diferença significativa entre elas é a vazão. Cada barra de aço leva 360s para fundir com carvão (coal) ou carvão vegetal (charcoal), mas apenas 240s com coque (coke). Combustíveis comprimidos também têm uma eficiência de combustível ligeiramente maior, pois podem processar 10 barras por vez em vez de 9 pela mesma quantidade de recursos. 

Comprimir ferro não oferece nenhum benefício de processamento.

Um resumo completo das receitas relevantes é fornecido abaixo. Note que barras de ferro podem ser substituídas por iron dust, se necessário.

<ContentTabs>
  <Tab title="Comparação entre tipos de Combustível">
    | Tipo de Combustível | Quantidade | Tempo de Processamento |
    | --- | --- | --- |
    | <ItemLink id="Railcraft:fuel.coke" showIcon="left" /> | 2 | 240s |
    | <ItemLink id="miscutils:itemCactusCoke" showIcon="left" /> | 8 | 240s |
    | <ItemLink id="miscutils:itemSugarCoke" showIcon="left" /> | 8 | 240s |
    | <ItemLink id="minecraft:coal" showIcon="left" /> | 4 | 360s |
    | <ItemLink id="minecraft:coal:1" showIcon="left" /> | 4 | 360s |
  </Tab>
  <Tab title="Comparação com Combustível Comprimido">
    | Tipo de Combustível | Quantidade | Barras de Ferro Processadas | Tempo de Processamento |
    | --- | --- | --- | --- |
    | <ItemLink id="Railcraft:fuel.coke" showIcon="left" /> | 2 | 1 | 240s |
    | <ItemLink id="Railcraft:cube" showIcon="left" /> | 2(=<ItemImage id="Railcraft:fuel.coke" />18) | 10 | 2400s |
    | <ItemLink id="minecraft:coal:1" showIcon="left" /> | 4 | 1 | 360s |
    | <ItemLink id="gregtech:gt.blockgem3:4" showIcon="left" /> | 4(=<ItemImage id="minecraft:coal:1" />36) | 10 | 3600s |
  </Tab>
</ContentTabs>

O BBF também pode aumentar o rendimento de certas dusts de óxidos metálicos (pyrite, magnetite, cassiterite, etc). Mais especificamente, o BBF rende 3 barras para cada 2 dusts--um bônus de 50% em comparação às fornalhas vanilla ou ao [<ItemLink id="gregtech:gt.blockmachines:31087" showIcon="left" />](./steam_hearth.md). O problema é que as receitas levam 120s com carvão ou carvão vegetal e 80s com coque, o que atrasa a produção de aço.

### Poluição
O BBF libera 200 gibbl/s de poluição no ar enquanto está ativo. Se não for controlada, a poluição pode aplicar penalidades (debuffs) significativas ao jogador e corroer lentamente os chunks ao redor. Os debuffs podem ser evitados usando um traje hazmat completo, mas nada pode impedir os efeitos no mundo até LV. Existem basicamente três opções para mitigar os efeitos da poluição na Era do Vapor:

- Coloque os BBFs longe da sua base para concentrar a poluição em outro lugar. <ItemLink id="gregtech:gt.blockmachines:2701" showIcon="left" /> pode ajudar a transportar recursos.
- Coloque os BBFs no Nether para concentrar a poluição em outra dimensão completamente diferente. Ela não atravessa o portal do Nether.
- Desative a poluição em .minecraft\config\GregTech\Pollution.cfg.

Mais tarde, use pollution scrubbers e/ou [<ItemImage id="gregtech:gt.blockmachines:12020" />Electric Air Filters](./electric_air_filter.md) para remover de fato a poluição dos chunks. Armaduras de nível mais alto (ex.: Nanosuit) também fornecem proteção hazmat completa. 

## Referências

- [Wiki do GTNH : Bricked Blast Furnace](https://wiki.gtnewhorizons.com/wiki/Bricked_Blast_Furnace)