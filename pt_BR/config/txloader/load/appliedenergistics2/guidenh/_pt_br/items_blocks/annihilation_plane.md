---
navigation:
  parent: /items_blocks_index.md
  title: Plano de Aniquilação ME
  icon: appliedenergistics2:item.ItemMultiPart:300
categories:
- devices
item_ids:
- appliedenergistics2:item.ItemMultiPart:300
- appliedenergistics2:item.ItemMultiPart:301
---

# Plano de Aniquilação ME

<GameScene zoom="8" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/annihilation_plane.snbt" />
</GameScene>

O Plano de Aniquilação pode quebrar blocos e coletar itens. Ele insere itens no [armazenamento da rede](../ae2_mechanics/import_export_storage.md), funcionando de forma semelhante a um <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" />. Em circunstâncias normais, ele coleta ativamente os itens próximos à posição alvo após quebrar um bloco. Para itens que colidem diretamente com o plano, ele coleta apenas os itens dentro do alcance de colisão na superfície do plano.

O Plano de Aniquilação só pode quebrar blocos que atendam a certas condições. Por exemplo, ele não pode quebrar ar, fluidos, rocha matriz, portais do End, molduras de portal do End ou blocos de comando. O bloco também deve ter dureza não negativa e passar na verificação de permissão de mineração.

Um <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> e ferramentas encantadas com esse encantamento se comportam da mesma forma, mas o custo de energia é 16 vezes maior que o do Plano de Aniquilação.

O Plano de Aniquilação é uma [subparte de cabo](../ae2_mechanics/cables_subparts.md).

**LEMBRE-SE DE ATIVAR JOGADORES FALSOS NA SUA ÁREA REIVINDICADA**

## Filtragem

O Plano de Aniquilação só quebrará um bloco ou coletará um item se os drops ou itens puderem ser armazenados na sua rede. Isso significa que, para filtrar um, *você deve restringir o que pode ser armazenado na rede dele*, provavelmente colocando-o em uma [sub-rede](../ae2_mechanics/subnetworks.md). Um <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> ou o [particionamento](cell_workbench.md) das [células](storage_cells.md) pode alcançar isso.

<GameScene width="300" height="200" zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/annihilation_filtering.snbt" />

  <DiamondAnnotation pos="1 0.5 0.5" color="#00ff00">
    Filtra os drops do bloco alvo.
  </DiamondAnnotation>

  <DiamondAnnotation pos=".5 0.5 2.5" color="#00ff00">
    Particiona o armazenamento para os drops.
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

O Plano de Aniquilação filtra *pelos drops do item*. Portanto, se você quiser quebrar apenas <ItemLink id="etfuturum:amethyst_cluster_2:6" />, o plano deve estar encantado com Toque de Seda. Brotos de ametista não totalmente crescidos não dropam nada, e a rede sempre pode armazenar "nada", então um Plano de Aniquilação normal continuará quebrando-os.

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:300" />