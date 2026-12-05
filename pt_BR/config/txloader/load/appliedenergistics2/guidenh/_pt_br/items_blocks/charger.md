---
navigation:
  parent: /items_blocks_index.md
  title: Carregador
  icon: appliedenergistics2:tile.BlockCharger
categories:
- machines
item_ids:
- appliedenergistics2:tile.BlockCharger
---

# Carregador

<ItemImage id="appliedenergistics2:tile.BlockCharger" scale="4" />

O Carregador pode carregar as ferramentas que suporta e <ItemLink id="gregtech:gt.metaitem.01:8516" />.

Ele deve receber energia por cima ou por baixo. Tanto [cabos](cables.md) do AE2 quanto cabos de energia de outros mods podem ser usados. O Carregador aceita tanto energia do AE2 (AE) quanto Forge Energy (FE). Itens podem ser inseridos e extraídos por todos os lados. Apenas produtos concluídos são extraídos, portanto nenhuma filtragem é necessária. A <ItemLink id="appliedenergistics2:item.ToolCertusQuartzWrench" /> pode ser usada para girá-lo para automação.

<ItemImage id="gregtech:gt.metaitem.01:8516" /><ItemLink id="gregtech:gt.metaitem.01:8516" /> pode ser carregado em <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:1" />, ou <ItemLink id="minecraft:compass" showIcon="left"/> pode ser transformado em <ItemLink id="appliedenergistics2:tile.BlockSkyCompass" showIcon="left"/>.

~~Colocar uma <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:46" /> na parte superior ou inferior e clicar nela com o botão direito usando uma manivela permite carregar itens manualmente.~~

## Automação Simples

Como mostrado abaixo, a capacidade do Carregador de girar permite que ele seja semiautomatizado da seguinte forma:

<GameScene zoom="4" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/charger_hopper.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Receita

<RecipeFor id="appliedenergistics2:tile.BlockCharger" />