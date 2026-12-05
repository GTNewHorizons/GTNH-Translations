---
navigation:
  parent: /items_blocks_index.md
  title: Baú ME
  icon: appliedenergistics2:tile.BlockChest
categories:
- devices
item_ids:
- appliedenergistics2:tile.BlockChest
---

# Baú ME

<BlockImage id="appliedenergistics2:tile.BlockChest" meta="0" nbt='{inv:{item0:{},item1:{id:"appliedenergistics2:item.ItemBasicStorageCell.1k",Count:1b,tag:{ic:1L,it:1s,__guidenh_encoded_keys_v1:[0:{v:1L,k:"@0"},1:{v:{Craft:0b,Cnt:1L,id:"minecraft:stone",Count:0b,Damage:0s,Req:0L},k:"#0"}]},Damage:0s}},proxy:{p:0,g:341L,k:-1L},orientation_up:"UP",SORT_BY:"NAME",terminalSettings:[0:{uuid_l:-8061629327903583552L,uuid_m:-937944366173238364L,savedString:"""",map:[]}],VIEW_MODE:"ALL",paintedColor:16b,id:"BlockChest",priority:0,SORT_DIRECTION:"ASCENDING",orientation_forward:"NORTH",internalCurrentPower:40.0d}' scale="4" />

O Baú ME é como uma rede em miniatura contendo um <ItemLink id="appliedenergistics2:item.ItemMultiPart:380" />, uma <ItemLink id="appliedenergistics2:tile.BlockDrive" /> e um <ItemLink id="appliedenergistics2:tile.BlockEnergyAcceptor" />. Ele pode ser usado como um pequeno armazenamento de rede, mas sua funcionalidade é limitada pelo fato de comportar apenas uma única [célula de armazenamento](storage_cells.md).

Ele é particularmente útil para interagir individualmente com as células dentro dele. O terminal integrado a ele só consegue acessar as células dentro do baú, enquanto [dispositivos](../ae2_mechanics/devices.md) em uma rede normal podem acessar qualquer [armazenamento da rede](../ae2_mechanics/import_export_storage.md), incluindo o Baú ME.

Ele possui duas interfaces gráficas (GUIs), sendo aberta uma diferente dependendo do lado. Interagir com o terminal na parte superior abre a interface do terminal. Um barramento de armazenamento pode acessar o armazenamento das células dentro do Baú ME por qualquer lado sem slot de célula. Sistemas de logística só podem inserir itens nele e não podem extrair itens dele. Interagir com os outros lados abre a interface para colocar uma célula de armazenamento e definir sua prioridade. Sistemas de logística de itens só podem retirar a célula pelo lado com o slot de célula.

Ele pode ser girado usando a <ItemLink id="appliedenergistics2:item.ToolCertusQuartzWrench" />.

Ele possui apenas um pequeno buffer de energia AE, portanto, sem uma [célula de energia](energy_cells.md), tentar inserir e extrair muitos itens simultaneamente pode fazer com que ele fique sem energia.

O terminal pode ser tingido usando o <ItemLink id="appliedenergistics2:item.ToolColorApplicator" />.

<GameScene width="250" height="100" zoom="4" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/chest_color.snbt" />
  <IsometricCamera yaw="105" pitch="30" />
</GameScene>

## Configurações

O Baú ME possui as mesmas configurações de <ItemLink id="appliedenergistics2:item.ItemMultiPart:380" /> e <ItemLink id="appliedenergistics2:item.ItemMultiPart:360" />, mas não suporta <ItemLink id="appliedenergistics2:item.ItemViewCell" />.

## LEDs de Status da Célula

As células dentro do baú podem indicar seu status por meio de seus LEDs:

| Cor | Status |
| :--- | :--- |
| Verde | Vazia |
| Azul | Contém itens |
| Laranja | Os [tipos](../ae2_mechanics/bytes_and_types.md) estão cheios, não é possível adicionar novos tipos |
| Vermelho | Os [bytes](../ae2_mechanics/bytes_and_types.md) estão cheios, não é possível adicionar novos itens |
| Preto | Sem energia ou o baú está sem um [canal](../ae2_mechanics/channels.md) |

## Prioridade

A prioridade pode ser definida clicando na chave inglesa no canto superior direito da interface. Itens que entram na rede entrarão preferencialmente no local de armazenamento com a maior prioridade. Se dois locais de armazenamento tiverem a mesma prioridade, aquele que já contém o item terá preferência. Uma célula com uma [partição](cell_workbench.md) é considerada como já contendo o item quando as prioridades são iguais. Itens extraídos do armazenamento serão extraídos preferencialmente do local com a menor prioridade. Esse sistema de prioridade faz com que locais de armazenamento de alta prioridade sejam preenchidos enquanto locais de baixa prioridade sejam esvaziados durante a entrada e saída de itens.

## Receita

<RecipeFor id="appliedenergistics2:tile.BlockChest" />