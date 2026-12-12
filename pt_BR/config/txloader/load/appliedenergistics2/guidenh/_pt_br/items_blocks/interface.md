---
navigation:
  parent: /items_blocks_index.md
  title: Interface ME
  icon: appliedenergistics2:tile.BlockInterface
item_ids:
- appliedenergistics2:tile.BlockInterface
- ae2fc:fluid_interface
categories:
- devices
---

# Interface ME

<Row gap="20">
<BlockImage id="appliedenergistics2:tile.BlockInterface" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:440" scale="4" />
<ItemImage id="appliedenergistics2:item.ItemMultiPart:471" scale="4" />
</Row>

Uma interface funciona como um pequeno baú e tanque de fluidos. Ela insere e extrai do [armazenamento da rede](../ae2_mechanics/import_export_storage.md) de acordo com os níveis de estoque configurados em seus espaços. Ela tenta concluir as transferências em um único tick de jogo, até nove pilhas de itens por tick, tornando-se um método rápido de entrada/saída.

Diferente da maioria dos tanques de fluidos, uma interface pode armazenar até nove tipos de fluidos, além de itens. Ela é efetivamente um baú ou tanque multifluido com comportamento de rede adicional; desconectá-la de uma rede desativa esse comportamento. Isso torna as interfaces úteis quando uma pequena quantidade de muitas coisas diferentes precisa ser armazenada.

## Como Uma Interface Funciona Internamente

Uma interface é essencialmente um baú/tanque com <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" />, <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> e <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> acoplados.

<GameScene width="450" height="200" zoom="3" interactive={true}>
  <ImportStructure src="../assets/structures/interface_internals.snbt" />
  <BoxAnnotation color="#dddddd" min="2.3 0.3 1.3" max="9.7 1 1.7">Emissores de nível controlam a quantidade em estoque</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="2.3 4 1.3" max="9.7 4.7 1.7">Emissores de nível controlam a quantidade em estoque</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="2.3 1.3 1.3" max="9.7 2 1.7">Barramentos de importação transferem uma pilha por tick de jogo</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="2.3 3 1.3" max="9.7 3.7 1.7">Barramentos de exportação transferem uma pilha por tick de jogo</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="2 2 1" max="10 3 2">Nove espaços internos independentes</BoxAnnotation>
  <IsometricCamera yaw="15" pitch="15" />
</GameScene>

## Interações Especiais

Conectar um <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> a uma interface não configurada expõe todo o [armazenamento da rede](../ae2_mechanics/import_export_storage.md) da rede da interface para a rede do barramento de armazenamento. A rede da interface se comporta como um grande baú. Definir um item em um espaço de solicitação da interface desativa esse comportamento.

Uma interface conectada a outra interface pode formar uma [sub-rede](../ae2_mechanics/subnetworks.md): quando a interface de origem não tem nenhuma solicitação, ela pula seu próprio inventário e envia os itens diretamente para o armazenamento da sub-rede de destino, aguardando caso esse armazenamento não consiga aceitar o próximo lote.

## Variantes

As interfaces possuem variantes normal e plana/[subparte](../ae2_mechanics/cables_subparts.md). Interfaces normais enviam e recebem por todos os lados e fornecem conexões de rede. Interfaces planas são subpartes de cabo, permitindo que várias compartilhem um único cabo; elas podem trocar itens com seu próprio armazenamento, mas não fornecem conexão de rede. As duas formas podem ser convertidas em uma grade de fabricação.

## Configurações

A fileira superior configura os itens a serem mantidos em estoque. Os itens podem ser colocados diretamente ou arrastados do NEI; clique na chave inglesa acima de um espaço preenchido para definir sua quantidade. Clique com o botão direito com um recipiente de fluido para definir o fluido como filtro em vez do item recipiente. Um espaço configurado para estoque não aceitará outros itens.

## Melhorias

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:29" /> ativa correspondência difusa (fuzzy) e filtros que ignoram NBT.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" /> permite que a interface solicite ingredientes ausentes ao sistema de [fabricação automática](../ae2_mechanics/autocrafting.md).

## Prioridade

Clique na chave inglesa no canto superior direito da GUI para definir a prioridade. Interfaces com maior prioridade obtêm itens antes de interfaces com menor prioridade.

## Receita

<Row>
<Recipe id="appliedenergistics2:tile.BlockInterface" />
<RecipeFor id="appliedenergistics2:item.ItemMultiPart:440" />
</Row>