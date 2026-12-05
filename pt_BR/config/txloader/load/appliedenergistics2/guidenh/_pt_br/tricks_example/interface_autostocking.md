---
navigation:
  parent: ../tricks_example_index.md
  title: Reabastecimento Automático por Interface
  icon: appliedenergistics2:tile.BlockInterface
---

# Reabastecimento Automático por Interface

Alguém pode perguntar: "Como faço para manter uma certa quantidade de vários itens em estoque, criando mais conforme necessário?"

Uma solução é usar uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> e um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" /> para solicitar automaticamente novos itens da [autocriação](../ae2_mechanics/autocrafting.md) da sua rede. Esta configuração é mais indicada para manter uma pequena quantidade de uma grande variedade de itens.

Esta configuração de demonstração foi encurtada para não ficar larga demais; provavelmente é mais otimizado usar 4 <ItemLink id="appliedenergistics2:tile.BlockInterface" />s e 4 <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />s para usar todos os 8 [canais](../ae2_mechanics/channels.md) de um [cabo](../items_blocks/cables.md) comum.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/interface_autostocking.snbt" />

  <BoxAnnotation color="#dddddd" min="0 0 0" max="2 1 1">
  (1) Interfaces: Configuradas para manter os itens desejados dentro delas. Possuem Cartões de Criação.
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:53" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 1 0" max="2 1.3 1">
  (2) Barramentos de Armazenamento: "Modo de Entrada/Saída" definido como "Apenas Extrair".
  </BoxAnnotation>

  <DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
  Para a Rede Principal
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configurações

- As <ItemLink id="appliedenergistics2:tile.BlockInterface" />s (1) são configuradas para manter os itens desejados dentro delas, clicando com o item desejado nos slots superiores ou arrastando do NEI para os slots superiores, e então clicando no ícone de chave inglesa acima dos slots para definir a quantidade. Elas possuem <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" />s.
- Os <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />s (2) são configurados de modo que o "Modo de Entrada/Saída" fique definido como "Apenas Extrair".

## Como Funciona

1. Se uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> não conseguir recuperar o suficiente de um item configurado do [armazenamento da rede](../ae2_mechanics/import_export_storage.md) (e tiver um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" />), ela solicitará que a [autocriação](../ae2_mechanics/autocrafting.md) da rede crie mais desse item.
2. Os <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />s permitem que a rede acesse o conteúdo das interfaces.