---
navigation:
  parent: /items_blocks_index.md
  title: Padrão
  icon: appliedenergistics2:item.ItemMultiMaterial:52
  position: 410
categories:
- tools
item_ids:
- appliedenergistics2:item.ItemMultiMaterial:52
---

# Padrões

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:52" scale="4" />

Os padrões são feitos em um <ItemLink id="appliedenergistics2:item.ItemMultiPart:340" /> a partir de padrões em branco. Eles podem ser
colocados em <ItemLink id="appliedenergistics2:tile.BlockInterface" />s e <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" />s.

Existem vários tipos de padrão para diferentes métodos de processamento:

-   <ItemLink id="appliedenergistics2:item.ItemEncodedPattern" />s codificam receitas de bancada de trabalho. Eles podem ser colocados diretamente
    em um <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" /> para fabricar o resultado quando os ingredientes são inseridos,
    mas seu uso principal é em uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> ao lado de um montador molecular.
    As Interfaces ME enviam o padrão e seus ingredientes para montadores adjacentes, que ejetam seus resultados automaticamente.

-   <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" />s são padrões de processamento e oferecem a maior
    flexibilidade. Eles apenas indicam que, se uma Interface ME enviar as entradas listadas para inventários adjacentes, a rede ME
    receberá as saídas listadas em algum momento. A máquina ou o processo entre as entradas e as saídas não importa.

A origem também registra <ItemLink id="appliedenergistics2:item.ItemTunnelPattern" />, uma variante de padrão de processamento usada
apenas por configurações de padrões de túnel.

Várias interfaces com padrões idênticos trabalham em paralelo. Um padrão também pode representar um lote inteiro, como
8 pedregulhos = 8 pedras em vez de 1 pedregulho = 1 pedra, de modo que a interface envia oito entradas por operação.

Este fork também adiciona o <ItemLink id="appliedenergistics2:item.ItemMultiPart:473" />. Posicione um par de frente um para o outro em
redes ME separadas e, em seguida, use uma Chave Inglesa de Quartzo Certus em um repetidor para alterná-lo entre os modos **Provedor** e **Acessador**.
O Provedor espelha os padrões de fabricação e os itens fabricáveis da rede à sua frente, permitindo que a outra
rede os utilize para autocriação. Ambos os repetidores devem estar conectados a redes ME energizadas.

## Receitas

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:52" />