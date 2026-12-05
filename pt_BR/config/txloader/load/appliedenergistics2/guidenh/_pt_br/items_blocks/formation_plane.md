---
navigation:
  parent: /items_blocks_index.md
  title: Plano de Formação ME
  icon: appliedenergistics2:item.ItemMultiPart:320
categories:
- devices
item_ids:
- appliedenergistics2:item.ItemMultiPart:320
---

# Plano de Formação

<Row gap="20">
<ItemImage id="appliedenergistics2:item.ItemMultiPart:320" scale="4" />
<ItemImage id="ae2fc:part_fluid_formation_plane" scale="4" />
</Row>

O plano de formação posiciona blocos e larga itens. Ele funciona como um <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> somente de inserção, posicionando ou largando itens quando [dispositivos](../ae2_mechanics/devices.md) os inserem no [armazenamento da rede](../ae2_mechanics/import_export_storage.md), como um <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> ou uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />.

<GameScene width="350" height="220" zoom="4" interactive={true}>
  <ImportStructure src="../assets/structures/formation_plane_demonstration.snbt" />
  <IsometricCamera yaw="255" pitch="30" />
</GameScene>

Este dispositivo usa a mesma mecânica dos barramentos de armazenamento em configurações de [sub-rede de canos](../tricks_example/pipe_subnet.md) e pode substituí-los quando você deseja posicionar blocos ou largar itens em vez de transportá-los.

Eles são [subpartes de cabo](../ae2_mechanics/cables_subparts.md).

**Ative jogadores falsos na reivindicação do seu chunk.**

## Filtragem

Por padrão, o plano posiciona ou larga qualquer coisa. Itens nos espaços de filtro formam uma lista branca. Itens e fluidos podem ser arrastados do NEI; clicar com o botão direito com um contêiner de fluido seleciona o fluido.

## Prioridade

Clique na chave inglesa no canto superior direito da interface gráfica para definir a prioridade. Os itens que entram na rede começam pelo armazenamento de maior prioridade.

## Configurações

- O plano pode posicionar blocos no mundo ou largar itens.

## Melhorias

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:27" /> aumenta os espaços de filtro.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:29" /> ativa a correspondência aproximada e filtros que ignoram NBT.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:31" /> alterna a filtragem de lista branca para lista negra.

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:320" />