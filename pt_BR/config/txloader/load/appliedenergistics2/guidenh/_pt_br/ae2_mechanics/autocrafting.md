---
navigation:
  parent: /ae2_mechanics_index.md
  title: Fabricação Automática
  icon: appliedenergistics2:item.ItemEncodedPattern
---

# Fabricação Automática

### O Grande Recurso

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/structures/autocraft_setup_greebles.snbt" />
  <Block id="minecraft:furnace" x="9" y="1" z="0" facing="north" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

A fabricação automática (autocrafting) é uma das principais funções do AE2. Em vez de ter que fabricar manualmente a quantidade correta de cada subingrediente
e trabalhar duro como um *plebeu*, você pode pedir para o seu sistema ME fazer isso por você. Ou fabricar itens automaticamente e exportá-los para algum lugar.
Ou manter automaticamente certas quantidades de itens em estoque por meio de um comportamento emergente inteligente. Isso também funciona com fluidos e, se você tiver
certos addons para tipos extras de materiais de mods, como essentia do Thaumcraft, com esses materiais também. É muito bom.

É um tópico bem complexo, então aperte os cintos e vamos lá.

Uma configuração de fabricação automática consiste em 3 coisas:
- O que envia o pedido de fabricação
- A CPU de fabricação
- A <ItemLink id="appliedenergistics2:tile.BlockInterface" />.

Veja o que acontece:

1.  Algo cria um pedido de fabricação. Pode ser você no terminal clicando em algo que possa ser fabricado automaticamente,
    ou um barramento de exportação ou interface com um cartão de fabricação solicitando um dos itens que estão configurados para exportar/estocar.

-   (**IMPORTANTE:** use a tecla vinculada a "escolher bloco" (geralmente o botão do meio do mouse) para solicitar a fabricação de algo que você já tem em estoque; isso pode entrar em conflito com mods de organização de inventário),

2.  O sistema ME calcula os ingredientes necessários e as etapas de fabricação pré-requisito para atender ao pedido, e os armazena na CPU de fabricação selecionada

3.  A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> com o [padrão](../items_blocks/patterns.md) relevante envia os ingredientes especificados no padrão para qualquer inventário adjacente.
    No caso de uma receita de bancada de trabalho (um "padrão de fabricação"), este será um <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" />.
    No caso de uma receita que não seja de bancada (um "padrão de processamento"), será algum outro bloco, máquina ou uma configuração elaborada controlada por redstone.

4.  O resultado da fabricação retorna ao sistema de alguma forma, seja por barramento de importação, interface ou empurrando o resultado de volta para uma interface.
    **Observe que deve ocorrer um evento de "item entrando no sistema"; você não pode simplesmente canalizar o resultado para um baú com um <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> acoplado a ele.**

5.  Se essa fabricação for um pré-requisito para outra fabricação no pedido, os itens são armazenados nessa CPU de fabricação e, em seguida, usados nessa fabricação.

## Receitas Recursivas

Uma coisa que o algoritmo de fabricação automática *não consegue* lidar são receitas recursivas. Por exemplo, receitas de duplicação como
"1 pó de redstone = 2 pós de redstone", ao jogar redstone em uma piscina de mana do Botania. No entanto, existe [uma maneira de lidar com essas receitas.](../tricks_example/recursive_crafting_setup.md)

# Padrões

<ItemImage id="appliedenergistics2:item.ItemEncodedPattern" scale="4" />

Os padrões são feitos em um <ItemLink id="appliedenergistics2:item.ItemMultiPart:340" /> a partir de padrões em branco.

Existem vários tipos diferentes de padrões para coisas diferentes:

-   <ItemLink id="appliedenergistics2:item.ItemEncodedPattern" />s codificam receitas feitas em uma bancada de trabalho. Eles podem ser colocados diretamente em um <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" /> para fazê-lo
    fabricar o resultado sempre que receber os ingredientes, mas seu uso principal é em uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> ao lado de um montador molecular.
    Interfaces ME têm um comportamento especial nesse caso e enviarão o padrão relevante junto com os ingredientes para os montadores adjacentes.
    Como os montadores ejetam automaticamente os resultados das fabricações para inventários adjacentes, um montador em uma interface é tudo o que é necessário para automatizar padrões de fabricação.

***

