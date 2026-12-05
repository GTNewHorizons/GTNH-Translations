---
navigation:
  parent: /items_blocks_index.md
  title: Montador Molecular
  icon: appliedenergistics2:tile.BlockMolecularAssembler
categories:
- machines
item_ids:
- appliedenergistics2:tile.BlockMolecularAssembler
---

# Montador Molecular

<ItemImage id="appliedenergistics2:tile.BlockMolecularAssembler" scale="8" />

O montador molecular recebe entradas de itens e executa a operação definida por uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> adjacente ou por um <ItemLink id="appliedenergistics2:item.ItemEncodedPattern" />, <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" /> ou <ItemLink id="appliedenergistics2:item.ItemTunnelPattern" /> inserido. Ele empurra os resultados para inventários adjacentes.

O montador abaixo contém um padrão para “1 tronco de carvalho = 4 tábuas de carvalho”. Alimente troncos de carvalho no funil superior e ele fabricará, ejetando em seguida as tábuas de carvalho no funil inferior.

<GameScene zoom="6" showBackground={false}>
  <ImportStructure src="../assets/structures/standalone_assembler.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Uso Principal

O uso principal de um montador molecular é ao lado de uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />. Uma interface envia o padrão relevante e os ingredientes para os montadores adjacentes. Como os montadores ejetam automaticamente os resultados para inventários adjacentes (o espaço de retorno da interface), um montador ao lado de uma interface é suficiente para automatizar padrões de fabricação.

<GameScene zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/assembler_tower.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Melhorias

O montador molecular suporta <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:30" /> (o cartão de aceleração).

## Receita

<RecipeFor id="appliedenergistics2:tile.BlockMolecularAssembler" />