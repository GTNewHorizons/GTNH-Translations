---
navigation:
  parent: /ae2_mechanics_index.md
  title: Bytes e Tipos
  icon: appliedenergistics2:item.ItemExtremeStorageCell.Universe
---

# Bytes e Tipos

<Column>
  <Row>
    <ItemImage id="appliedenergistics2:item.ItemBasicStorageCell.1k" scale="4" />

    <ItemImage id="appliedenergistics2:item.ItemBasicStorageCell.4k" scale="4" />

    <ItemImage id="appliedenergistics2:item.ItemBasicStorageCell.16k" scale="4" />

    <ItemImage id="appliedenergistics2:item.ItemBasicStorageCell.64k" scale="4" />
  </Row>

  <Row>
    <ItemImage id="appliedenergistics2:item.ItemAdvancedStorageCell.256k" scale="4" />

    <ItemImage id="appliedenergistics2:item.ItemAdvancedStorageCell.1024k" scale="4" />

    <ItemImage id="appliedenergistics2:item.ItemAdvancedStorageCell.4096k" scale="4" />

    <ItemImage id="appliedenergistics2:item.ItemAdvancedStorageCell.16384k" scale="4" />
  </Row>
</Column>

[Células de armazenamento](../items_blocks/storage_cells.md) são definidos tanto por bytes quanto por tipos. Bytes, assim como no seu computador, são uma medida da quantidade total de "coisas" em uma célula de armazenamento. Tipos são uma medida de quantos tipos diferentes de itens estão armazenados em uma célula. Cada tipo representa um item único, portanto, 4.096 blocos de pedregulho contam como 1 tipo, enquanto 16 espadas diferentes, com encantamentos distintos, contam como 16 tipos.

Cada célula de armazenamento pode guardar uma quantidade fixa
de dados. Cada tipo consome um certo número de bytes de antemão (o que varia conforme o
tamanho da célula), e cada item consome um bit de armazenamento; portanto, oito itens consomem um
byte, e uma pilha completa de 64 itens consome 8 bytes, independentemente de como o item
se empilharia fora de uma rede ME. Por exemplo, 64 selas idênticas não
ocupam mais espaço do que 64 unidades de pedra.

Novamente, cada item equivale a 1 bit, portanto, 8 itens equivalem a 1 byte. No caso de células de fluido, isso corresponde a 2.048 mB por byte..

Muitas pessoas reclamam do número limitado de tipos de células que uma célula pode conter, mas elas são ***limitação necessária***. As células armazenam seus dados em uma tag NBT no próprio item, o que as torna bastante estáveis. No entanto, isso significa que colocar muitos dados em uma célula pode fazer com que muitos dados sejam enviados para um jogador, causando um efeito semelhante ao "Proibição de livros" no Minecraft vanilla. Além disso, ter muitos tipos diferentes em seu sistema aumenta a carga na classificação e no processamento de itens. No entanto, essa limitação não acaba sendo muito restritiva. Um <ItemLink id="appliedenergistics2:tile.BlockDrive" /> compartimento repleto de células comporta 630 tipos, o que é, na verdade, uma quantidade considerável, desde que você não armazene muitos itens exclusivos que não podem ser empilhados.

Por esse motivo, existem os "ipos, que servem para "desencorajar fortemente" que você despeje centenas de armaduras e ferramentas com níveis de dano aleatórios, provenientes de uma mob farm, diretamente no seu sistema ME. Como cada peça de armadura possui um nível de dano e encantamentos únicos, ela precisa ser armazenada como uma entrada separada, o que causa um inchaço no sistema. Recomenda-se filtrar esses itens do fluxo antes que eles cheguem ao seu sistema.

Tentar obter diretamente as células de armazenamento de nível mais alto geralmente não é a melhor ideia,
já que você consome mais recursos sem ganhar capacidade adicional para tipos de itens. Isso significa que células de todos os tamanhos continuam sendo úteis, mesmo nos estágios avançados do jogo, pois cada uma apresenta suas próprias vantagens e desvantagens.

Abaixo, apresenta-se uma tabela que compara os diferentes níveis de células de armazenamento, sua capacidade de armazenamento e uma estimativa aproximada de seu custo.

## Conteúdo da célula de armazenamento versus custo

| Célulaa | Bytes | Tipos | Bytes por tipo |
| --- | ---: | ---: | ---: |
| <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.1k" scale="4" />        |      1,024 | 63 |       8 |
| <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.4k" scale="4" />        |      4,096 | 63 |      32 |
| <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.16k" scale="4" />       |     16,384 | 63 |     128 |
| <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.64k" scale="4" />       |     65,536 | 63 |     512 |
| <ItemLink id="appliedenergistics2:item.ItemAdvancedStorageCell.256k" scale="4" />   |    262,144 | 63 |   2,048 |
| <ItemLink id="appliedenergistics2:item.ItemAdvancedStorageCell.1024k" scale="4" />  |  1,048,576 | 63 |   8,192 |
| <ItemLink id="appliedenergistics2:item.ItemAdvancedStorageCell.4096k" scale="4" />  |  4,194,304 | 63 |  32,768 |
| <ItemLink id="appliedenergistics2:item.ItemAdvancedStorageCell.16384k" scale="4" /> | 16,777,216 | 63 | 131,072 |

<Column>
  <Row>
    <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:35" />

    <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:37" />

    <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:57" />

    <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:59" />
  </Row>

  <Row>
    <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:35" handlerId="gt.recipe.circuitassembler" />

    <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:37" handlerId="gt.recipe.circuitassembler" />

    <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:57" handlerId="gt.recipe.circuitassembler" />

    <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:59" handlerId="gt.recipe.circuitassembler" />
  </Row>
</Column>

## Capacidade de armazenamento com contagem variável de tipos

O custo inicial dos tipos é tal que uma célula que contém apenas 1 tipo pode comportar o dobro da quantidade que uma célula com todos os 63 tipos em uso.

| Célula | Capacidade total da célula com um tipo em uso | Capacidade total da célula com 63 tipos em uso |
| --- | ---: | ---: |
| <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.1k" scale="4" />            |       8,128 |      4,160 |
| <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.4k" scale="4" />            |      32,512 |     16,640 |
| <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.16k" scale="4" />           |     130,048 |     66,560 |
| <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.64k" scale="4" />           |     520,192 |    266,240 |
| <ItemLink id="appliedenergistics2:item.ItemAdvancedStorageCell.256k" scale="4" />       |   2,080,768 |  1,064,960 |
| <ItemLink id="appliedenergistics2:item.ItemAdvancedStorageCell.1024k" scale="4" />      |   8,323,072 |  4,259,840 |
| <ItemLink id="appliedenergistics2:item.ItemAdvancedStorageCell.4096k" scale="4" />      |  33,292,288 | 17,039,360 |
| <ItemLink id="appliedenergistics2:item.ItemAdvancedStorageCell.16384k" scale="4" />     | 133,169,152 | 68,157,440 |

![Uma célula com 1 tipo](../assets/images/1_type_cell.png)

![Uma célula com 63 tipos](../assets/images/63_type_cell.png)