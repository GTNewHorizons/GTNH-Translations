---
navigation:
  parent: ../tricks_example_index.md
  title: Gerador de Pedregulho Autorregulado
  icon: minecraft:cobblestone
---

# Gerador de Pedregulho Autorregulado

Automatizar um gerador de pedregulho é simples, basta apontar um <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" /> para um gerador de pedregulho manual
padrão do vanilla. No entanto, fazer isso acabará entupindo sua rede com pedregulho, então alguma regulação
é desejável.

Devido à forma como os planos de aniquilação funcionam (eles agem como <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" />s), não podemos simplesmente colocar um <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" />
apontado para um <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> com um cartão de redstone (já que não é possível ir diretamente de importação para exportação
sem armazenamento no meio). Precisamos dar uma volta um pouco maior.

<ItemLink id="appliedenergistics2:item.ItemMultiPart:80" />s permitem conectar e desconectar partes da sua rede com sinais de redstone, mas fazem
a rede reiniciar sempre que fazem isso. Há uma solução simples: coloque o barramento de alternância em uma [sub-rede](../ae2_mechanics/subnetworks.md)
de modo que ele reinicie apenas a sub-rede.

Podemos ter uma [sub-rede](../ae2_mechanics/subnetworks.md) autônoma de <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" /> e <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />
empurrando itens para uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> na rede principal. O barramento de alternância conectará e desconectará a sub-rede de uma
fibra de quartzo, cortando a energia dos planos.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/structures/regulated_cobble_gen.snbt" />

  <BoxAnnotation color="#dddddd" min="3 2 2" max="7 2.3 3">
  (1) Planos de Aniquilação: Sem interface gráfica para configurar, mas podem ser encantados com Eficiência e Inquebrável para reduzir o consumo de energia.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 2 2" max="2.3 3 3">
  (2) Barramento de Armazenamento: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 2.3 2" max="2.7 2.7 2.3">
  (3) Barramento de Alternância: Muito importante que o barramento de alternância esteja na
  sub-rede, e não na rede principal.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 3 2.3" max="2.7 3.3 2.7">
  (4) Emissor de Nível: Configurado com pedregulho e a quantidade desejada, definido para "Emitir quando os níveis estiverem abaixo do limite".
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 3" max="2 3 2">
  (5) Interface: Em sua configuração padrão.
  </BoxAnnotation>

  <DiamondAnnotation pos="0 2.5 1.5" color="#00ff00">
  Para a Rede Principal
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configurações

- Os <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" />s (1) não possuem interface gráfica para configurar, mas podem ser encantados com Eficiência e Inquebrável para reduzir o consumo de energia.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (2) está em sua configuração padrão.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:80" /> (3) deve estar no lado da sub-rede da fibra de quartzo, não na rede principal, ou a rede principal
  reiniciará toda vez que ele alternar.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> (4) é configurado com o item e a quantidade desejados, e definido para "Emitir quando os níveis estiverem abaixo do limite".
- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (5) está em sua configuração padrão.

## Como Funciona

1. O gerador de pedregulho produz um pouco de pedregulho.
2. Os <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" />s quebram o pedregulho. 
3. O <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> armazena o pedregulho na <ItemLink id="appliedenergistics2:tile.BlockInterface" />, enviando-o para a rede principal.
4. Quando a quantidade de pedregulho na rede principal excede o valor definido, o <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> para
   de enviar sinal, desligando o <ItemLink id="appliedenergistics2:item.ItemMultiPart:80" />.
5. Isso corta a energia da sub-rede, fazendo com que os planos de aniquilação parem de funcionar.