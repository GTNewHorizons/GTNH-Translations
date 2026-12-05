---
navigation:
  parent: /ae2_mechanics_index.md
  title: Energia
  icon: appliedenergistics2:tile.BlockDenseEnergyCell
item_ids:
- appliedenergistics2:tile.BlockEnergyCell
- appliedenergistics2:tile.BlockDenseEnergyCell
- appliedenergistics2:tile.BlockCreativeEnergyCell
---

# Energia

## Buffer de Energia

Redes ME precisam de energia para funcionar. A rede inteira compartilha um único buffer de energia. Os dispositivos do AE, bem como a inserção e extração de itens, consomem energia diretamente desse reservatório compartilhado, enquanto <ItemLink id="appliedenergistics2:tile.BlockVibrationChamber" showIcon="left" />, <ItemLink id="appliedenergistics2:tile.BlockEnergyAcceptor" showIcon="left" /> e <ItemLink id="appliedenergistics2:tile.BlockController" showIcon="left" /> fornecem energia para ele. Você pode clicar com o botão direito em qualquer lugar da rede com uma <ItemLink id="appliedenergistics2:item.ToolNetworkTool" showIcon="left" /> para inspecionar suas estatísticas de energia.

Como o armazenamento e a distribuição são gerenciados no nível da rede, não há na prática um limite de taxa de transferência dentro da própria rede. Os dispositivos podem consumir o quanto precisarem, e os Aceitadores de Energia podem inserir energia tão rápido quanto a rede puder armazenar. O limite real é a sua capacidade total de armazenamento. Você pode expandir esse buffer compartilhado com [Células de Energia](../items_blocks/energy_cells.md).

## Aceitação de Energia

<Row>
  <BlockImage id="appliedenergistics2:tile.BlockEnergyAcceptor" meta="0" nbt='{inv:{},orientation_up:"UP",id:"BlockEnergyAcceptor",orientation_forward:"EAST",internalCurrentPower:0.0d}' scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockController" meta="1" nbt='{inv:{},proxy:{p:0,g:6L,k:-1L},orientation_up:"UP",id:"BlockController",orientation_forward:"EAST",internalCurrentPower:0.0d}' scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockCreativeEnergyController" meta="1" nbt='{inv:{},proxy:{p:0,g:11L,k:-1L},orientation_up:"UP",id:"BlockCreativeEnergyController",orientation_forward:"EAST",internalCurrentPower:"9.22337203685477E14d"}' scale="4" />

   <BlockImage id="appliedenergistics2:tile.BlockCableBus" nbt='{__guidenh_encoded_keys_v1:[0:{v:{id:"appliedenergistics2:item.ItemMultiPart",Count:1b,Damage:36s},k:"def:6"},1:{v:{id:"appliedenergistics2:item.ItemMultiPart",Count:1b,Damage:690s},k:"def:1"},2:{v:{},k:"extra:6"},3:{v:{},k:"extra:1"}],id:"BlockCableBus",hasRedstone:2}' scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockVibrationChamber" meta="0" nbt='{inv:{item0:{}},proxy:{p:0,g:12L,k:-1L},burnSpeed:100,orientation_up:"UP",burnTime:0.0d,id:"BlockVibrationChamber",maxBurnTime:0.0d,orientation_forward:"NORTH"}' scale="4" />
</Row>

O AE2 não usa FE, RF ou EU internamente. Em vez disso, ele converte esses sistemas de energia em sua própria unidade, o AE. Essa conversão é de mão única; no GTNH, você não pode converter AE de volta em EU. Energia externa pode ser convertida em AE por meio de <ItemLink id="appliedenergistics2:tile.BlockEnergyAcceptor" showIcon="left" /> e <ItemLink id="appliedenergistics2:tile.BlockController" showIcon="left" />, embora as faces do controlador geralmente sejam mais bem aproveitadas para [canais](./channels.md). Além de aceitar energia externa, você também pode usar <ItemLink id="appliedenergistics2:item.ItemMultiPart:690" showIcon="left" /> e <ItemLink id="appliedenergistics2:tile.BlockCreativeEnergyController" showIcon="left" /> para obter AE praticamente ilimitado.

