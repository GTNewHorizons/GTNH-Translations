---
navigation:
  parent: /ae2_mechanics_index.md
  title: Fabricação Automática
  icon: appliedenergistics2:item.ItemEncodedPattern
---

# Fabricação Automática

### O Grandão

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/structures/autocraft_setup_greebles.snbt" />
  <Block id="minecraft:furnace" x="9" y="1" z="0" facing="north" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

A autocriação é uma das principais funcionalidades do AE2. Em vez de ter que fabricar manualmente a quantidade correta de cada subcomponente, e se matar de trabalhar como um mero *plebeu*, você pode solicitar que o seu sistema ME faça isso por você. É possível, inclusive, fabricar itens automaticamente e enviá-los para outro local, ou manter quantidades específicas de itens em estoque por meio de um comportamento inteligente e autônomo. O sistema também funciona com fluidos e, caso você utilize complementos (addons) que adicionam outros tipos de materiais, como o *essentia* do mod Thaumcraft, ele também consegue lidar com esses itens. É simplesmente excelente.

É um tema bastante complexo, então prepare-se e vamos nessa.

Um sistema de fabricação automática consiste em 3 elementos:
- O elemento que envia a solicitação de criação
- A CPU de criação
- O <ItemLink id="appliedenergistics2:tile.BlockInterface" />.

É isto que acontece:

1.  Algo gera uma solicitação de fabricação. Isso pode ser você, no terminal, clicando em um item que pode ser fabricado automaticamente,
    ou um barramento de exportação ou uma interface equipada com um cartão de fabricação solicitando um dos itens configurados para exportação ou armazenamento.

