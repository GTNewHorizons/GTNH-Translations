---
navigation:
  parent: /items_blocks_index.md
  title: Emissor de Nível ME
  icon: appliedenergistics2:item.ItemMultiPart:280
categories:
- devices
item_ids:
- appliedenergistics2:item.ItemMultiPart:280
---

# Emissor de Nível

<ItemImage id="appliedenergistics2:item.ItemMultiPart:280" scale="4" />

O emissor de nível emite um sinal de redstone com base na quantidade de um item no [armazenamento da rede](../ae2_mechanics/import_export_storage.md). Uma variante emite de acordo com o nível de [energia](../ae2_mechanics/energy.md) da rede. Itens e fluidos podem ser arrastados para o espaço de filtro a partir do NEI, ou um fluido pode ser selecionado clicando com o botão direito com um contêiner de fluido.

Os emissores de nível são [subpartes de cabo](../ae2_mechanics/cables_subparts.md) e, ao contrário da maioria dos [dispositivos](../ae2_mechanics/devices.md), não requerem um [canal](../ae2_mechanics/channels.md).

## Configurações

- O emissor suporta os modos “maior ou igual a” e “menor que”.
- Com <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" />, ele pode emitir enquanto um item está sendo fabricado ou emitir um sinal para fabricar o item.

## Melhorias

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:29" /> ativa a correspondência aproximada e filtros que ignoram NBT.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" /> ativa a funcionalidade de fabricação.

## Funcionalidade de Fabricação

Com o cartão de fabricação instalado, o emissor entra no modo de fabricação. “Emitir enquanto fabrica” ativa a redstone enquanto a [autocriação](../ae2_mechanics/autocrafting.md) está produzindo o item filtrado através de uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />. “Emitir para fabricar item” cria um [padrão](patterns.md) virtual sem ingredientes; solicitar esse item faz com que este emissor emita redstone. Não coloque também um padrão real para o mesmo item em uma interface.

Isso é útil para fazendas infinitas ou máquinas com saída probabilística, e para [receitas recursivas](../tricks_example/recursive_crafting_setup.md) como “1 pedregulho = 2 pedregulhos”.

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:280" />