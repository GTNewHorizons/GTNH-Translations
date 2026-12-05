---
navigation:
  parent: /ae2_mechanics_index.md
  title: Interações de Rede
  icon: appliedenergistics2:item.ItemMultiPart:16
---

# Interações de Rede

# Redes ME Independentes
No AE2 padrão, uma Rede ME é um grupo de dispositivos conectados por [cabos](./channels.md) e outras peças que transportam canais. Na teoria, até mesmo um único cabo pode ser uma rede.

A característica que define uma Rede ME é que todos os seus cabos e dispositivos obtêm [canais](./channels.md) do mesmo conjunto de controladores.

A partir disso, você pode deduzir que redes que não estão conectadas umas às outras por meio de cabos ou dispositivos que transportam canais não transmitem canais entre si e, portanto, podem ser tratadas como Redes ME independentes.

- Naturalmente, duas redes fisicamente distantes e não conectadas via [Conectores Sem Fio](../items_blocks/wireless_connectors.md) ou um [Anel Quântico](./quantum_bridge.md) são independentes.
- Duas Redes ME conectadas apenas por <ItemLink id="appliedenergistics2:item.ItemMultiPart:140" showIcon="left"/> ou <ItemLink id="appliedenergistics2:item.ItemMultiPart:120" showIcon="left"/> também são tratadas como redes independentes. A Fibra de Quartzo transmite energia, mas não canais, enquanto as Âncoras de Cabo não transmitem nem energia nem canais e são usadas apenas para separar cabos adjacentes. Cabos de cores diferentes também não se conectam entre si; veja [Canais](./channels.md) para mais detalhes.

# Interação Entre Redes
As redes não são apenas independentes. Elas também podem interagir umas com as outras, e essas interações podem ser bem flexíveis. Elas são a base da maioria dos sistemas de automação do AE2. De modo geral, contanto que duas Redes ME independentes afetem uma à outra, isso pode ser considerado uma interação de rede. Usar um túnel P2P ME para transmitir canais em [P2P](./p2p_tunnels.md) é um exemplo.

> Veja também: [Sub-redes](./subnetworks.md)

A interação entre Redes ME depende principalmente de [Interfaces](../items_blocks/interface.md) e [Barramentos de Armazenamento](../items_blocks/storage_bus.md), cujo comportamento dá às diferentes redes papéis distintos.

## Interação de Leitura Típica

Duas Redes ME geralmente têm uma estrutura como esta:

<GameScene zoom="4" width="400" rotateY={0} rotateX={0}>
  <ImportStructure src="../assets/structures/network_interaction_basic_interacton.snbt" />
</GameScene>

Por causa de como Interfaces e Barramentos de Armazenamento funcionam, a rede azul geralmente é o lado que está sendo acessado, enquanto a rede branca geralmente é o lado que está acessando. Nessa configuração, a rede azul é tratada pela rede branca como um grande "contêiner", e a rede branca pode [ler ou escrever](./import_export_storage.md) nela.

## Interação Aninhada
A estrutura acima pode ser aninhada em várias camadas. Porém, esse arranjo tem um conjunto restrito de casos de uso práticos, e o uso descuidado pode consumir uma quantidade muito grande de recursos de hardware.

<GameScene zoom="3" width="400" rotateY={0} rotateX={0}>
  <ImportStructure src="../assets/structures/network_interaction_nesting_interacton.snbt" />
</GameScene>

## Leitura Mútua
Se duas redes puderem ler o conteúdo uma da outra por meio de Barramentos de Armazenamento, então essas duas Redes ME estão lendo mutuamente uma à outra. Em alguns casos, isso é uma solução alternativa técnica para uma necessidade especial, mas na maioria das vezes apenas causa confusão no armazenamento e pode prejudicar gravemente o desempenho do jogo.

<GameScene zoom="3" width="400" rotateY={0} rotateX={0}>
  <ImportStructure src="../assets/structures/network_interaction_network_read.snbt" />
</GameScene>