---
navigation:
  title: Túneis P2P
  parent: /ae2_mechanics_index.md
  icon: appliedenergistics2:item.ItemMultiPart:460

item_ids:
- appliedenergistics2:item.ItemMultiPart:460
- appliedenergistics2:item.ItemMultiPart:461
- appliedenergistics2:item.ItemMultiPart:462
- appliedenergistics2:item.ItemMultiPart:463
- appliedenergistics2:item.ItemMultiPart:466
- appliedenergistics2:item.ItemMultiPart:467
- appliedenergistics2:item.ItemMultiPart:468
- appliedenergistics2:item.ItemMultiPart:470
- appliedenergistics2:item.ItemMultiPart:471
- appliedenergistics2:item.ItemMultiPart:472
- ae2fc:part_fluid_p2p_interface

bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAAyw=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAFMw=="}
- {type: "betterquesting", id: "_bEWg1FHSmKu9MNhlbDlwA=="}
- {type: "betterquesting", id: "mk3rQ7LUQjC96FsFvDedKA=="}
---

# Túneis P2P

<GameScene zoom="4" width="300" height="200" interactive={false} allowLayerSlider={false}>
  <ImportStructure src="../assets/structures/p2p_tunnels.snbt" />
  <IsometricCamera yaw="180" pitch="0" />
</GameScene>

Túneis P2P são uma forma de mover coisas como itens, fluidos, sinais de redstone, energia, luz e [canais](../ae2_mechanics/channels.md) por uma rede sem que interajam diretamente com ela. No GTNH, você também pode usá-los para paralelizar padrões. Existem muitas variantes de túnel P2P, mas cada uma transporta apenas o seu tipo específico. Na prática, eles funcionam como portais que conectam diretamente duas faces de bloco à distância. Eles não são bidirecionais; existem entradas e saídas definidas.

![Portal](../assets/images/p2p_portal.png)

# <ItemLink id="appliedenergistics2:item.ItemMultiPart:460" showIcon="left"/>

O Túnel P2P ME é um Túnel P2P que transmite canais AE. Ele permite transmitir até 32 canais para todas as saídas (todas as saídas compartilham os canais da entrada). Diferente de outros Túneis P2P, o próprio Túnel P2P ME precisa operar em uma Rede ME separada da rede que está sendo transmitida.

## Caso de Uso Simples para Túneis P2P ME

Neste exemplo, a pequena rede AE independente amarela sem controlador transfere os 32 canais do controlador da esquerda para a direita. Aqui, cada terminal ME usa um canal.
  <GameScene zoom="4"  width="400">
    <ImportStructure src="../assets/structures/p2p_me.snbt" />
    <IsometricCamera yaw="-60" pitch="30" />
  </GameScene>

## Caso de Uso em Escala para Túneis P2P ME
  
  Neste exemplo, a rede ME independente amarela com controlador é dedicada a transmitir canais ME. O P2P pode ser transmitido por cabos ou por Anéis Quânticos.

<GameScene zoom="3"  width="400">
  <ImportStructure src="../assets/structures/compact_p2p_me.snbt" />
  <IsometricCamera yaw="-60" pitch="30" />
</GameScene>
  
Para outro exemplo, incluindo o uso com [Anéis Quânticos](quantum_bridge.md), veja o diagrama de rede a seguir:

  ![P2P e pontes quânticas](../assets/images/p2p_quantum_network.png)


## Tipos de Túnel P2P e Sintonização

Existem muitos tipos de túnel P2P. Apenas o túnel P2P ME pode ser criado diretamente; os outros são feitos clicando com o botão direito em outros túneis P2P com determinados itens:
- Túnel P2P - ME: Clique com o botão direito usando qualquer [Cabo ME](../items_blocks/cables.md) para converter.
- Túnel P2P - Redstone: Clique com o botão direito usando qualquer componente de redstone para converter.
- Túnel P2P - Item: Clique com o botão direito usando um baú para converter.
- Túnel P2P - Fluido: Clique com o botão direito usando um balde, garrafa d'água ou qualquer <ItemImage id="EnderIO:itemLiquidConduit:0" label="right"/> para converter.
- Túnel P2P - RF: Clique com o botão direito usando qualquer <ItemImage id="EnderIO:itemPowerConduit:0" label="right"/> para converter.
- Túnel P2P - Luz: Clique com o botão direito usando uma tocha ou pedra luminosa para converter.
- Túnel P2P - OC: Clique com o botão direito usando um <ItemImage id="OpenComputers:cable" label="right"/> para converter.
- Túnel P2P - Som: Clique com o botão direito usando um Bloco de Nota para converter.
- Túnel P2P - GT EU: Clique com o botão direito usando qualquer Fio GT ou Cabo GT para converter.
- Túnel P2P - Interface ME, <br><RecipesFor id="appliedenergistics2:item.ItemMultiPart:471" />
- Túnel P2P - Interface Dupla ME, <br><RecipesFor id="ae2fc:part_fluid_p2p_interface" />

