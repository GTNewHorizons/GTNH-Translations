---
navigation:
  parent: /items_blocks_index.md
  title: Fachadas
  icon: appliedenergistics2:item.ItemFacade:0:{itemname:"stone",x:[1,0,],modid:"minecraft"}
  position: 110
categories:
- network infrastructure
item_ids:
- appliedenergistics2:item.ItemFacade
---

# Fachadas

As fachadas podem ser usadas para deixar sua base com um visual mais limpo. Elas podem cobrir ambos os tamanhos de cabo e podem ser feitas a partir de vários tipos de blocos.

<GameScene zoom="6" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/facades_1.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Elas podem cobrir todos os lados de um cabo, mas ainda permitem que [subpartes](../ae2_mechanics/cables_subparts.md) e conexões de cabos se projetem através delas.

<GameScene zoom="6"  interactive={true}>
  <ImportStructure src="../assets/structures/facades_2.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Quando bem usadas, elas podem melhorar a estética da sua base ou permitir construir blocos com texturas diferentes em cada lado.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/structures/facades_3.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Ocultando Fachadas

As fachadas ficam ocultas enquanto você estiver segurando uma <a href="network_tool.md">Ferramenta de Rede</a> em qualquer uma das mãos.

Você pode interagir com os blocos atrás das fachadas ocultas sem precisar removê-las primeiro.

## Receita

Coloque o bloco cuja textura você deseja no meio de 4 <ItemLink id="appliedenergistics2:item.ItemMultiPart:120" />s.

<RecipeFor id='appliedenergistics2:item.ItemFacade:0:{itemname:"stone",x:[1,0,],modid:"minecraft"}'/>