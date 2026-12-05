---
navigation:
  parent: /items_blocks_index.md
  title: Cabos
  icon: appliedenergistics2:item.ItemMultiPart:36
categories:
- network infrastructure
item_id: "appliedenergistics2:item.ItemMultiPart 0-16,20-36,40-56,60-76,520-536"
---

# Cabos

<GameScene zoom="3" showBackground={false}>
  <ImportStructure src="../assets/structures/cables.snbt" />
  <IsometricCamera yaw="135" pitch="30" />
</GameScene>

Embora máquinas ME adjacentes também possam criar uma rede ME, os cabos ainda são a principal forma de estender uma rede ME por grandes áreas.

Cabos de cores diferentes podem impedir que cabos adjacentes se conectem uns aos outros, tornando a distribuição de [canais](../ae2_mechanics/channels.md) mais eficiente. Eles também afetam a cor dos terminais conectados a eles, de modo que os terminais nem sempre parecerão roxos. Cabos de Fluix podem se conectar a cabos de todas as cores.

**Observe que canais e cores de cabos não têm relação entre si.**

## Uma Observação Importante

**Se você é novo no AE2 e ainda não está familiarizado com canais, use cabos inteligentes e cabos densos sempre que possível. Eles exibem o caminho dos canais pela rede, facilitando entender como os canais se comportam.**

## Outra Observação

**Canais não são dutos de itens, fluidos, energia ou outros tipos.** Canais não têm armazenamento interno, e interfaces e máquinas ME não "inserem" itens nos canais. A única coisa que os canais fazem é conectar [dispositivos](../ae2_mechanics/devices.md) do AE2 a uma rede.

## Cabo de Vidro

<ItemImage id="appliedenergistics2:item.ItemMultiPart:16" scale="4" />

<ItemLink id="appliedenergistics2:item.ItemMultiPart:16" /> é o cabo mais simples, capaz de transmitir energia e até 8 [canais](../ae2_mechanics/channels.md). Ele vem em 17 cores, tendo Fluix como padrão, e pode ser tingido na cor correspondente usando qualquer um dos 16 corantes.

Para criar um cabo tingido, cerque um corante com 8 cabos na grade de criação. As cores dos cabos usados na criação não precisam coincidir, mas devem ser do mesmo tipo de cabo, como cabo de vidro ou cabo inteligente. Cabos no mundo também podem ser tingidos usando qualquer pincel compatível com Forge.

Qualquer cabo tingido pode ser colocado em uma bancada de trabalho para remover seu corante.

Cabos podem ser envolvidos com Cristais de Fluix para criar <ItemLink id="appliedenergistics2:item.ItemMultiPart:36" />, e também podem ser transformados em <ItemLink id="appliedenergistics2:item.ItemMultiPart:56" /> para observar melhor o comportamento dos [canais](../ae2_mechanics/channels.md).

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:16" />

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:11" />

---

## Cabo Coberto

<ItemImage id="appliedenergistics2:item.ItemMultiPart:36" scale="4" />

Em comparação ao <ItemLink id="appliedenergistics2:item.ItemMultiPart:16" />, os cabos cobertos não oferecem nenhuma funcionalidade adicional de jogabilidade. Porém, podem ser usados como decoração prática se você preferir a aparência deles.

Cabos cobertos podem ser tingidos da mesma forma que <ItemLink id="appliedenergistics2:item.ItemMultiPart:16" />. Quatro <ItemLink id="appliedenergistics2:item.ItemMultiPart:36" /> podem ser transformados em <ItemLink id="appliedenergistics2:item.ItemMultiPart:536" />.

<Recipe id="appliedenergistics2:item.ItemMultiPart:36" />

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:31" />

---

## Cabo Denso

<ItemImage id="appliedenergistics2:item.ItemMultiPart:536" scale="4" />

Cabos de alta capacidade podem transmitir 32 canais em vez dos 8 canais dos cabos comuns. No entanto, cabos densos não suportam barramentos. Você deve primeiro reduzir de um cabo denso para um cabo menor, como <ItemLink id="appliedenergistics2:item.ItemMultiPart:16" /> ou <ItemLink id="appliedenergistics2:item.ItemMultiPart:56" />, antes de colocar barramentos ou painéis nele.

Cabos densos modificam ligeiramente o comportamento de "caminho mais curto" dos canais: os canais primeiro seguirão o caminho mais curto até um cabo denso e, em seguida, seguirão o caminho mais curto por esse cabo denso até o controlador.

<Recipe id="appliedenergistics2:item.ItemMultiPart:536" />

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:531" />

---

## Cabo Inteligente

<Row>

<GameScene zoom="6" showBackground={false}>
  <ImportStructure src="../assets/structures/fluix_smart_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

</Row>

Embora pareçam semelhantes ao <ItemLink id="appliedenergistics2:item.ItemMultiPart:36" />, os cab