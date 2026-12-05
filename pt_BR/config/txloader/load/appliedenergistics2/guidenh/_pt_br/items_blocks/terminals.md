---
navigation:
  parent: /items_blocks_index.md
  title: Terminais
  icon: appliedenergistics2:item.ItemMultiPart:380
categories:
- devices
item_ids:
- appliedenergistics2:item.ItemMultiPart:380
- appliedenergistics2:item.ItemMultiPart:370
- appliedenergistics2:item.ItemMultiPart:360
- appliedenergistics2:item.ItemMultiPart:340
- appliedenergistics2:item.ItemMultiPart:500
- appliedenergistics2:item.ItemMultiPart:480
- ae2fc:part_level_terminal
- thaumicenergistics:part.base:4632:5
---

# Terminais

<GameScene zoom="6" showBackground={false}>
  <ImportStructure src="../assets/structures/terminals.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Enquanto <ItemLink id="appliedenergistics2:tile.BlockInterface" />s, <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" />s, <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />s e afins são o principal meio pelo qual uma rede AE2 interage com o mundo, os Terminais são o principal meio pelo qual uma rede AE2 interage com *você*. Existem diversas variantes com funções diferentes.

Os terminais herdam a cor do [cabo](cables.md) em que estão montados.

Eles são [subpartes de cabo](../ae2_mechanics/cables_subparts.md).

## Posicionamento do Terminal

Como um terminal costuma ser a primeira [subparte](../ae2_mechanics/cables_subparts.md) que alguém instala, é comum errar e colocá-lo virado para trás. Aqui está um exemplo do que fazer e do que não fazer:

<GameScene width="350" height="250" zoom="6" showBackground={false}>
  <ImportStructure src="../assets/structures/terminal_placement.snbt" />
  <IsometricCamera yaw="195" pitch="30" />

  <LineAnnotation color="#ff3333" from="2.5 .5 .5" to="4.5 2.5 .5" alwaysOnTop={true} thickness="1"/>
  <LineAnnotation color="#ff3333" from="2.5 2.5 .5" to="4.5 .5 .5" alwaysOnTop={true} thickness="1"/>

  <LineAnnotation color="#33ff33" from="-.5 2.5 .5" to="1 .5 .5" alwaysOnTop={true} thickness="1"/>
  <LineAnnotation color="#33ff33" from="1 .5 .5" to="1.5 1 .5" alwaysOnTop={true} thickness="1"/>
</GameScene>

Você ainda tem um terminal e um aceitador de energia, só que agora o terminal está na posição correta e realmente conectado à rede, e tudo cabe em um espaço menor também.

<a name="terminal-ui"></a>

# Busca do Terminal

A caixa de busca aceita termos Regex, então você pode, por exemplo, escrever "gtceu:.*ore" para obter todos os minérios do GregTech. Aprender Regex fica como exercício para o leitor.

# Terminal

<ItemImage id="appliedenergistics2:item.ItemMultiPart:380" scale="4" />

Seu terminal básico, permitindo visualizar e acessar o conteúdo do [armazenamento da rede](../ae2_mechanics/import_export_storage.md) e solicitar itens da sua configuração de [autocriação](../ae2_mechanics/autocrafting.md).

## A Interface

Existem várias seções na interface de um terminal básico:

A seção central dá acesso ao armazenamento da sua rede. Você pode inserir e retirar itens. Existem vários atalhos de mouse/teclado:

-   Clique esquerdo pega um pack inteiro, clique direito pega metade de um pack.
-   Se um item, fluido, etc. puder ser produzido por [autocriação](../ae2_mechanics/autocrafting.md), a tecla vinculada a "selecionar bloco" (geralmente o clique do meio) abre uma interface para especificar a quantidade a ser criada. Você também pode inserir fórmulas como `3*64/2`, ou digitar `=32` para criar apenas o número de itens necessários para atingir 32 no seu armazenamento.
-   Segurar Shift congela os itens exibidos no lugar, impedindo que se reorganizem quando as quantidades mudam ou novos itens entram no sistema.
-   Clicar com o botão direito usando um balde ou outro contêiner de fluido deposita o fluido, e clicar com o botão esquerdo em um fluido no terminal com um contêiner de fluido vazio retira o fluido.

A seção esquerda possui botões de configuração para:

-   Ordenar por diferentes atributos, como nome, mod e quantidade
-   Visualizar armazenados, criáveis ou ambos
-   Visualizar itens, fluidos ou ambos
-   Alterar a ordem de classificação
-   Abrir a janela de configurações detalhadas do terminal
-   Alterar a altura da interface do terminal

À direita existem slots para <ItemLink id="appliedenergistics2:item.ItemViewCell" />s