*   (**IMPORTANTE:** Use o comando que você tiver atribuído a selecionar bloco (geralmente o botão do meio do mouse) para solicitar a fabricação de um item que você já tem no inventário, isso pode entrar em conflito com mods de organização de inventário.

2.  O sistema ME calcula os ingredientes necessários e as etapas de fabricação pré-requisitas para atender à solicitação, e os armazena na CPU de fabricação selecionada.

3.  O <ItemLink id="appliedenergistics2:tile.BlockInterface" /> com o(s) pertinente(s) [padrão](../items_blocks/patterns.md) transfere os ingredientes especificados no padrão para qualquer inventário adjacente.
    No caso de uma receita de bancada de trabalho (um "padrão de criação") isto será um <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" />.
    No caso de uma receita que não envolve fabricação (um "padrão de processamento") Isso será algum outro bloco, máquina ou um mecanismo elaborado controlado por redstone.

4.  O resultado da produção é devolvido ao sistema de alguma forma, seja por meio de um barramento de importação, de uma interface ou inserindo o resultado de volta em uma interface.
    **Observe que um "item que entra no sistema" O evento deve ocorrer; você não pode simplesmente canalizar o resultado para um baú com um <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> nisso.**

5.  Se esse processo de fabricação for um pré-requisito para outro processo na solicitação, os itens serão armazenados na respectiva unidade de processamento de fabricação e, em seguida, utilizados nesse processo.

## Receitas Recursivas

Uma coisa que o algoritmo de criação automática não consegue lidar são receitas recursivas. Por exemplo, receitas de duplicação como
"1 Pó de redstone = 2 Pó de redstone", a partir do lançamento de redstone em uma piscina de mana do Botania. No entanto, [existe uma maneira de lidar com essas receitas.](../tricks_example/recursive_crafting_setup.md)

# Padrões

<ItemImage id="appliedenergistics2:item.ItemEncodedPattern" scale="4" />

Padrões são criados em um <ItemLink id="appliedenergistics2:item.ItemMultiPart:340" /> sem modelos em branco.

Existem vários tipos diferentes de padrão para coisas diferentes:

*   <ItemLink id="appliedenergistics2:item.ItemEncodedPattern" /> codificam receitas criadas em uma mesa de trabalho. Elas podem ser colocadas diretamente em um <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" /> para conseguir
    eles podem criar o resultado sempre que tiverem os ingredientes, mas seu principal uso é em um <ItemLink id="appliedenergistics2:tile.BlockInterface" /> ao lado de um montador molecular.
    As ME Interfaces apresentam um comportamento especial nesse caso e enviarão o padrão correspondente, juntamente com os ingredientes, para os montadores adjacentes.
    Como os montadores ejetam automaticamente os resultados das produções para inventários adjacentes, basta um montador conectado a uma interface para automatizar padrões de fabricação.

***

*   <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" /> são a fonte de grande parte da flexibilidade na automação de fabricação. Eles representam o tipo mais genérico, indicando simplesmente "se uma interface enviar estes ingredientes para inventários adjacentes, o sistema ME receberá os itens resultantes em algum momento, seja em um futuro próximo ou distante". É por meio deles que você pode automatizar a fabricação usando praticamente qualquer máquina proveniente de mods, além de fornalhas e dispositivos similares. Como sua aplicação é bastante abrangente sem se importar com o que ocorre entre o envio dos ingredientes e o recebimento do resultado , é possível realizar operações bastante inusitadas, como, por exemplo, você pode inserir ingredientes em uma complexa cadeia de produção industrial, que organiza itens, recebe insumos de fazendas com produção infinita ou até mesmo imprime o roteiro completo do filme Bee Movie, e o sistema ME não se importa, desde que o resultado final corresponda ao padrão especificado. Na verdade, o sistema nem sequer leva em conta se os ingredientes têm qualquer relação com o resultado. Você poderia definir, por exemplo, que "1 tábua de madeira de cerejeira = 1 estrela do Nether" e fazer com que sua fazenda de Wither elimine um Wither sempre que receber tábuas de madeira de cerejeira; o sistema funcionaria perfeitamente.

A fonte também registra <ItemLink id="appliedenergistics2:item.ItemTunnelPattern" />, uma variante de padrão de processamento utilizada apenas por configurações do tipo túnel.

Múltiplos <ItemLink id="appliedenergistics2:tile.BlockInterface" /> Padrões idênticos são suportados e funcionam em paralelo. Além disso, você pode ter um padrão, Por exemplo, 8 blocos de pedra bruta equivalem a 8 unidades de pedra, em vez de 1 bloco de pedra bruta equivaler a 1 unidade de pedra, além disso, a interface inserirá 8 blocos de pedra bruta no seu sistema de fundição a cada operação, em vez de um por vez.

Com um [Matriz de Otimização de Padrões](../items_blocks/pattern_optimization_matrix.md) quando conectada à rede, a tela de confirmação de fabricação pode otimizar o tamanho dos lotes de esquemas. A interface também deve estar com a opção **Permitir otimização de esquemas** ativada.

## A forma mais geral de "padrão"

Na verdade, existe uma forma ainda mais "geral" de "padrão" do que um padrão de processamento. Um <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> pode ser configurado com um cartão de criação emitir um sinal de redstone para realizar uma fabricação. Esse "padrão" não define e nem leva em conta os ingredientes necessários.
Ele apenas indica: "Se você emitir um sinal de redstone a partir deste emissor de nível, o sistema ME receberá este item em algum momento, seja em um futuro próximo ou distante". Isso é geralmente utilizado para ativar e desativar fazendas automáticas infinitas que não exigem insumos, ou para acionar um sistema que lida com receitas recursivas (as quais o sistema de autocrafting padrão não consegue processar), como, por exemplo, "1 pedregulho = 2 pedregulho"
se você tiver uma máquina que duplica pedregulhos.

# A CPU de Criação

<GameScene zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/crafting_cpus.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

As CPUs de processamento gerenciam solicitações ou tarefas de fabricação. Elas armazenam os ingredientes intermediários enquanto tarefas de fabricação com múltiplas etapas estão sendo executadas, além disso, determinam a dimensão máxima dessas tarefas e, até certo ponto, a velocidade com que são concluídas. Elas são estruturas do tipo multibloco e devem ter o formato de um prisma retangular, contendo pelo menos um componente de armazenamento de fabricação.

CPUs são fabricadas a partir de:

*   (Requer) [Criação de espaços de armazenamento](../items_blocks/crafting_cpu.md), disponível em todos os tamanhos de célula padrão (1k, 4k, 16k, 64k, 256k). eles armazenam os ingredientes e
    ingredientes intermediários envolvidos em uma produção, por isso, são necessários espaços de armazenamento maiores ou em maior quantidade para que a CPU possa processar tarefas de produção que envolvam mais ingredientes.
*   (Opcional) <ItemLink id="appliedenergistics2:tile.BlockAdvancedCraftingUnit" />, Eles fazem com que o sistema envie lotes de ingredientes a partir de interfaces com maior frequência. Isso permite, por exemplo, que uma interface cercada por 6 montadores moleculares envie ingredientes para todos os 6 de uma só vez e, assim, os utilize, em vez de apenas um.
*   (Opcional) <ItemLink id="appliedenergistics2:tile.BlockCraftingMonitor" />, Eles exibem a tarefa que a CPU está executando no momento. Podem ser coloridos através de um <ItemLink id="appliedenergistics2:item.ToolColorApplicator" />
*   (Opcional) <ItemLink id="appliedenergistics2:tile.BlockCraftingUnit" />, Eles simplesmente preenchem o espaço a fim de tornar a CPU um prisma retangular.

Cada CPU de processamento lida com 1 solicitação ou tarefa; portanto, se você quiser solicitar tanto um processador de cálculos quanto 256 blocos de pedra lisa de uma só vez, precisará de 2 multiblocos de CPU.

Eles podem ser configurados para lidar com solicitações provenientes de jogadores, de automação (barramentos de exportação e interfaces) ou de ambos.

# Interfaces ME

<Row>
<BlockImage id="appliedenergistics2:tile.BlockInterface" scale="4" />

<BlockImage id="appliedenergistics2:tile.BlockInterface" meta="0" nbt='{LOCK_CRAFTING_MODE:"NONE",orientation_up:"DOWN",BLOCK:"NO",PATTERN_OPTIMIZATION:"YES",waitingToSend:[],priority:0,orientation_forward:"SOUTH",INSERTION_MODE:"DEFAULT",inv:{item0:{},item2:{},item1:{},item8:{},item7:{},item4:{},item3:{},item6:{},item5:{}},proxy:{p:0,g:457L,k:-1L},ADVANCED_BLOCKING_MODE:"DEFAULT",id:"BlockInterface",pointAt:1,SMART_BLOCK:"NO",FUZZY_MODE:"IGNORE_ALL",INTERFACE_TERMINAL:"YES"}' />

<GameScene zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/cable_interface.snbt" />
</GameScene>
</Row>

<ItemLink id="appliedenergistics2:tile.BlockInterface" /> são a principal forma pela qual seu sistema de fabricação automática interage com o mundo. Eles empurram os ingredientes para dentro seus [padrões](../items_blocks/patterns.md) para inventários adjacentes, e itens podem ser inseridos neles para inseri-los na rede. Frequentemente um canal pode ser economizado direcionando a saída de uma máquina de volta para uma interface próxima (geralmente aquela que enviou os ingredientes) em vez de usar um <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> trazer a saída da máquina para dentro da rede.

Vale destacar que, como eles fornecem os ingredientes diretamente do [armazenamento para materiais](../items_blocks/crafting_cpu.md#crafting-storage) em uma CPU de fabricação, na verdade, eles nunca contêm os ingredientes em seu inventário, por isso não é possível extrair itens deles por meio de tubulações. É necessário usar uma interface para transferir os itens para outro inventário (como um barril) e, então, realizar a extração a partir dele.

Vale ressaltar também que a interface precisa processar TODOS os ingredientes de uma só vez, ela não consegue lidar com lotes parciais. Isso é algo que pode ser aproveitado.

As interfaces ME têm uma interação especial com as interfaces em [sub-redes](subnetworks.md): se a interface não estiver modificada (nada nos campos de solicitação) a interface irá ignorar completamente a interface anterior e encaminhar a mensagem diretamente para a sub-rede. [armazenamento](../ae2_mechanics/import_export_storage.md), ignorando a interface e não a preenchendo com lotes de receitas e, mais importante, não inserindo o próximo lote enquanto não houver espaço no armazenamento.

Múltiplas interfaces com padrões idênticos são suportadas e operam em paralelo.

As ME Interfaces tentarão distribuir seus lotes de forma cíclica por todas as suas faces, utilizando, assim, todas as máquinas conectadas em paralelo.

## Variantes

Esta variante não conta com os blocos de interface padrão, direcionais e planos presentes nas versões mais recentes do AE2. O bloco de interface conecta-se à rede e realiza a importação ou exportação a partir de suas faces, a interface plana, por sua vez, é um componente acoplado a cabos que permite uma instalação mais compacta, não oferecendo conexão com a rede em sua face frontal. É possível converter interfaces padrão em interfaces planas (e vice-versa) utilizando uma grade de fabricação.

## Configurações

As interfaces ME possuem diversos modos:

*   O **Modo de Bloqueio** impede que a interface envie um novo lote de ingredientes caso já existam ingredientes na máquina.
*   O **Fabricação de Fechaduras** permite bloquear a interface sob diversas condições de redstone, ou até que o resultado da
    criação anterior seja inserido nessa interface específica.
*   A interface pode ser exibida ou ocultada em <ItemLink id="appliedenergistics2:item.ItemMultiPart:480" />.

## Prioridade

É possível definir prioridades clicando no ícone de chave inglesa no canto superior direito da interface gráfica. No caso de várias prioridades [padrões](../items_blocks/patterns.md)
Para um mesmo item, padrões em uma interface de maior prioridade serão utilizados em detrimento de padrões em uma interface de menor prioridade, a menos que a rede não disponha dos elementos necessários para o padrão de maior prioridade.

# Montadores Moleculares

<BlockImage id="appliedenergistics2:tile.BlockMolecularAssembler" scale="4" />

O <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" /> recebe os itens inseridos e executa a operação definida por uma função adjacente. <ItemLink id="appliedenergistics2:tile.BlockInterface" />, ou o elemento inserido <ItemLink id="appliedenergistics2:item.ItemEncodedPattern" />, em seguida, envia o resultado para inventários adjacentes.

Sua principal utilização é ao lado de um <ItemLink id="appliedenergistics2:tile.BlockInterface" />. As interfaces ME têm um comportamento especial neste caso. e enviará informações sobre o padrão correspondente, juntamente com os ingredientes, para os montadores adjacentes. Como os montadores ejetam automaticamente os resultados das produções para inventários adjacentes (e, consequentemente, para os espaços de retorno da interface), basta um montador conectado a uma interface para automatizar padrões de produção.

<GameScene zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/assembler_tower.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>
