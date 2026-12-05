---
navigation:
  parent: /ae2_mechanics_index.md
  title: Sub-redes
  icon: appliedenergistics2:item.ItemMultiPart:140
---

# Sub-redes

<GameScene width="600" height="400" zoom={4} rotateX={25} rotateY={-45}>
  <ImportStructure src="../assets/structures/subnet_demonstration.snbt" />

  <DiamondAnnotation pos="1.5 2.5 9.5" color="#00ff00">
  Transporta as saídas do montador para o barril.
  </DiamondAnnotation>

  <DiamondAnnotation pos="1.5 2.5 8.5" color="#00ff00">
  Transporta os fluidos do Super Tank superior para o inferior.
  </DiamondAnnotation>

  <DiamondAnnotation pos="1.5 2.5 7.5" color="#00ff00">
  Sub-rede P2P de redstone, transmitindo a energia do bloco de redstone \
  para a lâmpada de redstone.
  </DiamondAnnotation>

  <DiamondAnnotation pos="1.5 2.5 6.5" color="#00ff00">
  Transporta o conteúdo do barril para uma célula de anulação de itens.
  </DiamondAnnotation>

  <DiamondAnnotation pos="1.5 2.5 5.5" color="#00ff00">
  Sub-rede usando a interação Interface-Barramento de Armazenamento para \
  atuar como um sub-armazenamento local que a rede principal pode \
  acessar.
  </DiamondAnnotation>

  <DiamondAnnotation pos="2.5 0.5 3.5" color="#00ff00">
  Sub-rede de autocriação de EBF que transporta o conteúdo de um padrão \
  para as entradas do EBF, enviando de volta para a rede principal \
  pela mesma interface por onde os padrões entraram.
  </DiamondAnnotation>
</GameScene>

"Sub-rede" é um termo definido de forma bem ampla, mas pode-se dizer que uma sub-rede é qualquer [rede](./me_network_connections.md) que dá suporte à sua rede principal ou executa alguma pequena tarefa. No início, elas costumam ser pequenas o suficiente para não exigirem controladores, porém isso muda bem rápido com a introdução de multiblocks no seu sistema AE2.

Os 3 usos principais delas costumam ser:

- Restringir quais [dispositivos](./devices.md) têm acesso a qual armazenamento (por exemplo, você não quer que sua sub-rede de processamento de minérios despeje seus produtos na sua rede principal, mas ainda quer visualizá-los a partir da rede principal).
- Economizar canais na sua rede principal, como ter uma interface com padrões enviando para uma interface conectada a vários barramentos de armazenamento em várias máquinas, usando 1 canal (da rede principal) em vez de colocar uma interface em várias máquinas, usando vários canais.
- Economizar cabos densos e espaço, empacotando até 32 canais da rede principal em um único canal em uma sub-rede transportadora [P2P](./p2p_tunnels.md) para transporte eficiente de canais por longas distâncias.

Ao criar uma sub-rede, é muito importante acompanhar as [conexões de rede](./me_network_connections.md). Muitas vezes, as pessoas montam um emaranhado de interfaces, barramentos e afins e esperam que funcione como uma sub-rede quando todos os dispositivos ainda estão conectados à rede principal por meio de vários dispositivos de bloco completo.

> [!NOTE]
> Cabos de cores diferentes não têm relação com a criação de uma sub-rede, exceto pelo fato de que não se conectam entre si.

Alguns casos de uso para sub-redes são:

- <Color id="BLUE"> Abstração</Color>. Gerenciar todos os detalhes de uma operação de criação complexa a partir da sua sub-rede, de modo que, na perspectiva da sua rede principal, toda a fábrica "pareça" uma única máquina.
- <Color id="GREEN"> Paralelismo</Color>. Substituir uma máquina lenta por 10 cópias da máquina lenta. Na perspectiva da sua rede principal, nada mudou, e você nem está usando mais canais.
- <Color id="YELLOW"> Padronização de multiblocks</Color>. Enviar todos os seus ingredientes para os mesmos barramentos/escotilhas de entrada com facilidade em uma sub-rede.

Alguns exemplos incluem:

- Um barramento de importação e um barramento de armazenamento configurados para transferir itens ou fluidos de um contêiner para outro, como um duto de itens ou fluidos.
- Um plano de aniquilação e um barramento de armazenamento, de modo que o único lugar onde o plano de aniquilação pode colocar o que quebra seja o barramento de armazenamento, permitindo filtrar o plano.
- Uma interface e um plano de formação, de modo que tudo o que for inserido na interface seja empurrado para o plano de formação e posicionado/dropado no mundo.
- Um sistema de armazenamento especializado acessível a partir da rede principal por meio da interação especial de Barramento de Armazenamento na Interface, a fim de armazenar a saída de uma farm sem transbordar infinitamente o seu armazenamento principal.
- E assim por diante.

Muito útil para criar sub-redes é a <ItemLink id="appliedenergistics2:item.ItemMultiPart:140" showIcon="left" />. Ela transfere energia entre redes sem conectá-las, permitindo alimentar sub-redes sem precisar colocar aceitadores de energia e cabos de energia por toda parte.