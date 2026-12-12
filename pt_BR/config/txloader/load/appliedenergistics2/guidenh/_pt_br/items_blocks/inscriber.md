---
navigation:
  parent: /items_blocks_index.md
  title: Inscritor
  icon: appliedenergistics2:tile.BlockInscriber
categories:
- machines
item_ids:
- appliedenergistics2:tile.BlockInscriber
---

# Inscritor

<ItemImage id="appliedenergistics2:tile.BlockInscriber" scale="4" />

O inscritor prensa placas de circuito e [processadores](processors.md) usando [prensas](presses.md), e também pode triturar vários itens em pó. Ele aceita energia do AE2 (AE) e Fabric/Forge Energy (E/FE). No modo por lados, itens inseridos por lados diferentes entram em espaços diferentes; use uma <ItemLink id="appliedenergistics2:item.ToolCertusQuartzWrench" /> para girá-lo. Ele também pode enviar resultados para inventários adjacentes.

O tamanho do buffer de entrada é ajustável. Use um buffer pequeno ao alimentar vários inscritores a partir de um único inventário para que os materiais sejam distribuídos de forma mais uniforme.

As quatro prensas de circuito fabricam [processadores](processors.md):

<Row>
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:13" scale="4" />
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:14" scale="4" />
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:15" scale="4" />
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:19" scale="4" />
</Row>

A prensa de nomes pode renomear itens como uma bigorna, o que é útil para rotular coisas em um <ItemLink id="appliedenergistics2:item.ItemMultiPart:500" />.

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:21" scale="4" />

## Configurações

- O modo por lados direciona a entrada e a extração de acordo com o lado. No modo sem lados, um filtro interno escolhe o espaço de destino, mas os espaços superior e inferior não podem ser extraídos.
- Os resultados podem ser enviados para inventários adjacentes.
- O buffer de entrada pode ser grande para alimentação manual ou pequeno para grandes configurações em paralelo.

## GUI e Lados

No modo por lados, o lado usado para inserção ou extração seleciona o espaço.

![GUI do Inscritor](../assets/images/inscriber_gui.png) ![Lados do Inscritor](../assets/images/inscriber_sides.png)

A. **Entrada superior** é acessada por cima (itens podem ser inseridos e extraídos).

B. **Entrada central** é acessada pela esquerda, direita, frente e traseira (itens podem ser inseridos, mas não extraídos).

C. **Entrada inferior** é acessada por baixo (itens podem ser inseridos e extraídos).

D. **Saída** é extraída pela esquerda, direita, frente e traseira (itens podem ser extraídos, mas não inseridos).

## Automação Simples

A direcionalidade dos lados e a rotação permitem configurações semiautomatizadas:

<GameScene width="350" height="220" zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/inscriber_hopper_automation.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Como alternativa, canalize itens para dentro e para fora do inscritor no modo sem lados.

## Melhorias

O inscritor suporta <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:30" /> (o cartão de aceleração).

## Receita

<RecipeFor id="appliedenergistics2:tile.BlockInscriber" />