No canto superior direito da seção central (botão de martelo) abre-se a interface de status da [autocriação](../ae2_mechanics/autocrafting.md), permitindo visualizar o progresso das suas autocriações e o que cada [CPU de Criação](crafting_cpu.md) está fazendo.

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:380" />

<a name="crafting-terminal-ui"></a>

# Terminal de Criação

<ItemImage id="appliedenergistics2:item.ItemMultiPart:360" scale="4" />

O Terminal de Criação é semelhante a um terminal comum, com todas as mesmas configurações e seções, mas com uma grade de criação adicional que é reabastecida automaticamente a partir do [armazenamento da rede](../ae2_mechanics/import_export_storage.md). Tenha cuidado ao clicar com Shift na saída!

Você deve melhorar seu terminal para um terminal de criação o mais rápido possível.

## A Interface

O terminal de criação possui a mesma interface do terminal comum, mas com uma grade de criação adicional no meio.

Existem 2 botões adicionais para esvaziar a grade de criação para o armazenamento da rede ou para o seu inventário.

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:360" />

<a name="pattern-encoding-terminal-ui"></a>

# Terminal de Codificação de Padrões

<ItemImage id="appliedenergistics2:item.ItemMultiPart:340" scale="4" />

O Terminal de Codificação de Padrões é semelhante a um terminal comum, com todas as mesmas configurações e seções, mas com uma interface adicional de codificação de [padrões](patterns.md). Ele se parece com a interface de um terminal de criação, mas esta grade de criação não executa criações de fato.

Você deve ter um desses além de um terminal de criação.

## A Interface

O terminal de codificação de padrões possui a mesma interface do terminal comum, com a adição da interface de codificação de [padrões](patterns.md).

A interface de codificação de padrões possui várias seções:

Um slot para inserir <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:52" />s.

Uma seta grande para codificar o padrão.

Um slot para padrões codificados. Coloque um padrão que já foi codificado neste slot para editá-lo e, em seguida, clique na seta "codificar".

2 abas à direita para alternar o tipo de padrão a ser codificado entre:

-   Criação
-   Processamento

A interface central muda dependendo do tipo de padrão a ser codificado:

-   No modo de criação:
  -   Clique com o botão esquerdo ou arraste do NEI os ingredientes para montar a receita. Clique com o botão direito para remover o ingrediente.
  -   Ativar substituições permite coisas como criar gravetos a partir de qualquer tipo de tábua. Isso deve ser usado apenas quando for absolutamente necessário.
-   Substituições de fluidos permitem usar fluidos armazenados no lugar de baldes de fluidos.
-   Você também pode codificar um padrão diretamente a partir da tela de receitas do NEI.

-   No modo de processamento:
  - Clique com o botão esquerdo, botão direito ou arraste do NEI os ingredientes para especificar as entradas e saídas da receita.
  - Clique com o botão direito com um contêiner de fluido (como um balde ou tanque de fluido) para definir esse fluido como ingrediente em vez do item balde ou tanque.
  - Ao segurar um pack, o clique esquerdo coloca o pack inteiro, e o clique direito coloca um item. Clique com o botão esquerdo em um pack de ingrediente existente para remover o pack inteiro e clique com o botão direito para diminuir o pack em 1. A tecla vinculada a "selecionar bloco" (geralmente o clique do meio) permite especificar uma quantidade exata do item ou fluido.
- Os slots de saída possuem uma saída principal e espaço para quaisquer saídas secundárias das quais você queira que o algoritmo de autocriação tenha conhecimento.
- Tanto os slots de entrada quanto os de saída possuem rolagem, permitindo até 81 diferentes ingredientes e 26 saídas secundárias.
- Você também pode codificar um padrão diretamente a partir da tela de receitas do NEI.

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:340" />

<a name="pattern-access-terminal-ui"></a>

# Terminal de Interfaces ME

<ItemImage id="appliedenergistics2:item.ItemMultiPart:480" scale="4" />

O Terminal de Interfaces ME resolve um problema específico: em uma torre densa de <ItemLink id="appliedenergistics2:tile.BlockInterface" />s e <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" />s, não é possível acessar fisicamente uma interface para inserir novos padrões. It also avoids walking across your base to insert a [pattern](patterns.md). O Terminal de Interfaces ME fornece acesso a todas as Interfaces ME da rede.

## A Interface

Este terminal possui uma interface diferente de todos os outros terminais.

Ele possui configurações para a altura do terminal e quais Interfaces ME exibir.

Cada linha no terminal corresponde a uma Interface ME específica.

As Interfaces ME no terminal são ordenadas pelos blocos aos quais estão conectadas, ou pelo nome que você deu a elas em uma bigorna ou
com uma <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:21" />).

## Receita

<RecipeFor id="appliedenergistics2:item.ItemMultiPart:480" />