---
navigation:
  parent: /items_blocks_index.md
  title: Barramento de Armazenamento ME
  icon: appliedenergistics2:item.ItemMultiPart:220
categories:
- devices
item_ids:
- appliedenergistics2:item.ItemMultiPart:220
- ae2fc:part_fluid_storage_bus
- thaumicenergistics:part.base:2
---

# Barramento de Armazenamento

<Row gap="20">
<ItemImage id="appliedenergistics2:item.ItemMultiPart:220" scale="4" />
<ItemImage id="ae2fc:part_fluid_storage_bus" scale="4" />
<ItemImage id="thaumicenergistics:part.base:2" scale="4" />
</Row>

O barramento de armazenamento transforma o inventário adjacente em [armazenamento da rede](../ae2_mechanics/import_export_storage.md). A rede pode ver seu conteúdo e inserir ou extrair itens para atender aos [dispositivos](../ae2_mechanics/devices.md).

Ao colocar um ou mais barramentos de armazenamento em uma [sub-rede](../ae2_mechanics/subnetworks.md) como seu único armazenamento, os barramentos também podem atuar como origens ou destinos para transferência de itens (veja [Sub-rede de Tubulação](../tricks_example/pipe_subnet.md)). Inventários grandes e otimizados, como gavetas, funcionam bem, mas inventários não otimizados com muitos espaços podem prejudicar o desempenho.

Os barramentos de armazenamento são [subpartes de cabo](../ae2_mechanics/cables_subparts.md).

## Filtragem

Por padrão, o barramento armazena tudo. Os itens colocados nos espaços de filtro formam uma lista de permissões. Itens e fluidos podem ser arrastados para os filtros a partir do NEI, e clicar com o botão direito com um contêiner de fluido define o fluido em vez do item contêiner.

## Prioridade

Clique na chave inglesa no canto superior direito da interface para definir a prioridade. Os itens entram primeiro no armazenamento de maior prioridade. Para prioridades iguais, um armazenamento que já contém o item tem preferência; armazenamentos filtrados contam como se já contivessem seus itens filtrados. A extração começa pela menor prioridade.

## Configurações

- O barramento pode ser particionado para o conteúdo atual do inventário adjacente.
- Você pode escolher se os itens que o barramento não consegue extrair permanecem visíveis para a rede (por exemplo, o espaço de entrada central de um <ItemLink id="appliedenergistics2:tile.BlockInscriber" />).
- A filtragem pode ser aplicada à inserção e extração, ou apenas à inserção.
- O barramento pode ser bidirecional, apenas inserção ou apenas extração.

## Melhorias

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:27" /> aumenta os espaços de filtro.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:29" /> ativa a correspondência aproximada e filtros que ignoram NBT.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:31" /> alterna a lista de permissões para uma lista de bloqueios.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:55" /> filtra pelo nome no dicionário de minérios.

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:220" />