-   <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" />s são de onde vem grande parte da flexibilidade na fabricação automática. Eles são o tipo mais generalizado, simplesmente
    dizendo "se uma interface enviar esses ingredientes para inventários adjacentes, o sistema ME receberá esses itens em algum momento no
    futuro próximo ou distante". Eles são a forma como você fará fabricação automática com quase qualquer máquina de mods, ou fornalhas e afins. Por serem tão
    gerais no uso e não se importarem com o que acontece entre o envio dos ingredientes e o recebimento do resultado, você pode fazer coisas bem malucas, como enviar
    os ingredientes para uma cadeia de produção industrial inteira e complexa que separará coisas, receberá outros ingredientes de fazendas de produção
    infinita, imprimirá o roteiro inteiro de Bee Movie — o sistema ME não se importa, desde que receba o resultado especificado pelo padrão. Na verdade,
    ele nem se importa se os ingredientes têm alguma relação com o resultado. Você poderia dizer a ele "1 tábua de cerejeira = 1 estrela do Nether" e fazer
    sua fazenda de Wither matar um Wither ao receber tábuas de cerejeira, e isso funcionaria.

O código-fonte também registra o <ItemLink id="appliedenergistics2:item.ItemTunnelPattern" />, uma variante de padrão de processamento usada apenas por configurações de padrões de túnel.

Múltiplas <ItemLink id="appliedenergistics2:tile.BlockInterface" />s com padrões idênticos são suportadas e funcionam em paralelo. Além disso, você pode ter um padrão que diga,
por exemplo, 8 pedregulhos = 8 pedras em vez de 1 pedregulho = 1 pedra, e a interface inserirá 8 pedregulhos na
sua configuração de fundição a cada operação, em vez de um por vez.

Com uma [Matriz de Otimização de Padrões](../items_blocks/pattern_optimization_matrix.md) conectada à rede, a tela de confirmação de fabricação pode otimizar o tamanho dos lotes de padrões. A interface também deve ter a opção **Permitir otimização de padrões** ativada.

## A Forma Mais Geral de "Padrão"

Na verdade, existe uma forma ainda mais "geral" de "padrão" do que um padrão de processamento. Um <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> com um cartão de fabricação pode ser configurado
para emitir um sinal de redstone a fim de fabricar algo. Esse "padrão" não define nem se importa com os ingredientes.
Tudo o que ele diz é "Se você emitir redstone deste emissor de nível, o sistema ME receberá este item em algum momento no
futuro próximo ou distante". Isso geralmente é usado para ativar e desativar fazendas infinitas que não requerem ingredientes de entrada,
ou para ativar um sistema que lida com receitas recursivas (que a fabricação automática padrão não consegue entender), como, por exemplo, "1 pedregulho = 2 pedregulhos"
se você tiver uma máquina que duplica pedregulhos.

# A CPU de Fabricação

<GameScene zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/crafting_cpus.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

As CPUs de fabricação gerenciam pedidos/tarefas de fabricação. Elas armazenam os ingredientes intermediários enquanto tarefas de fabricação com várias etapas estão
sendo executadas, e afetam o quão grandes as tarefas podem ser e, até certo ponto, a rapidez com que são concluídas. Elas são multiblocos e
devem ser prismas retangulares com pelo menos 1 armazenamento de fabricação.

As CPUs de fabricação são feitas de:

-   (Obrigatório) [Armazenamentos de fabricação](../items_blocks/crafting_cpu.md), disponíveis em todos os tamanhos de célula padrão (1k, 4k, 16k, 64k, 256k). Eles armazenam os ingredientes e
    ingredientes intermediários envolvidos em uma fabricação, portanto armazenamentos maiores ou em maior quantidade são necessários para que a CPU lide com tarefas de fabricação
    com mais ingredientes.
-   (Opcional) <ItemLink id="appliedenergistics2:tile.BlockAdvancedCraftingUnit" />s, que fazem o sistema enviar lotes de ingredientes das interfaces com mais frequência.
    Isso permite, digamos, que uma interface cercada por 6 montadores moleculares envie ingredientes para (e assim use) todos os 6 ao mesmo tempo em vez de apenas um.
-   (Opcional) <ItemLink id="appliedenergistics2:tile.BlockCraftingMonitor" />s, que exibem a tarefa que a CPU está executando no momento. Eles podem ser coloridos através de um <ItemLink id="appliedenergistics2:item.ToolColorApplicator" />
-   (Opcional) <ItemLink id="appliedenergistics2:tile.BlockCraftingUnit" />s, que simplesmente preenchem espaço para tornar a CPU um prisma retangular.

Cada CPU de fabricação lida com 1 pedido ou tarefa, então se você quiser solicitar tanto um processador de cálculo quanto 256 pedras lisas ao mesmo tempo, precisará de 2 multiblocos de CPU.

Elas podem ser configuradas para lidar com pedidos de jogadores, automação (barramentos de exportação e interfaces) ou ambos.

# Interfaces ME

<Row>
<BlockImage id="appliedenergistics2:tile.BlockInterface" scale="4" />

