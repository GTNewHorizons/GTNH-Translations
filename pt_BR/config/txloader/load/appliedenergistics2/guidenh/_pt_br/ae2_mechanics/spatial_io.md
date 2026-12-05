---
navigation:
  parent: /ae2_mechanics_index.md
  title: E/S Espacial
  icon: appliedenergistics2:tile.BlockSpatialPylon
---

# E/S Espacial

A E/S Espacial é uma forma de recortar e colar volumes físicos de espaço no seu mundo. Por meio de uma estrutura multiblock composta por <ItemLink id="appliedenergistics2:tile.BlockSpatialPylon" showIcon="left"/> e <ItemLink id="appliedenergistics2:tile.BlockSpatialIOPort" showIcon="left"/>, ela permite comprimir um volume definido de espaço em uma Célula de Armazenamento Espacial, carregá-la com você e liberar o conteúdo armazenado em qualquer lugar. Você pode até mover molduras de portal do End!

Os Pilones Espaciais podem mover blocos e entidades, o que significa que, se você tiver meios para mover células de armazenamento entre dimensões e automatizar o sistema de E/S Espacial, poderá até usar Pilones Espaciais para teleportar entidades vivas, incluindo jogadores, entre dimensões. No entanto, observe que o custo de energia dos Pilones Espaciais é bem alto. Em períodos em que a geração de energia está apertada, é melhor calcular o custo operacional com antecedência.

# Estrutura Multiblock de Pilone Espacial
A operação da E/S Espacial exige uma área definida, e o volume desse espaço deve ser menor ou igual ao volume da Célula de Armazenamento Espacial utilizada.

A área de efeito é definida pelos blocos de Pilone Espacial. Todos os Pilones Espaciais devem estar na mesma Rede ME; o uso de uma sub-rede é recomendado. Usar blocos de Pilone Espacial adjacentes em 1\*1\*n (n > 1) pode formar um pilar de Pilone Espacial. Vários pilares construirão uma casca quadrada de 1 bloco de espessura, e o espaço dentro dela é a área de efeito do sistema de E/S Espacial. Em outras palavras, a área de efeito da E/S Espacial é um bloco menor do que os limites de toda a estrutura multiblock de Pilone Espacial.

A construção do sistema multiblock de E/S Espacial segue estas regras:
- Cada pilar de Pilone Espacial deve ser composto por pelo menos 2 blocos de Pilone Espacial, e o pilar deve ser uma linha reta.
- Todos os pilares de Pilone Espaciais devem estar na mesma Rede ME, e cada pilar ocupa 1 canal.
  
<GameScene zoom="2" rotateY={200} height="200"  >
    <ImportStructure src="../assets/structures/spatial_io_spatial_pylons_rule.snbt" />
    <BoxAnnotation min="3 0 0" max="5 1 1" color="#EE3333" thickness="1">
      Este pilar de Pilone Espacial está vermelho-escuro, indicando que está sem energia. Pode ser difícil distinguir os dois nesta cena, mas fica muito mais óbvio dentro do jogo.
    </BoxAnnotation>
</GameScene>

- A área de efeito é definida pelos blocos de Pilone Espacial com as coordenadas X, Y e Z máxima e mínima em todo o sistema de Pilone Espacial.
- A área de efeito mínima definida é 1\*1\*1.
- Todos os pilares de Pilone Espaciais devem estar localizados na casca quadrada. Não pode haver nenhum pilar de Pilone Espacial ativo dentro da área de efeito, no interior da casca.
- Texturas válidas de Pilone Espacial irão se conectar.
  - Uma textura roxa pontilhada indica uma estrutura de Pilone Espacial inválida.
  - Pilones Espaciais vermelho-escuros indicam que estão sem energia.
  - Pilones Espaciais vermelho-brilhantes indicam uma estrutura de Pilone Espacial válida, mas a estrutura multiblock não formou uma área de efeito válida.
  - Pilones Espaciais roxo-brilhantes indicam que a estrutura multiblock está totalmente formada.

<GameScene zoom="2"  width ="300" height="200" rotateY={225} >
    <ImportStructure src="../assets/structures/spatial_io_spatial_pylons_rule2.snbt" />
    <Block id="appliedenergistics2:tile.BlockCableBus" nbt='{__guidenh_encoded_keys_v1:[0:{v:{id:"appliedenergistics2:item.ItemMultiPart",Count:1b,Damage:36s},k:"def:6"},1:{v:{},k:"extra:6"}],id:"BlockCableBus",hasRedstone:2}' x="2" z="2"/>
    <BoxAnnotation min="5 0 0" max="0 5 5" color="#EE3333" thickness="1" alwaysOnTop={true}>
      A caixa vermelha mostra os limites da estrutura de Pilone Espacial, e a área de efeito fica dentro da "casca".
    </BoxAnnotation>
    <BoxAnnotation min="4 1 1" max="1 4 4" color="#00ff00" thickness="1">
      A caixa verde é a área de efeito da E/S Espacial. Colocar um novo pilar de Pilone Espacial conectado à mesma rede dentro dessa área resultará em uma estrutura multiblock de Pilone Espacial inválida.
    </BoxAnnotation>
</GameScene>

# Porta de E/S Espacial
A <ItemLink id="appliedenergistics2:tile.BlockSpatialIOPort" showIcon="left"/> é o terminal de controle para operações de E/S Espacial. Ela exibe as informações estatísticas da estrutura multiblock.

