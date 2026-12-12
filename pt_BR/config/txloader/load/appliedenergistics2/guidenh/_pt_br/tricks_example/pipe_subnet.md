---
navigation:
  parent: /tricks_example_index.md
  title: Sub-rede de "Tubulação" de Itens/Fluidos
  icon: appliedenergistics2:item.ItemMultiPart:220
---

# Sub-rede de "Tubulação" de Itens/Fluidos

Um método simples de emular uma tubulação de itens e/ou fluidos com [dispositivos](../ae2_mechanics/devices.md) do AE2, útil para, bem, qualquer coisa para a qual você usaria uma tubulação de itens ou fluidos.
Isso inclui retornar o resultado de uma fabricação para uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />.

Geralmente existem dois métodos diferentes de conseguir isso:

## Barramento de Importação -> Barramento de Armazenamento

<GameScene zoom="6" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/import_storage_pipe.snbt" />
  <BoxAnnotation min="3.7 0 0" max="4 1 1" color="#dddddd" thickness="1">
    (1) Barramento de Importação: Pode ser filtrado.
  </BoxAnnotation>
  <BoxAnnotation min="1 0 0" max="1.3 1 1" color="#dddddd" thickness="1">
    (2) Barramento de Armazenamento: Pode ser filtrado. Este (e outros barramentos de armazenamento que você queira como destino)
    deve ser o único armazenamento na rede.
  </BoxAnnotation>
  <DiamondAnnotation pos="4.5 0.5 0.5" color="#00ff00">
    Origem
  </DiamondAnnotation>
  <DiamondAnnotation pos="0.5 0.5 0.5" color="#00ff00">
    Destino
  </DiamondAnnotation>
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> (1) no inventário de origem importa os itens ou fluidos e tenta armazená-los no [armazenamento da rede](../ae2_mechanics/import_export_storage.md).
Como o único armazenamento na rede é o <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (2) (e é por isso que esta é uma sub-rede e não faz parte da sua rede principal), os itens ou fluidos
são colocados no inventário de destino, sendo assim transferidos. A energia é fornecida através de uma <ItemLink id="appliedenergistics2:item.ItemMultiPart:140" />.
Tanto o barramento de importação quanto o barramento de armazenamento podem ser filtrados, mas a configuração transferirá tudo o que conseguir acessar se nenhum filtro for aplicado.
Esta configuração também funciona com múltiplos barramentos de importação e múltiplos barramentos de armazenamento.

## Barramento de Armazenamento -> Barramento de Exportação

<GameScene zoom="6" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/storage_export_pipe.snbt" />
  <BoxAnnotation min="3.7 0 0" max="4 1 1" color="#dddddd" thickness="1">
    (1) Barramento de Armazenamento: Pode ser filtrado. Este (e outros barramentos de armazenamento que você queira como origem)
    deve ser o único armazenamento na rede.
  </BoxAnnotation>
  <BoxAnnotation min="1 0 0" max="1.3 1 1" color="#dddddd" thickness="1">
    (2) Barramento de Exportação: Deve ser filtrado.
  </BoxAnnotation>
  <DiamondAnnotation pos="4.5 0.5 0.5" color="#00ff00">
    Origem
  </DiamondAnnotation>
  <DiamondAnnotation pos="0.5 0.5 0.5" color="#00ff00">
    Destino
  </DiamondAnnotation>
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

O <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> no inventário de destino tenta puxar os itens de seu filtro do [armazenamento da rede](../ae2_mechanics/import_export_storage.md).
Como o único armazenamento na rede é o <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (e é por isso que esta é uma sub-rede e não faz parte da sua rede principal), os itens ou fluidos
são puxados do inventário de origem, sendo assim transferidos. A energia é fornecida através de uma <ItemLink id="appliedenergistics2:item.ItemMultiPart:140" />.
Como os barramentos de exportação precisam ser filtrados para funcionar, esta configuração só opera se você filtrar o barramento de exportação.
Esta configuração também funciona com múltiplos barramentos de armazenamento e múltiplos barramentos de exportação.

## Uma Configuração Que Não Funciona (Barramento de Importação -> Barramento de Exportação)

<GameScene zoom="6" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/import_export_pipe.snbt" />
  <BoxAnnotation min="3.7 0 0" max="4 1 1" color="#dd3333" thickness="1">
    Barramento de Importação: Como a rede não tem armazenamento, não há para onde importar.
  </BoxAnnotation>
  <BoxAnnotation min="1 0 0" max="1.3 1 1" color="#dd3333" thickness="1">
    (2) Barramento de Exportação: Como a rede não tem armazenamento, não há nada para exportar.
  </BoxAnnotation>
  <DiamondAnnotation pos="4.5 0.5 0.5" color="#ff0000">
    Origem
  </DiamondAnnotation>
  <DiamondAnnotation pos="0.5 0.5 0.5" color="#ff0000">
    Destino
  </DiamondAnnotation>
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Uma configuração com apenas um barramento de importação e um de exportação não funcionará. O barramento de importação tentará puxar do inventário de origem
e armazenar os itens ou fluidos no armazenamento da rede. O barramento de exportação tentará puxar do armazenamento da rede e colocar os
itens ou fluidos no inventário de destino. No entanto, como esta rede **não tem armazenamento**, o barramento de importação não consegue importar
e o barramento de exportação não consegue exportar, então nada acontece.

