---
navigation:
  parent: ../tricks_example_index.md
  title: Esvaziador ou Preenchedor de Células
  icon: appliedenergistics2:tile.BlockIOPort
---

# Esvaziador ou Preenchedor de Células

Alguém pode perguntar: "Como faço para esvaziar rapidamente uma célula em um baú, conjunto de gavetas ou mochila, ou, inversamente, preencher uma célula a partir deles?"

A resposta é o uso de uma <ItemLink id="appliedenergistics2:tile.BlockIOPort" /> e de alguma sub-rede para restringir onde ela pode colocar os itens ou de onde pode puxá-los.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/cell_dumper_filler.snbt" />

  <BoxAnnotation color="#dddddd" min="1 1 0" max="2 2 1">
  (1) Porta de E/S: Pode ser definida como "Transferir dados para a Rede" ou "Transferir dados para a Célula de Armazenamento" usando o botão de seta
  no meio da interface gráfica. Possui 3 Cartões de Aceleração.
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0.7 0" max="1 1 1">
  (2) Barramento de Armazenamento: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="0 1 0" max="1 2 1">
  Coloque o que você quiser preencher ou esvaziar aqui.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 0.35 0.35" max="2.3 0.65 0.65">
  Fibra de Quartzo: Necessária apenas se a fonte de energia for outra rede.
  </BoxAnnotation>

  <DiamondAnnotation pos="3 0.5 0.5" color="#00ff00">
  Para alguma fonte de energia, como outra rede ou um aceitador de energia.
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configurações

- A <ItemLink id="appliedenergistics2:tile.BlockIOPort" /> (1) pode ser definida como "Transferir dados para a Rede" ou "Transferir dados para a Célula de Armazenamento" usando o botão de seta
  no meio da interface gráfica. Ela possui 3 cartões de aceleração para velocidade máxima.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (2) está em sua configuração padrão.

## Como Funciona

### No Modo "Transferir Para a Rede"

1. A <ItemLink id="appliedenergistics2:tile.BlockIOPort" /> tenta despejar o conteúdo da [célula de armazenamento](../items_blocks/storage_cells.md) inserida
    no [armazenamento da rede](../ae2_mechanics/import_export_storage.md).
2. O único armazenamento na sub-rede é o <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />, que armazena os itens, fluidos, etc. no que
    você colocar na frente dele.
- A <ItemLink id="appliedenergistics2:tile.BlockEnergyCell" /> fornece um buffer de [energia](../ae2_mechanics/energy.md) grande o suficiente para que a rede não
    fique sem energia devido ao consumo de transferir tantos itens por tick de jogo.

### No Modo "Transferir Para a Célula de Armazenamento"

1. A <ItemLink id="appliedenergistics2:tile.BlockIOPort" /> tenta despejar o conteúdo do [armazenamento da rede](../ae2_mechanics/import_export_storage.md)
   na [célula de armazenamento](../items_blocks/storage_cells.md) inserida.
2. O único armazenamento na sub-rede é o <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />, que puxa os itens, fluidos, etc. do que
   você colocar na frente dele.
- A <ItemLink id="appliedenergistics2:tile.BlockEnergyCell" /> fornece um buffer de [energia](../ae2_mechanics/energy.md) grande o suficiente para que a rede não
  fique sem energia devido ao consumo de transferir tantos itens por tick de jogo.