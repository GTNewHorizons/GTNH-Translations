---
navigation:
  parent: /items_blocks_index.md
  title: Drive ME
  icon: appliedenergistics2:tile.BlockDrive
categories:
- devices
item_ids:
- appliedenergistics2:tile.BlockDrive
---

# Drive ME

<ItemImage id="appliedenergistics2:tile.BlockDrive" scale="4" />

O Drive ME é um [dispositivo](../ae2_mechanics/devices.md) para acomodar [células de armazenamento](storage_cells.md). As células dentro
do drive contam como [armazenamento da rede](../ae2_mechanics/import_export_storage.md), e ele possui dez espaços para células individuais.

As células podem ser inseridas ou extraídas por qualquer método logístico, como funis ou barramentos do AE2.

O drive pode ser rotacionado com uma <ItemLink id="appliedenergistics2:item.ToolCertusQuartzWrench" />.

## LEDs de Status das Células

Os LEDs nas células dentro do drive mostram seu status atual:

| Cor | Status |
| :--- | :--- |
| Verde | Vazia |
| Azul | Contém itens |
| Laranja | Os [tipos](../ae2_mechanics/bytes_and_types.md) estão cheios; nenhum novo tipo pode ser adicionado |
| Vermelho | Os [bytes](../ae2_mechanics/bytes_and_types.md) estão cheios; nenhum novo item pode ser adicionado |
| Preto | Sem energia ou o drive não possui [canal](../ae2_mechanics/channels.md) |

## Prioridade

Clique na chave inglesa no canto superior direito da interface gráfica para definir uma prioridade. Os itens que entram na rede preferem o local de
armazenamento com maior prioridade. Se dois locais tiverem a mesma prioridade, aquele que já contém o item tem preferência.
Células particionadas na [Bancada de Células](cell_workbench.md) contam como se já contivessem seus itens particionados quando
as prioridades são iguais. Os itens que saem do armazenamento são extraídos primeiro do local de menor prioridade. Isso preenche o
armazenamento de alta prioridade enquanto esvazia o armazenamento de baixa prioridade durante a importação e exportação normais.

## Receita

<RecipeFor id="appliedenergistics2:tile.BlockDrive" />