Depois de construir todo o sistema, se você quiser executar uma operação de E/S Espacial, coloque uma Célula de Armazenamento Espacial no slot de entrada e envie um pulso de redstone para a Porta de E/S Espacial; o sistema de E/S Espacial então será ativado. Observe que quaisquer blocos e entidades dentro da área de efeito, incluindo você mesmo, serão armazenados dentro da célula. Se você não tiver como escapar, ficará preso na dimensão da Célula de Armazenamento Espacial — um espaço escuro e sem características. Você pode usar isso para pregar peças nos seus amigos!

# Consumo de Energia
Cada ativação da Porta de E/S Espacial consome a energia necessária de uma só vez. O valor é exibido na Porta de E/S Espacial, então prepare [Células de Energia](../items_blocks/energy_cells.md) suficientes com antecedência.

O consumo de energia para uma única operação de E/S Espacial cresce rapidamente com o volume da área de efeito e é influenciado pelo coeficiente de eficiência energética. Em períodos em que a geração de energia está apertada, melhorar a geração de energia é uma escolha sensata.

De forma simples, a eficiência energética tem correlação positiva com o número de Pilones Espaciais que compõem a estrutura multiblock, mas o efeito de redução da eficiência energética sobre o consumo de energia diminui logaritmicamente. Isso significa que alcançar a redução máxima exige uma eficiência energética extremamente alta, o que, por sua vez, exige mais blocos de Pilone Espacial. Considerando o consumo de energia junto aos custos de criação das próprias Células de Energia e blocos de Pilone Espacial, um equilíbrio costuma ser atingido em torno de 50~60% de eficiência.

# Estrutura Operacional Completa
Se você entendeu todas as regras da estrutura multiblock, pode ver que a estrutura abaixo é válida e operacional.

<GameScene zoom="2" width="300" rotateY={200} >
    <ImportStructure src="../assets/structures/spatial_io_mess.snbt" />
    <BoxAnnotation min="7 0 8" max="0 5 0" color="#EE3333" thickness="1">
    </BoxAnnotation>
    <BoxAnnotation min="6 1 7" max="1 4 1" color="#00ff00" thickness="1">
    </BoxAnnotation>
</GameScene>

Porém, ela é bagunçada demais e pouco concisa. Na prática, você pode consultar os projetos estruturais abaixo:
<GameScene zoom="2" width="300" rotateY={200} >
    <ImportStructure src="../assets/structures/spatial_io_simple.snbt" />
    <BoxAnnotation min="9 0 0" max="5 4 4" color="#EE3333" thickness="1">
    </BoxAnnotation>
    <BoxAnnotation min="8 1 1" max="6 3 3" color="#00ff00" thickness="1">
    </BoxAnnotation>
    <BoxAnnotation min="4 0 0" max="0 4 4" color="#EE3333" thickness="1">
    </BoxAnnotation>
    <BoxAnnotation min="3 1 1" max="1 3 3" color="#00ff00" thickness="1">
    </BoxAnnotation>
</GameScene>

Uma estrutura com maior eficiência energética:

<GameScene zoom="2" width="300" rotateY={-135} >
    <ImportStructure src="../assets/structures/spatial_io_efficiency.snbt" />
    <BoxAnnotation min="6 0 6" max="0 5 0" color="#EE3333" thickness="1">
    </BoxAnnotation>
    <BoxAnnotation min="5 1 5" max="1 4 1" color="#00ff00" thickness="1">
    </BoxAnnotation>
</GameScene>

Agora que tudo está pronto, vamos ativar a E/S Espacial!

<GameScene zoom="2" width="400" height="275" rotateY={30}>
    <ImportStructure src="../assets/structures/spatial_io_working.snbt" />
    <ImportPonder src="../assets/ponder/spatial_io_working.json" />
</GameScene>

# Dimensão da Célula de Armazenamento Espacial
O princípio de funcionamento do Pilone Espacial é trocar todo o espaço dentro da área selecionada por um espaço de mesmo tamanho dentro da [Célula de Armazenamento Espacial](../items_blocks/spatial_cells.md). Quando uma nova Célula de Armazenamento Espacial é usada pela primeira vez, a célula cria uma dimensão que corresponde perfeitamente às suas especificações de volume. Em outras palavras, você pode pensar em cada nova Célula de Armazenamento Espacial como preenchida por blocos de ar; na primeira vez em que o Pilone Espacial for usado para troca espacial, ele trocará o volume de ar correspondente da célula de armazenamento.

<Color id="RED">Uma vez que uma Célula de Armazenamento Espacial é usada, você não pode redefini-la, formatá-la ou ajustar seu tamanho. Se desejar usar um tamanho diferente, deverá criar uma nova célula.</Color>

<GameScene zoom="2" width="400" height="200" rotateY={200} offsetX={-80} allowLayerSlider={false} gridButtonEnabled={false}>
    <ImportStructure src="../assets/structures/spatial_io_dimension.snbt" />
    <BoxAnnotation min="-3 2 -2" max="-6 5 1" color="#EE3333" thickness="1">
    Dimensão da Célula de Armazenamento Espacial
    </BoxAnnotation>
    <ImportPonder src="../assets/ponder/spatial_io_dimension.json" />
</GameScene>