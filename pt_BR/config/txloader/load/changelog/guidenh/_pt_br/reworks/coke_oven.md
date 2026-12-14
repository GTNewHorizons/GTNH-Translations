---
item_ids:
- gregtech:gt.blockmachines:236
- gregtech:gt.blockmachines:237
- gregtech:gt.blockcasings12:0
navigation:
  title: Forno de Coque
  parent: reworks.md
  icon: gregtech:gt.blockmachines:236
categories:
- Reformulações de Estruturas
author: Skorched
date: 2026-05-27
---

# Forno de Coque
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:236"/>
</GameScene>
O <Color id="GREEN">Forno de Coque</Color> é um multibloco de nível Pedra usado para queimar troncos em carvão vegetal e refinar carvão em coque de carvão. O processo leva 90 segundos por tronco/carvão e produz óleo de creosoto como subproduto. O óleo de creosoto pode ser usado como combustível em fornalhas, na Caldeira do Railcraft, na Caldeira Grande e muito mais. Ele também pode ser usado para fabricar tochas com muita eficiência e produzir lubrificante em uma destilaria, fermentadora ou Torre de Destilação. O Forno de Coque é substituído pelo Forno de Pirólise <ItemImage id="gregtech:gt.blockmachines:15543"/> e pelo Forno de Coque Avançado <ItemImage id="Railcraft:machine.alpha:12"/> em MV.

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> Nova Automação: o forno de coque agora usa Escotilhas de Forno de Coque especiais para automação
> Compartilhamento de Paredes: como agora são multiblocos do GT, eles podem compartilhar paredes!

## Construção
O <Color id="GREEN">Forno de Coque</Color> é um cubo oco cercado por tijolos de forno de coque e um controlador em um dos lados. Interaja com o <Color id="GREEN">Forno de Coque</Color> manualmente pela GUI do controlador ou use <Color id="RED">Escotilhas de Forno de Coque</Color> <ItemImage id="gregtech:gt.blockmachines:237"/> para automatizar a inserção de entradas e a extração de saídas. Uma escotilha pode substituir qualquer tijolo na estrutura. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.

Clique com o botão direito em uma escotilha para abrir a GUI própria dela. Os modos Entrada de Itens e Saída de Itens expõem um espaço de item, e o modo Saída de Fluidos expõe um buffer de 8.000 L. Clique com o botão direito com uma chave de fenda para alternar entre os modos. Cada mudança de modo derruba os itens armazenados e descarta o fluido armazenado. Use uma chave inglesa para alterar a direção da escotilha.

Um <Color id="GREEN">Forno de Coque</Color> com três escotilhas requer 114 tijolos de forno de coque (barras), 54 ferros e 18 bronzes para ser construído. Os tijolos custam 190 areias, 114 argilas e 38 usos da forma de madeira. No entanto, é altamente recomendável coletar muito mais do que isso no início do jogo para construir Fornos de Coque adicionais.

### Requisitos:
- 1 <ItemLink id="gregtech:gt.blockmachines:236"/><ItemImage id="gregtech:gt.blockmachines:236"/>
- 0-25 <ItemLink id="gregtech:gt.blockmachines:237"/><ItemImage id="gregtech:gt.blockmachines:237"/>
- 0+ <ItemLink id="gregtech:gt.blockcasings12"/><ItemImage id="gregtech:gt.blockcasings12"/>

### Compartilhamento de Paredes
<FloatingImage src="../assets/reworks/coke_oven_wallshare.png" displayWidth="128" align="right">
  <ImageAnnotation>
    Um exemplo de um forno de coque quádruplo com compartilhamento de paredes
  </ImageAnnotation>
</FloatingImage>
<Color id="GREEN">Fornos de Coque</Color> podem compartilhar paredes em cada um de seus lados para economizar tijolos de forno de coque e escotilhas de forno de coque. Isso é altamente recomendável, pois economiza uma quantidade significativa de recursos e reduz o número de escotilhas necessárias. Por exemplo, a imagem à direita mostra quatro fornos de coque separados usando todos a mesma escotilha de forno de coque no centro da estrutura.