O uso e as características dessas variantes de P2P são basicamente os mesmos do Túnel P2P ME, <Color id="YELLOW">mas alguns tipos de túnel têm particularidades</Color>:

- Túneis P2P do tipo logístico tentarão ao máximo **distribuir uniformemente** a entrada entre todas as saídas.
- Túneis P2P de Item e Fluido não possuem empurrar ou puxar embutidos. Apenas conectar ambas as pontas com um Túnel P2P não transportará o conteúdo; você deve fornecer uma força de empurrar na extremidade de entrada (como um funil, bomba elétrica etc.) ou uma força de puxar na extremidade de saída para que o conteúdo seja transferido.
- Túneis P2P de Fluido podem transferir de forma bidirecional, mas ainda só pode haver uma entrada.
- Usar o Túnel P2P de GT EU extrai indiretamente uma taxa de 5% de tensão por ampere de corrente na saída, de forma semelhante aos Túneis P2P de Energia modernos. Por exemplo, se a entrada for 8192V 16A, a saída correspondente será 7782V 16A.

## <ItemLink id="appliedenergistics2:item.ItemMultiPart:471" showIcon="left"/> e <ItemLink id="ae2fc:part_fluid_p2p_interface" showIcon="left"/>
Estes são dois novos Túneis P2P adicionados pelo GTNH. Eles não são usados para transmissão, mas sim, assim como a Interface/Interface Dupla, são usados para enviar materiais de padrões. Portanto, o uso marcado em vermelho na cena abaixo é inválido; padrões não podem ser transmitidos pelo Túnel P2P - Interface/Interface Dupla para as extremidades de saída. Em vez disso, eles devem ser posicionados na **extremidade de entrada**. Atualmente, tanto a extremidade de entrada quanto a de saída podem enviar materiais de padrões para blocos adjacentes. Se uma porta ficar voltada diretamente para um bloco que não pode aceitar materiais, ela será ignorada. Cada painel possui as funções básicas de uma [Interface](../items_blocks/interface.md) / [Interface Dupla](../items_blocks/interface.md). O modo de bloqueio de cada Túnel P2P - Interface/Interface Dupla deve ser configurado individualmente, um por um. Cada Túnel P2P - Interface/Interface Dupla contém na prática os mesmos padrões que a extremidade de entrada.

Ao usá-los, você só precisa colocar o padrão na extremidade de entrada para paralelizar os materiais do padrão, alcançando paralelismo físico.

  <GameScene zoom="3" showBackground={false} width="400" height="200">
    <ImportStructure src="../assets/structures/p2p_interface.snbt" />
    <TextAnnotation pos="0.5 2 5.5" color="#ff0000" text="Colocar padrões nesta interface não funcionará corretamente."/>
    <TextAnnotation pos="4.5 1.7 5" color="#00ff00" text="Coloque padrões nesta extremidade de entrada para enviar materiais às portas disponíveis." maxWidth="180"/>
  </GameScene>

# Aninhamento
No entanto, você não pode usar isso para enviar canais infinitos por um único cabo. O canal de um túnel P2P ME não passará por outro túnel P2P ME, então você não pode aninhá-los recursivamente. Observe como a camada externa de túneis P2P ME nos cabos vermelhos está offline. Note que isso se aplica apenas a túneis P2P ME; outros tipos de túnel P2P podem passar por um túnel P2P ME, como visto pelos túneis P2P de Redstone funcionando normalmente.

<GameScene zoom="3" width="600" height="300" align="center" allowLayerSlider={false} >
    <ImportStructure src="../assets/structures/p2p_nesting_mechanics.snbt" />
    <ImportPonder src="../assets/ponder/p2p_nesting.json" />
</GameScene>

# Vinculação

As extremidades de uma conexão de túnel P2P podem ser vinculadas usando um <ItemLink id="appliedenergistics2:item.ToolMemoryCard" showIcon="left"/>. O túnel em que você clicar com Shift + botão direito será a entrada e o túnel em que você clicar com o botão direito será a saída. Você pode ter várias saídas, mas com túneis P2P ME, os canais que fluem na entrada serão divididos entre as saídas, então não é possível duplicar canais.

# Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:460" />