<BlockImage id="appliedenergistics2:tile.BlockInterface" meta="0" nbt='{LOCK_CRAFTING_MODE:"NONE",orientation_up:"DOWN",BLOCK:"NO",PATTERN_OPTIMIZATION:"YES",waitingToSend:[],priority:0,orientation_forward:"SOUTH",INSERTION_MODE:"DEFAULT",inv:{item0:{},item2:{},item1:{},item8:{},item7:{},item4:{},item3:{},item6:{},item5:{}},proxy:{p:0,g:457L,k:-1L},ADVANCED_BLOCKING_MODE:"DEFAULT",id:"BlockInterface",pointAt:1,SMART_BLOCK:"NO",FUZZY_MODE:"IGNORE_ALL",INTERFACE_TERMINAL:"YES"}' />

<GameScene zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/cable_interface.snbt" />
</GameScene>
</Row>

As <ItemLink id="appliedenergistics2:tile.BlockInterface" />s são a principal maneira pela qual seu sistema de fabricação automática interage com o mundo. Elas enviam os ingredientes de
seus [padrões](../items_blocks/patterns.md) para inventários adjacentes, e itens podem ser inseridos nelas para serem enviados à rede. Frequentemente,
um canal pode ser economizado canalizando a saída de uma máquina de volta para uma interface próxima (geralmente a mesma que enviou os ingredientes)
em vez de usar um <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> para puxar a saída da máquina para a rede.

Vale ressaltar que, como elas enviam os ingredientes diretamente do [armazenamento de fabricação](../items_blocks/crafting_cpu.md#crafting-storage) em uma CPU de fabricação, elas
na verdade nunca contêm os ingredientes em seu inventário, portanto você não pode extrair itens delas com tubos. Você precisa fazer a interface enviar
para outro inventário (como um barril) e então extrair dele.

Também vale ressaltar que a interface precisa enviar TODOS os ingredientes de uma vez; ela não pode enviar meios-lotes. Isso é útil
para explorar.

Interfaces ME têm uma interação especial com interfaces em [sub-redes](subnetworks.md): se a interface não estiver modificada (nada nos espaços de solicitação),
a interface pulará a interface completamente e enviará diretamente para o [armazenamento](../ae2_mechanics/import_export_storage.md) daquela sub-rede,
pulando a interface e não a enchendo com lotes de receitas e, mais importante, não inserindo o próximo lote até que haja espaço no armazenamento.

Múltiplas interfaces com padrões idênticos são suportadas e funcionam em paralelo.

Interfaces ME tentarão distribuir seus lotes de forma alternada (round-robin) para todas as suas faces, usando assim todas as máquinas conectadas em paralelo.

## Variantes

Esta versão não possui os blocos de interface normal, direcional e plana encontrados no AE2 mais recente. Seu bloco de interface conecta-se à rede e importa ou exporta por suas faces; a interface plana é uma subparte de cabo que permite posicionamento compacto e não fornece conexão de rede em sua face frontal. Interfaces normais e planas podem ser convertidas em uma grade de fabricação.

## Configurações

Interfaces ME possuem uma variedade de modos:

-   **Modo de Bloqueio** impede que a interface envie um novo lote de ingredientes se já houver
    ingredientes na máquina.
-   **Travar Fabricação** pode travar a interface sob várias condições de redstone, ou até que o resultado da
    fabricação anterior seja inserido nessa interface específica.
-   A interface pode ser exibida ou ocultada em <ItemLink id="appliedenergistics2:item.ItemMultiPart:480" />s.

## Prioridade

As prioridades podem ser definidas clicando na chave inglesa no canto superior direito da interface gráfica (GUI). No caso de vários [padrões](../items_blocks/patterns.md)
para o mesmo item, os padrões na interface com maior prioridade serão usados em vez dos padrões na interface com menor prioridade,
a menos que a rede não tenha os ingredientes para o padrão de maior prioridade.

# Montadores Moleculares

<BlockImage id="appliedenergistics2:tile.BlockMolecularAssembler" scale="4" />

O <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" /> recebe itens inseridos nele e executa a operação definida por uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> adjacente,
ou pelo <ItemLink id="appliedenergistics2:item.ItemEncodedPattern" /> inserido,
e então envia o resultado para inventários adjacentes.

Seu uso principal é ao lado de uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />. Interfaces ME têm um comportamento especial nesse caso
e enviarão informações sobre o padrão relevante junto com os ingredientes para os montadores adjacentes. Como os montadores ejetam automaticamente os resultados das
fabricações para inventários adjacentes (e assim para os espaços de retorno da interface), um montador em uma interface
é tudo o que é necessário para automatizar padrões de fabricação.

<GameScene zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/assembler_tower.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>