## Uso
O <Color id="GREEN">Forno de Coque</Color> é usado principalmente para queimar troncos em carvão vegetal, mas existem alguns outros usos específicos, como visto na tabela a seguir. Árvores bonsai são uma excelente maneira de coletar uma quantidade significativa de troncos no início do jogo. Crie bonsais clicando com o botão direito em estacas de cultivo com qualquer muda vanilla — pinheiro e selva são as melhores porque produzem mais por colheita. Outro método é fabricar um Machado Lenhador do Tinker's Construct e derrubar repetidamente árvores de carvalho sagrado, ou qualquer outra árvore gigantesca que possa gerar milhares de troncos de uma só vez. Árvores de carvalho sagrado surgem naturalmente no bioma Sacred Springs e sua muda pode ser obtida como recompensa de missão no Livro de Missões.

O <Color id="GREEN">Forno de Coque</Color> também é usado para refinar carvão em coque de carvão. A diferença é que o coque de carvão tem o dobro do tempo de queima e pode fundir ferro em aço 33% mais rápido no Alto-Forno de Tijolos <ItemImage id="gregtech:gt.blockmachines:140"/>. Coque de cacto e coque de açúcar são alternativas muito semelhantes e renováveis, mas não são nem de longe tão densos em energia. Veja a tabela a seguir para um resumo de todas as receitas disponíveis, que também são visíveis no NEI.

| Duração | Entrada (Tempo de Queima) | Saída (Tempo de Queima) | Subproduto (Tempo de Queima) |
| --------------- | --------------- | --------------- | --------------- |
| 90s | 1 Tronco (300) | 1 Carvão Vegetal (1.600) | 250L de Óleo de Creosoto (1.600) |
| 90s | 1 Carvão (1.600) | 1 Coque de Carvão (3.200) | 500L de Óleo de Creosoto (3.200) |
| 810s | Bloco de Carvão (16.000) | 1 Bloco de Coque de Carvão (32.000) | 4.500L de Óleo de Creosoto (28.800) |
| 25s | 1 Cacto (50) | 1 Carvão Vegetal de Cacto (400) | 30L de Óleo de Creosoto (192) |
| 25s | 1 Carvão Vegetal de Cacto (400) | 1 Coque de Cacto (800) | 30L de Óleo de Creosoto (192) |
| 25s | 1 Cana-de-Açúcar (50) | 1 Carvão Vegetal de Açúcar (400) | 30L de Óleo de Creosoto (192) |
| 25s | 1 Carvão Vegetal de Açúcar (400) | 1 Coque de Açúcar (800) | 30L de Óleo de Creosoto (192) |


## Óleo de Creosoto
<Color id="GREEN">Óleo de Creosoto</Color> é um subproduto de quase todas as receitas do Forno de Coque. Extraia óleo de creosoto manualmente com baldes, células de fluido, tanques chamuscados e supertanques, ou automaticamente com um tubo de fluido conectado à frente de uma escotilha no modo Saída de Fluidos. Armazene o óleo de creosoto em um Tanque do Railcraft, supertanque ou qualquer outro tanque de fluidos. O óleo de creosoto pode ser usado como combustível em diversos lugares, incluindo fornalhas vanilla, a Caldeira do Railcraft e a Caldeira Grande. Ele também pode ser usado para fabricar tochas com muita eficiência e produzir lubrificante em uma destilaria, fermentadora ou Torre de Destilação.

O Forno de Coque para de processar automaticamente quando não há mais espaço para óleo de creosoto ou carvão vegetal/coque. Portanto, ele precisa ser esvaziado de tempos em tempos para continuar funcionando. Isso pode ser feito manual ou automaticamente — veja a seção a seguir para um guia sobre a segunda opção. O óleo de creosoto também pode ser descartado imediatamente quebrando e recolocando o controlador.

# Automação
- **Entrada de Itens** aceita itens pela face frontal. Alimente-a com um funil ou módulo transportador.
- **Saída de Itens** requer um extrator na face frontal. No exemplo abaixo, a escotilha aponta para baixo a partir da camada inferior do forno. O funil diretamente abaixo dela puxa os itens para dentro do baú.
- **Saída de Fluidos** envia óleo de creosoto pela face frontal para um tubo de fluido ou tanque conectado a até 1.000 L/s.

<GameScene width="420" height="280" zoom={3} interactive={true}>
  <ImportStructure src="../assets/reworks/coke_oven.snbt" />
  <ImportPonder src="../assets/reworks/coke_oven.json"/>
</GameScene>