## Inserindo e Extraindo Por 1 Face

Digamos que você tenha alguma máquina que pode receber entrada e ter sua saída puxada pela mesma face (como um <ItemLink id="appliedenergistics2:tile.BlockCharger" />).
Você pode tanto inserir os ingredientes quanto puxar o resultado combinando os 2 métodos de sub-rede de tubulação:

<GameScene zoom="6" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/import_storage_export_pipe.snbt" />
  <BoxAnnotation min="4 1 1" max="5 1.3 2" color="#dddddd" thickness="1">
    (1) Barramento de Importação: Pode ser filtrado.
  </BoxAnnotation>
  <BoxAnnotation min="2 1 1" max="3 1.3 2" color="#dddddd" thickness="1">
    (2) Barramento de Armazenamento: Pode ser filtrado. Este (e outros barramentos de armazenamento dos quais você queira inserir e puxar itens)
    deve ser o único armazenamento na rede.
  </BoxAnnotation>
  <BoxAnnotation min="2 0 1" max="3 1 2" color="#dddddd" thickness="1">
    (3) Algo Para O Qual Você Quer Inserir e Puxar: Neste caso, um Carregador.
  </BoxAnnotation>
  <BoxAnnotation min="0 1 1" max="1 1.3 2" color="#dddddd" thickness="1">
    (4) Barramento de Exportação: Deve ser filtrado.
  </BoxAnnotation>
  <DiamondAnnotation pos="4.5 0.5 1.5" color="#00ff00">
    Origem
  </DiamondAnnotation>
  <DiamondAnnotation pos="0.5 0.5 1.5" color="#00ff00">
    Destino
  </DiamondAnnotation>
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Interfaces

Acontece que existem [dispositivos](../ae2_mechanics/devices.md) além dos barramentos de importação e de exportação que empurram itens para dentro
e puxam itens para fora do [armazenamento da rede](../ae2_mechanics/import_export_storage.md)!
De relevância aqui é a <ItemLink id="appliedenergistics2:tile.BlockInterface" />. Se um item for inserido e a interface não estiver configurada para mantê-lo em estoque, a interface o
empurrará para o armazenamento da rede, o que podemos explorar de forma semelhante à tubulação de barramento de importação -> barramento de armazenamento. Configurar uma interface para
manter algum item em estoque fará com que ela o puxe do armazenamento da rede, de forma semelhante à tubulação de barramento de armazenamento -> barramento de exportação. Interfaces podem ser configuradas para
manter algumas coisas em estoque e outras não, permitindo que você empurre e puxe remotamente através de barramentos de armazenamento, se por algum motivo você quiser fazer isso.

<GameScene zoom="6" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/interface_pipes.snbt" />
  <BoxAnnotation min="3.7 0 0" max="4 1 1" color="#dddddd" thickness="1">
    Interface
  </BoxAnnotation>
  <BoxAnnotation min="1 0 0" max="1.3 1 1" color="#dddddd" thickness="1">
    Barramento de Armazenamento
  </BoxAnnotation>
  <BoxAnnotation min="3.7 0 2" max="4 1 3" color="#dddddd" thickness="1">
    Barramento de Armazenamento
  </BoxAnnotation>
  <BoxAnnotation min="0 1 2" max="1 1.3 3" color="#dddddd" thickness="1">
    Interface
  </BoxAnnotation>
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Um-Para-Muitos e Muitos-Para-Um (e muitos-para-muitos)

Claro, você não precisa usar apenas um <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> ou <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> ou <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />

<GameScene zoom="3" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/many_to_many_pipe.snbt" />
  <IsometricCamera yaw="185" pitch="30" />
</GameScene>

## Fornecendo Para Múltiplos Locais

A partir de tudo isso, podemos derivar um método para enviar ingredientes de uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> para vários
locais diferentes, como um conjunto de máquinas ou várias faces diferentes de uma mesma máquina.

<GameScene zoom="6" showBackground={false} interactive={false}>
  <ImportStructure src="../assets/structures/fluid_interface_storage.snbt" />
  <BoxAnnotation min="2.7 0 1" max="3 1 2" color="#dddddd" thickness="1">
    Interface (deve ser plana, não bloco inteiro)
  </BoxAnnotation>
  <BoxAnnotation min="1 0 0" max="1.3 1 4" color="#dddddd" thickness="1">
    Barramentos de Armazenamento
  </BoxAnnotation>
  <BoxAnnotation min="0 0 0" max="1 1 4" color="#dddddd" thickness="1">
    Locais para os quais você deseja fornecer padrões (múltiplas máquinas ou múltiplas faces de 1 máquina)
  </BoxAnnotation>
  <IsometricCamera yaw="185" pitch="30" />
</GameScene>