<GameScene zoom="3" rotateY={200} width="400">
    <ImportStructure src="../assets/structures/energy_receive.snbt" />
</GameScene>
Energia também pode ser gerada pela <ItemLink id="appliedenergistics2:tile.BlockVibrationChamber" showIcon="left" />, mas o AE2 é projetado principalmente para trabalhar junto a mods tecnológicos com geração de energia muito superior, como GregTech ou IndustrialCraft 2.

Por esse motivo, ao planejar a infraestrutura de energia da sua base, geralmente é melhor pensar na rede AE2 como um único multiblock grande que consome energia.

As taxas de conversão são:

-   2 FE/RF = 1 AE
-   1 EU  = 2 AE

## Armazenamento de Energia

<Row>
  <BlockImage id="appliedenergistics2:tile.BlockEnergyCell" meta="7" nbt='{proxy:{p:0,g:14L,k:-1L},id:"BlockEnergyCell",internalCurrentPower:200000.0d}' scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockDenseEnergyCell" meta="7" nbt='{proxy:{p:0,g:15L,k:-1L},id:"BlockDenseEnergyCell",internalCurrentPower:1600000.0d}' scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockCreativeEnergyCell" scale="4" />
</Row>

Por motivos óbvios, uma rede não pode aceitar ou consumir mais energia em um tick do que consegue armazenar. Se uma rede só consegue armazenar 800 AE, então seus dispositivos só podem usar no máximo 800 AE nesse tick, e um Aceitador de Energia só pode inserir no máximo 800 AE nesse tick.

Essa é uma causa comum de comportamentos estranhos. Por exemplo, se você construir uma rede minúscula com apenas um Aceitador de Energia, uma Unidade ME, um Terminal e alguns dispositivos, e tentar despejar um inventário cheio de pedra nela, a rede pode não ter energia suficiente em buffer para lidar com toda essa inserção em um tick. Parte da pedra falhará ao ser inserida, a rede ficará sem energia e poderá reiniciar.

Isso fica especialmente evidente ao usar [E/S Espacial](./spatial_io.md), pois iniciar uma configuração de [Pilone Espacial](../items_blocks/spatial_pylon.md) exige uma quantidade muito grande de energia em buffer. A solução é adicionar Células de Energia.

- Cada cabo, dispositivo ou peça na rede fornece um buffer embutido de 25 AE.

- <ItemLink id="appliedenergistics2:tile.BlockController" showIcon="left" /> possui um pequeno buffer interno de 8.000 AE.

- <ItemLink id="appliedenergistics2:tile.BlockEnergyCell" showIcon="left" /> armazena 200.000 AE. Para a maioria dos casos de uso, apenas uma é suficiente para absorver picos comuns de energia da rede.

- <ItemLink id="appliedenergistics2:tile.BlockDenseEnergyCell" showIcon="left" /> armazena 1.600.000 AE. É útil quando você quer rodar uma rede com energia armazenada ou lidar com o alto consumo de pico de grandes sistemas de [E/S Espacial](./spatial_io.md).

- <ItemLink id="appliedenergistics2:tile.BlockCreativeEnergyCell" showIcon="left" /> é um item de fim de jogo do tier UHV que fornece energia ilimitada.

- <ItemLink id="appliedenergistics2:tile.BlockCreativeEnergyController" showIcon="left" /> é o Controlador ME definitivo, combinando um <ItemLink id="appliedenergistics2:tile.BlockController" showIcon="left" /> e uma <ItemLink id="appliedenergistics2:tile.BlockCreativeEnergyCell" showIcon="left" /> em um único bloco.