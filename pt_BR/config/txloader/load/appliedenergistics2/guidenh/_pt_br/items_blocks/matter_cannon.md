---
navigation:
  parent: /items_blocks_index.md
  title: Canhão de Matéria
  icon: appliedenergistics2:item.ToolMassCannon
categories:
- tools
item_ids:
- appliedenergistics2:item.ToolMassCannon
---

# Canhão de Matéria

<ItemImage id="appliedenergistics2:item.ToolMassCannon" scale="4" />

O canhão de matéria é um canhão eletromagnético portátil que dispara pequenos itens como projéteis, incluindo <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:6" /> e pepitas de metal. O dano depende da munição: itens mais pesados, como pepitas de ouro, causam mais dano do que bolas de matéria. Cada disparo consome 1600 AE.

Quando `matterCannonBlockDamage` está ativado, o canhão pode quebrar blocos de acordo com sua dureza e o dano da munição. Recarregue-o em um <ItemLink id="appliedenergistics2:tile.BlockCharger" />.

Assim como uma [célula de armazenamento](storage_cells.md), o carregador de munição do canhão pode ser preenchido colocando-o no espaço de componente de um <ItemLink id="appliedenergistics2:tile.BlockChest" />.

## Melhorias

O canhão suporta estas [melhorias](upgrade_cards.md), instaladas com uma <ItemLink id="appliedenergistics2:tile.BlockCellWorkbench" />:

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:29" /> ativa a correspondência aproximada e filtros que ignoram NBT.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:31" /> alterna a lista branca para lista negra.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:30" /> aumenta o consumo de energia por disparo e a potência do projétil.
- ~~<ItemLink id="appliedenergistics2:item.ItemMultiMaterial:68" /> descarta o excesso de munição quando estiver cheio.~~
- ~~<ItemLink id="ae2fc:energy_card" /> aumenta a capacidade da bateria.~~

## Receita

<RecipeFor id="appliedenergistics2:item.ToolMassCannon" />