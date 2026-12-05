---
navigation:
  parent: /ae2_mechanics_index.md
  title: Conexões de Rede
  icon: appliedenergistics2:item.ItemMultiPart:16
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAFMQ=="}
- {type: "betterquesting", id: "tM8pT_W3RCqZNDAovERxFg=="}
---

# Conexões de Rede

Dentro da mesma Rede ME, dispositivos em diferentes áreas podem se conectar uns aos outros de várias maneiras, seja com ou sem fio.

## Conexões com Fio
- Dispositivos dentro da mesma Rede ME podem se conectar por meio de cabos para transmitir canais, ou podem transmitir canais através dos próprios dispositivos para cabos e dispositivos adjacentes. Um máximo de 8 canais pode ser transmitido por um dispositivo, o equivalente a um cabo padrão.

- Os canais podem ser transmitidos em conexões com fio usando **Túneis P2P ME**. Para mais detalhes, consulte [P2P](./p2p_tunnels.md).

- No GTNH, Escotilhas/Barramentos ME (<ItemLink id="gregtech:gt.blockmachines:2718" showIcon="left"/>, <ItemLink id="gregtech:gt.blockmachines:2717" showIcon="left"/>, <ItemLink id="gregtech:gt.blockmachines:2710" showIcon="left"/>, ou <ItemLink id="gregtech:gt.blockmachines:2713" showIcon="left"/>, etc.) podem ser alternados para o modo de conexão adjacente clicando neles com o botão direito usando uma <ItemLink id="gregtech:gt.metatool.01:26" showIcon="left"/>. Isso permite que transmitam canais para Escotilhas/Barramentos ME adjacentes, dispositivos do AE ou cabos, assim como os dispositivos do AE. Esse método de conexão também transmite no máximo 8 canais.

## Conexões Sem Fio
- O GTNH inclui o add-on AE2 Stuff, que fornece o <ItemLink id="appliedenergistics2:tile.BlockWirelessConnector" showIcon="left"/> e o <ItemLink id="appliedenergistics2:tile.BlockWirelessHub" showIcon="left"/>. Um par pode transmitir sem fio até 32 canais, mas <Color id="RED">não pode conectar entre dimensões</Color>. Eles podem ser pareados usando o <ItemLink id="appliedenergistics2:item.ToolWirelessKit" showIcon="left"/>. O primeiro é para conexões 1 para 1, enquanto o segundo pode fazer conexões 1 para vários, como os [Túneis P2P](./p2p_tunnels.md). Conectores sem fio podem sobrecarregar bastante a sua grade de energia na fase em que você estabelece uma rede ME pela primeira vez, então calcule o consumo de energia com antecedência. Para informações específicas, consulte a página do livro de missões "<QuestLink id="AAAAAAAAAAAAAAAAAAAFMQ==" />".

- O AE2 padrão oferece uma forma de conectar redes sem fio: o Anel Quântico. Cada par pode transmitir sem fio até 32 canais e <Color id="GREEN">pode conectar entre dimensões</Color>. Para detalhes, veja [Anel Quântico](./quantum_bridge.md).

- O <ItemLink id="RIO:tile.remote_interface" showIcon="left"/> é um bloco do mod RemoteIO. A Interface Remota funciona de forma semelhante a uma <ItemLink id="ThaumicTinkerer:interface" showIcon="left" />; ela pode fazer proxy remoto de um bloco, obtendo todas as funções do bloco alvo enquanto faz o proxy. Além disso, ela <Color id="GREEN">pode conectar entre dimensões</Color>. Seu custo de criação tem os maiores requisitos tecnológicos entre as soluções de rede interdimensionais, exigindo a capacidade de criar <ItemLink id="dreamcraft:CircuitIV" showIcon="left"/> e <ItemLink id="gregtech:gt.metaitem.01:32654" showIcon="left"/>.
  - Com um <ItemLink id="RIO:item.chip.location" showIcon="left"/> em mãos (durante a criação, a placa de circuito deve ser estampada como qualquer placa de circuito), clique com Shift + botão direito no Controlador ME.
  - Posicione a Interface Remota no destino, segure o Chip de Localização e clique com o botão direito no bloco de interface para carregar o alvo.
  - Clique com o botão direito na Interface Remota com um <ItemLink id="RIO:item.chip.transfer:20" showIcon="left"/> em mãos. Após essas operações, a Interface Remota pode transmitir canais.