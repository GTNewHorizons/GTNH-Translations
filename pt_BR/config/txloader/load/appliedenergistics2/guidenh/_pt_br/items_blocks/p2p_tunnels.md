---
navigation:
  parent: /items_blocks_index.md
  title: Túneis P2P
  icon: appliedenergistics2:item.ItemMultiPart:460
categories:
- devices
---

# Túneis Ponto a Ponto

O uso e o comportamento dos túneis P2P são descritos em [Mecânicas do AE2 - Túneis P2P](../ae2_mechanics/p2p_tunnels.md).

<Row>
<ItemImage id="appliedenergistics2:item.ItemMultiPart:460" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:461" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:462" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:463" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:466" scale="4" />
</Row>
<Row>
<ItemImage id="appliedenergistics2:item.ItemMultiPart:467" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:468" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:470" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:471" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:472" scale="4" />
</Row>

Os túneis P2P transferem itens, fluidos, sinais de redstone, energia, luz e [canais](../ae2_mechanics/channels.md) através de uma rede sem interagir diretamente com ela. Cada variante transporta um tipo de coisa. Eles funcionam como portais conectando duas faces de bloco à distância, com extremidades de entrada e saída definidas em vez de uma conexão bidirecional.

![Portal](../assets/images/p2p_portal.png)

Por exemplo, um funil voltado para um túnel P2P de Itens comporta-se como se estivesse conectado diretamente ao barril na outra extremidade. Dois barris um ao lado do outro não transferem itens pelo túnel.

<GameScene width="300" height="200" zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/p2p_hopper_barrel.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene width="300" height="200" zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/p2p_barrel_barrel.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Tipos e Sintonia

<GameScene width="400" zoom="6" showBackground={false}>
  <ImportStructure src="../assets/structures/p2p_tunnels.snbt" />
  <IsometricCamera yaw="180" pitch="0" />
</GameScene>

Todos os túneis P2P ME podem ser fabricados diretamente. Especificamente, clique com o botão direito em qualquer túnel P2P com o item apropriado para sintonizá-lo:

- P2P ME: qualquer [cabo](cables.md)
- P2P de Redstone: um componente de redstone
- P2P de Itens: um baú ou funil
- P2P de Fluidos: um balde de ferro ou frasco de vidro
- P2P de Energia: um contêiner de energia
- P2P de Luz: uma tocha ou pedra luminosa

Canais de P2P ME não podem passar por outro túnel P2P ME. Túneis P2P de Energia efetivamente cobram 2,5% da FE/E transportada por meio de seu próprio consumo de [energia](../ae2_mechanics/energy.md).

## Usos Comuns

Os túneis P2P ME são comumente usados para transportar muitos [canais](../ae2_mechanics/channels.md) com eficiência. Oito túneis de entrada podem levar 256 (8 x 32) canais de um controlador e oito túneis de saída podem entregá-los em outro lugar, enquanto cada extremidade consome apenas um canal. Como os túneis podem ser colocados em uma [sub-rede](../ae2_mechanics/subnetworks.md) dedicada, eles não precisam consumir canais na rede principal.

<GameScene width="350" height="300" zoom="2.5" interactive={true}>
  <ImportStructure src="../assets/structures/p2p_compact_channels.snbt" />
  <IsometricCamera yaw="120" pitch="30" />
</GameScene>

## Aninhamento

Canais de P2P ME não podem passar por outros túneis P2P ME, então eles não podem ser aninhados indefinidamente. Outros tipos de túneis podem passar por túneis P2P ME; por exemplo, um túnel P2P de redstone na mesma disposição ainda pode funcionar.

<GameScene width="350" height="300" zoom="3" showBackground={false}>
  <ImportStructure src="../assets/structures/p2p_nesting.snbt" />
  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

## Vinculação

<GameScene zoom="6" showBackground={false}>
  <ImportStructure src="../assets/structures/p2p_linking_frequency.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Use um <ItemLink id="appliedenergistics2:item.ToolMemoryCard" /> para vincular túneis P2P. A frequência de conexão é exibida como uma matriz de cores 2x2 na parte traseira de cada túnel.

- Clique com o botão direito enquanto segura Shift em um túnel para gerar uma nova frequência.
- Clique com o botão direito para colar configurações, um cartão de melhoria ou uma frequência.

O túnel clicado com o botão direito segurando Shift é a entrada; o túnel clicado com o botão direito é a saída. Múltiplas saídas são permitidas, mas os canais de P2P ME são divididos entre elas em vez de serem copiados para cada saída.

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:460" />

# Túneis P2P
Para o uso e comportamento dos Túneis P2P, consulte [Mecânicas do AE2 - Túneis P2P](../ae2_mechanics/p2p_tunnels.md).