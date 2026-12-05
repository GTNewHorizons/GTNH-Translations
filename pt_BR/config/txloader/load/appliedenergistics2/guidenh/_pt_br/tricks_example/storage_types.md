---
navigation:
  parent: ../tricks_example_index.md
  title: Tipos de Armazenamento e Organização da Rede
  icon: appliedenergistics2:tile.BlockDrive
---

# Tipos de Armazenamento e Como Manter Sua Rede Organizada

Usando filtros, [partições](../items_blocks/cell_workbench.md) e [prioridade de armazenamento](../ae2_mechanics/import_export_storage.md#storage-priority), você pode configurar vários níveis de armazenamento para diferentes tipos de itens.

Os tipos de armazenamento costumam ser:
- Armazenamento geral, para todas as coisas variadas das quais você tem de algumas unidades a alguns milhares. Isso usa [células](../items_blocks/storage_cells.md) pequenas, como 4k ou 16k.
- Armazenamento em massa, para tudo o que você tem em quantidades maiores que alguns milhares, como pedregulho ou ferro. Isso usa células grandes, como 256k ou células do addon MEGA.
- Armazenamento local em fazendas, conforme descrito em [Armazenamento Local Especializado](specialized_local_storage.md). Os exemplos de fazenda de Certus dependem de Budding Certus de versões mais altas e não são migrados para o 1.7.10.

As prioridades são configuradas de modo que, quando os itens entram na rede principal, o sistema tenta primeiro armazená-los no armazenamento especializado em massa ou local e, se isso não puder ser feito (devido a filtros e partições), coloca os itens no armazenamento geral. Isso significa que os itens NÃO SE MOVERÃO ATIVAMENTE de um armazenamento para o outro, mas vão "migrar" conforme entram e saem da rede. Para mover itens ativamente, use uma <ItemLink id="appliedenergistics2:tile.BlockIOPort" />.

<GameScene zoom="3" interactive={true}>
  <ImportStructure src="../assets/structures/network_storage_types.snbt" />

  <BoxAnnotation color="#33dd33" min="0 0 4" max="1 1.3 5">
  Armazenamento em Massa. Neste caso, um barramento de armazenamento filtrado em um armazenamento de grande capacidade, como um baú de gavetas (drawer). Este barramento de armazenamento está filtrado para carvão. Ele tem alta prioridade para que, sempre que carvão entrar na rede, ele vá para este barramento de armazenamento, e sempre que carvão for retirado da rede, ele seja retirado de *qualquer lugar exceto daqui*, de modo que o carvão "migre" para esta gaveta.

  OBSERVAÇÃO IMPORTANTE: Inventários grandes e otimizados, como gavetas, são bons para isso, mas inventários grandes *não* otimizados com muitos slots, como baús colossais, têm péssimo desempenho quando usados com barramentos de armazenamento.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="2 0 4" max="3 1 5">
  Armazenamento em Massa. Neste caso, uma célula de 256k particionada em um drive com alta prioridade. Esta célula está particionada para pedregulho e ferro. Ela possui um Cartão de Distribuição Igualitária, para que não seja preenchida completamente com pedregulho, deixando sem espaço para ferro. O drive tem alta prioridade para que, sempre que pedregulho ou ferro entrarem na rede, eles vão para este barramento de armazenamento, e sempre que pedregulho ou ferro forem retirados da rede, eles sejam retirados de *qualquer lugar exceto daqui*, de modo que pedregulho e ferro "migrem" para esta célula.
  </BoxAnnotation>

  <BoxAnnotation color="#33dddd" min="4 0 4" max="5 1 5">
  Armazenamento Geral. Neste caso, um drive cheio de células de 16k. Estas células não são particionadas. O drive tem prioridade neutra (neste caso, 0) para que, sempre que algo entrar na rede, vá primeiro para o armazenamento especializado em massa ou local, e sempre que algo for retirado da rede, seja retirado daqui primeiro, de modo que os itens que têm armazenamento especializado "migrem" naturalmente para fora do armazenamento geral.
  </BoxAnnotation>

  <BoxAnnotation color="#88ff88" min="7 0 4" max="8 1 5">
  Esta Porta de E/S desempenha um papel importante para manter a rede organizada. Como a prioridade de armazenamento não move itens *ativamente*, as células usadas no Armazenamento Geral devem ser periodicamente "embaralhadas" por uma Porta de E/S para mover os itens que têm lugar no armazenamento especializado para esse armazenamento especializado. Isso "desfragmenta" o armazenamento, garantindo que as coisas não fiquem guardadas em vários lugares.
  </BoxAnnotation>

  <BoxAnnotation color="#dd3333" min="10 0 1" max="11 1 2">
  Armazenamento Local em uma fazenda de monstros. Este drive tem células particionadas para os drops que você quer manter, como ossos e flechas. O drive em si não recebe prioridade, porque o que afeta a prioridade é o barramento de armazenamento que acessa a sub-rede a partir da rede principal. As células têm cartões de distribuição igualitária e cartões de destruição por excesso.
  </BoxAnnotation>

  <BoxAnnotation color="#dd3333" min="9 1 1" max="10 2.3 2">
  Armazenamento Local em uma fazenda de monstros. Esta configuração de barramento de armazenamento e interface permite que a rede principal acesse o armazenamento desta sub-rede. O barramento de armazenamento recebe alta prioridade e é filtrado para as coisas armazenadas nas células da sub-rede.

  IMPORTANTE: Devido à configuração de descarte na sub-rede, certifique-se de filtrar este barramento de armazenamento ou ele começará a descartar *absolutamente todo item, fluido, etc. que entrar na rede*!
  </BoxAnnotation>

  <BoxAnnotation color="#dd3333" min="8 0 1" max="9 1.3 2">
  Armazenamento Local em uma fazenda de monstros. Este barramento de armazenamento em um condensador de matéria é definido com uma prioridade menor que a do drive. Isso significa que os drops de monstros que não puderem entrar nas células do drive transbordarão para cá e serão descartados. Isso é importante para evitar que a sub-rede fique entupida com lixo aleatório, como arcos quase quebrados.
  </BoxAnnotation>

  <BoxAnnotation color="#dd33dd" min="10.7 1 7" max="12 2.3 8">
  Armazenamento Local em uma fazenda de melancia. Esta configuração usa um método semelhante ao usado nos vários exemplos de fazenda de Certus. Um barramento de armazenamento na sub-rede insere o item cultivado em um barril. Outro barramento de armazenamento na rede principal (filtrado para fatias de melancia e com alta prioridade) dá à rede principal acesso aos itens cultivados.
  </BoxAnnotation>

  <IsometricCamera yaw="270" pitch="30" />
</GameScene>