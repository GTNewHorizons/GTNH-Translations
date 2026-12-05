---
navigation:
  parent: /items_blocks_index.md
  title: Células de Armazenamento Espacial
  icon: appliedenergistics2:item.ItemSpatialStorageCell.2Cubed
categories:
- tools
item_ids:
- appliedenergistics2:item.ItemSpatialStorageCell.2Cubed
- appliedenergistics2:item.ItemSpatialStorageCell.16Cubed
- appliedenergistics2:item.ItemSpatialStorageCell.128Cubed
---

<Row>
<ItemImage id="appliedenergistics2:item.ItemSpatialStorageCell.2Cubed" scale="4"/>

<ItemImage id="appliedenergistics2:item.ItemSpatialStorageCell.16Cubed" scale="4"/>

<ItemImage id="appliedenergistics2:item.ItemSpatialStorageCell.128Cubed" scale="4"/>
</Row>

As Células de Armazenamento Espacial são o meio de armazenamento usado pelo [sistema E/S Espacial](../ae2_mechanics/spatial_io.md). Quando o sistema é executado, o volume da área selecionada deve ser menor ou igual à capacidade da Célula de Armazenamento Espacial utilizada. Existem três níveis de Célula de Armazenamento Espacial, com capacidades de 2, 16 e 128 metros cúbicos.

Internamente, uma Célula de Armazenamento Espacial é efetivamente uma dimensão separada. Uma configuração de Pilão Espacial funciona trocando toda a região selecionada por uma região de tamanho igual dentro da célula. Na primeira vez que você usa uma nova Célula de Armazenamento Espacial, ela cria uma dimensão correspondente ao seu tamanho interno. Na prática, você pode pensar em cada Célula de Armazenamento Espacial nova como preenchida por blocos de ar. A primeira transferência espacial troca essa região preenchida por ar de volta para o mundo.

<Color id="RED">Depois que uma Célula de Armazenamento Espacial for usada, não é possível redefini-la, reformatá-la ou redimensioná-la. Se quiser um tamanho diferente, fabrique uma nova célula.</Color>