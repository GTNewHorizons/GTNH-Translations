---
navigation:
  parent: /ae2_mechanics_index.md
  title: Anel Quântico
  icon: appliedenergistics2:tile.BlockQuantumLinkChamber
item_ids:
- appliedenergistics2:tile.BlockQuantumRing
- appliedenergistics2:tile.BlockQuantumLinkChamber
---
# Anel Quântico

O Anel Quântico é a solução padrão do AE2 para transmitir canais sem fio. Ele não apenas suporta a transmissão de canais sem fio, mas também pode conectar entre dimensões. Seu consumo de energia é relativamente alto para um componente do AE2, o que pode sobrecarregar a sua grade de energia durante o tier de voltagem em que você desbloqueia o sistema AE pela primeira vez, então calcule suas necessidades de energia com antecedência.

Como referência, cada par de Anéis Quânticos consome cerca de 1000 EU/t.

# Singularidade Emaranhada Quântica
Uma <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:48" showIcon="left" /> é criada dividindo uma <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:47" showIcon="left" />. Elas possuem dados NBT únicos que podem ser usados para conectar um par de Anéis Quânticos.

Como resultado, Singularidades Emaranhadas Quânticas obtidas diretamente do modo Criativo não têm efeito porque não possuem dados NBT pareados válidos.

Para obter Singularidades Emaranhadas Quânticas, você deve primeiro alternar um <ItemLink id="appliedenergistics2:tile.BlockCondenser" showIcon="left" /> para o modo de saída de Singularidade e preencher uma <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:38" showIcon="left" />. Após obter uma singularidade, jogue-a no chão junto com uma Poeira de Pérola do Ender e acione uma explosão por perto. A explosão gerará um conjunto mutuamente pareado de Singularidades Emaranhadas Quânticas. Você pode renomeá-las usando uma bigorna para distinguir entre diferentes sistemas de Anel Quântico e evitar confusão.

Observe que explosivos ainda causarão dano e destruição de terreno, portanto fique longe de áreas importantes. Se você não quiser destruir uma grande área de terreno, o AE2 também fornece o <ItemLink id="appliedenergistics2:tile.BlockTinyTNT" showIcon="left" /> para criar singularidades emaranhadas. Ele destrói apenas uma área bem pequena de terreno e não causa dano.

# Estrutura Multiblock
O Anel Quântico é uma estrutura multiblock composta por <ItemLink id="appliedenergistics2:tile.BlockQuantumRing" showIcon="left" /> e <ItemLink id="appliedenergistics2:tile.BlockQuantumLinkChamber" showIcon="left" />. Um sistema operacional de transmissão por Anel Quântico consiste em um par dessas estruturas multiblock. Assim que as estruturas estiverem formadas, você pode conectar os dois Anéis Quânticos fornecendo energia suficiente para cada um e colocando uma Singularidade Emaranhada Quântica de um conjunto pareado em cada Câmara de Ligação Quântica.

Normalmente, um dos Anéis Quânticos de um par fica localizado bem longe. Para manter o sistema funcionando, você deve manter os chunks onde ambos os Anéis Quânticos estão localizados carregados e manter o fornecimento de energia em ambos os lados simultaneamente. Anéis Quânticos formados e vinculados com sucesso podem puxar energia diretamente da Rede ME, mas, para reduzir oscilações no carregamento de chunks e no fornecimento de energia causadas por servidores multiplayer ou outros motivos, certifique-se de fornecer uma fonte de energia dedicada e independente para o Anel Quântico remoto. Você pode usar uma <ItemLink id="appliedenergistics2:tile.BlockEnergyCell" showIcon="left" />, <ItemLink id="appliedenergistics2:tile.BlockDenseEnergyCell" showIcon="left" /> ou <ItemLink id="appliedenergistics2:tile.BlockCreativeEnergyCell" showIcon="left" />. Você também pode conectar diretamente um pequeno gerador do GT, mas a saída de energia dele deve ser grande o suficiente para sustentar a sequência de inicialização do Anel Quântico até que ele ligue com sucesso e passe a puxar energia da Rede ME.

Para o Anel Quântico, apenas o bloco central em cada lado pode se conectar a [cabos](../items_blocks/cables.md). Um par de Anéis Quânticos pode transmitir no máximo 32 canais.

<GameScene zoom="3" width="600">
  <ImportStructure src="../assets/structures/quantum_bridge.snbt" />
</GameScene>