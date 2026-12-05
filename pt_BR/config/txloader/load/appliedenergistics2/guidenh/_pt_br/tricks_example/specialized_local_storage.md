---
navigation:
  parent: ../tricks_example_index.md
  title: Armazenamento Local Especializado
  icon: appliedenergistics2:tile.BlockDrive
---

# Armazenamento Local Especializado

Utilizando um dos [comportamentos especiais da Interface](../items_blocks/interface.md#special-interactions), uma
[sub-rede](../ae2_mechanics/subnetworks.md) pode exibir o conteúdo do seu armazenamento para a rede principal, sem conseguir
ver o armazenamento da rede principal e ocupando apenas 1 [canal](../ae2_mechanics/channels.md).

Isso é útil para armazenamento local em alguma fazenda, de modo que os itens não transbordem para o seu armazenamento principal.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/local_storage.snbt" />

  <BoxAnnotation color="#dddddd" min="4 0 0" max="5 2 1">
  (1) Algum método de importação de itens (neste caso, uma interface)
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 0 0" max="4 1 1">
  (2) Drive: Possui algumas células dentro. As células devem ser filtradas para o que a fazenda produzir.
  As células podem ter Cartões de Distribuição Igualitária e Cartões de Destruição por Excesso.
  <Row><ItemImage id="appliedenergistics2:item.ItemBasicStorageCell.4k" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:69" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:68" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 0" max="4 2 0.3">
  (3) Terminal de Criação: Consegue ver o conteúdo do Drive na sub-rede, mas não o conteúdo do armazenamento da rede principal.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 0 0" max="2.3 1 1">
  (4) Interface #2: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.7 0 0" max="2 1 1">
  (5) Barramento de Armazenamento: Tem prioridade definida como maior que a do armazenamento principal e pode ser filtrado para o que a fazenda produzir.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 1 0" max="2 2 0.3">
  Terminal de Criação: Consegue ver tanto o conteúdo do armazenamento da rede principal *quanto* o da sub-rede.
  </BoxAnnotation>

  <DiamondAnnotation pos="0 0.5 0.5" color="#00ff00">
  Para a Rede Principal
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configurações

- A primeira <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) simplesmente aceita os itens da sua fazenda e os empurra para a sub-rede.
- O <ItemLink id="appliedenergistics2:tile.BlockDrive" /> (2) contém algumas [células](../items_blocks/storage_cells.md). As células devem ser
  [particionadas](../items_blocks/cell_workbench.md) para o que a fazenda produzir.
As células podem ter <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:69" />s e <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:68" />s.
- A segunda <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (4) está em sua configuração padrão.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> tem sua [prioridade](../ae2_mechanics/import_export_storage.md#storage-priority) definida como
  maior que a do armazenamento principal. Ele pode ser filtrado para o que a fazenda produzir.

## Como Funciona

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> na sub-rede mostra ao <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> na rede principal o conteúdo
do <ItemLink id="appliedenergistics2:tile.BlockDrive" />. Isso significa que o barramento de armazenamento pode puxar e empurrar itens diretamente das células no drive.
- O barramento de armazenamento é definido com alta [prioridade](../ae2_mechanics/import_export_storage.md#storage-priority) para que os itens sejam colocados
  preferencialmente de volta na sub-rede em vez de no seu armazenamento principal.
- É importante notar que, se as células na sub-rede encherem, os itens não transbordarão para a rede principal. Se a fazenda for do tipo
que quebra ao entupir, <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:68" />s podem ser usados para deletar os itens excedentes. 
- Se a fazenda produzir múltiplos itens, <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:69" />s podem impedir que um único item preencha todas as células
e impeça o armazenamento dos outros itens.