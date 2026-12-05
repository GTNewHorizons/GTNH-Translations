---
navigation:
  parent: ../tricks_example_index.md
  title: Reabastecimento Automático por Emissor de Nível
  icon: appliedenergistics2:item.ItemMultiPart:280
---

# Reabastecimento Automático por Emissor de Nível

Alguém pode perguntar: "Como faço para manter uma certa quantidade de um item em estoque, criando mais conforme necessário?"

Uma solução é usar um <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" />, um <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> e um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" /> para solicitar automaticamente novos itens da [autocriação](../ae2_mechanics/autocrafting.md) da sua rede. Esta configuração serve para manter uma grande quantidade de um item.

É claro que você também pode fazer sua rede criar continuamente, omitindo o emissor de nível e o cartão de redstone.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/level_emitter_autostocking.snbt" />

  <BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
  (1) Barramento de Exportação: Filtrado para o item desejado. Possui um Cartão de Redstone e um Cartão de Criação. Modo de redstone definido como
  "Ativo com sinal", comportamento de criação definido como "Não usar itens estocados".
  <Row><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:26" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:53" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0.7 1 0" max="1 2 1">
  (2) Emissor de Nível: Configurado com o item e a quantidade desejados, definido como "Emitir quando os níveis estiverem abaixo do limite".
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
  (3) Interface: Em sua configuração padrão.
  </BoxAnnotation>

  <DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
  Para a Rede Principal
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configurações

- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> (1) é filtrado para o item desejado. Ele possui um cartão de redstone e um cartão de criação.
  O "Modo de Redstone" é definido como "Ativo com sinal" e o "Comportamento de Criação" é definido como "Não usar itens estocados".
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> (2) é configurado com o item e a quantidade desejados, e definido como "Emitir quando os níveis estiverem abaixo do limite".
- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (3) está em sua configuração padrão.

## Como Funciona

1. Se a quantidade do item desejado no [armazenamento da rede](../ae2_mechanics/import_export_storage.md) estiver abaixo da quantidade especificada no
   <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" />, ele emitirá um sinal de redstone.
2. Ao receber um sinal de redstone (e devido ao <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" /> e à configuração de não usar itens estocados),
   o <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> solicitará que a [autocriação](../ae2_mechanics/autocrafting.md) da rede crie
   mais do item desejado e então o exportará.
3. Ao ter um item empurrado para dentro dela (e não estando configurada para ter nada em seu inventário interno), a <ItemLink id="appliedenergistics2:tile.BlockInterface" /> empurrará esse item para o armazenamento da rede.