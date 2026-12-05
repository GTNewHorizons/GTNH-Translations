---
navigation:
  parent: /items_blocks_index.md
  title: Porta de E/S ME
  icon: appliedenergistics2:tile.BlockIOPort
categories:
- devices
item_ids:
- appliedenergistics2:tile.BlockIOPort
---

# Porta de E/S ME

<BlockImage id="appliedenergistics2:tile.BlockIOPort"/>

A Porta de E/S enche ou esvazia rapidamente [células de armazenamento](storage_cells.md) a partir do [armazenamento da rede](../ae2_mechanics/import_export_storage.md). Ela pode ser rotacionada com uma <ItemLink id="appliedenergistics2:item.ToolCertusQuartzWrench" />.

## Configurações

- Move a célula para o espaço de saída quando estiver vazia, cheia ou quando a operação for concluída.
- Instale <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:26" /> para condições de redstone.
- A seta central seleciona a direção da transferência: da célula para o armazenamento da rede, ou do armazenamento da rede para a célula.

## Melhorias

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:30" /> aumenta a quantidade movida por operação.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:26" /> adiciona controle por redstone de sinal alto, baixo e pulso.

Em estado frio, ela opera a cada 5 ticks e, em seguida, a cada tick enquanto estiver aquecida. Cada operação transfere 256 x 2^n itens, onde n é o número de cartões de aceleração.

## Receita

<RecipeFor id="appliedenergistics2:tile.BlockIOPort" />