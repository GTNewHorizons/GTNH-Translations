---
navigation:
  parent: /items_blocks_index.md
  title: Controlador ME
  icon: appliedenergistics2:tile.BlockController
categories:
- network infrastructure
item_ids:
- appliedenergistics2:tile.BlockController
- appliedenergistics2:tile.BlockCreativeEnergyController
---

# Controlador

<Row>
  <BlockImage id="appliedenergistics2:tile.BlockController" meta="1" nbt='{inv:{},proxy:{p:0,g:6L,k:-1L},orientation_up:"UP",id:"BlockController",orientation_forward:"EAST",internalCurrentPower:0.0d}' scale="4" />
  <BlockImage id="appliedenergistics2:tile.BlockCreativeEnergyController" meta="1" nbt='{inv:{},proxy:{p:0,g:11L,k:-1L},orientation_up:"UP",id:"BlockCreativeEnergyController",orientation_forward:"EAST",internalCurrentPower:"9.22337203685477E14d"}' scale="4" />
</Row>

O controlador é o centro de roteamento de uma [rede ME](../ae2_mechanics/me_network_connections.md). Sem um, a rede é ad-hoc e suporta no máximo oito [dispositivos](../ae2_mechanics/devices.md) que usam canais. Uma rede não pode conter múltiplos grupos de controladores. Cada face do controlador fornece 32 [canais](../ae2_mechanics/channels.md).

Cada bloco de controlador consome 6 AE/t e armazena 8000 AE, portanto redes grandes podem precisar de armazenamento de energia adicional. Veja [Energia](../ae2_mechanics/energy.md).

Os controladores são multiblocos com formato livre dentro destas regras:

1. Todos os blocos de controlador em uma rede devem estar conectados.
2. O controlador deve caber dentro de 7x7x7 blocos.
3. Os blocos de controlador podem ser adjacentes em no máximo um eixo; violar isso desativa o controlador.

<GameScene width="400" height="200" zoom="2" showBackground={false}>
  <ImportStructure src="../assets/structures/controllers.snbt" />
  <IsometricCamera yaw="195" pitch="25" />
</GameScene>

Quando energizado e válido, o controlador brilha e alterna cores. Clicar com o botão direito nele abre a mesma interface gráfica que uma <ItemLink id="appliedenergistics2:item.ToolNetworkTool" />.

## Receita

<RecipeFor id="appliedenergistics2:tile.BlockController" />