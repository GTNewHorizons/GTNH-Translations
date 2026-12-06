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
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Forno de Coque
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:236"/>
</GameScene>
O <Color id="GREEN">Forno de Coque</Color> é um multibloco de nível Pedra usado para queimar troncos em carvão vegetal e refinar carvão em coque de carvão. O processo leva 90 segundos por tronco/carvão e produz óleo de creosoto como subproduto. O óleo de creosoto pode ser usado como combustível em fornalhas, na Caldeira do Railcraft, na Caldeira Grande e muito mais. Ele também pode ser usado para fabricar tochas com muita eficiência e produzir lubrificante em uma destilaria, cervejaria ou Torre de Destilação. O Forno de Coque é substituído pelo Forno de Pirólise <ItemImage id="gregtech:gt.blockmachines:15543"/> e pelo Forno de Coque Avançado <ItemImage id="Railcraft:machine.alpha:12"/> em MV. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> Nova Automação: O forno de coque agora usa Escotilhas de Forno de Coque especiais para automação
> Compartilhamento de Paredes: Como agora são multiblocos do GT, eles podem compartilhar paredes!

## Construção
O <Color id="GREEN">Forno de Coque</Color> é um cubo oco cercado por tijolos de forno de coque e um controlador em um dos lados. Interaja com o <Color id="GREEN">Forno de Coque</Color> manualmente através da interface do controlador, ou use <Color id="RED">Escotilhas de Forno de Coque</Color> <ItemImage id="gregtech:gt.blockmachines:237"/> para automatizar a inserção de entradas e a extração de saídas. A(s) <Color id="RED">escotilha(s) de forno de coque</Color> podem substituir qualquer tijolo em qualquer lugar da estrutura e funcionam em um de três modos disponíveis: entrada, saída (itens) e saída (fluidos). Alterne os modos clicando com o botão direito na escotilha com uma chave de fenda e gire a escotilha clicando com o botão direito nela com uma chave inglesa. A escotilha de forno de coque não possui inventário interno próprio e, portanto, não derruba itens nem anula fluidos ao ser quebrada — apenas o controlador faz isso. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.

Um <Color id="GREEN">Forno de Coque</Color> com três escotilhas requer 114 tijolos de forno de coque (lingotes), 54 ferros e 18 bronzes para ser construído. Os tijolos custam 190 areias, 114 argilas e 38 usos da forma de madeira. No entanto, é altamente recomendável coletar muito mais do que isso no início do jogo para construir Fornos de Coque adicionais.

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:236"/><ItemImage id="gregtech:gt.blockmachines:236"/>
- 0-25 <ItemLink id="gregtech:gt.blockmachines:237"/><ItemImage id="gregtech:gt.blockmachines:237"/>
- 0+ <ItemLink id="gregtech:gt.blockcasings12"/><ItemImage id="gregtech:gt.blockcasings12"/>

### Compartilhamento de Paredes
<FloatingImage src="../assets/reworks/coke_oven_wallshare.png" displayWidth="128" align="right">
  <ImageAnnotation>
    Um exemplo de forno de coque quádruplo compartilhando paredes
  </ImageAnnotation>
</FloatingImage>
Os <Color id="GREEN">Fornos de Coque</Color> podem compartilhar cada um de seus lados para economizar tijolos de forno de coque e escotilhas de forno de coque. Isso é altamente recomendável porque economiza uma quantidade significativa de recursos e reduz o número de escotilhas necessárias. Por exemplo, a imagem à direita retrata quatro fornos de coque separados usando todos a mesma escotilha de forno de coque no centro da estrutura. 

## Uso
O <Color id="GREEN">Forno de Coque</Color> é usado principalmente para queimar troncos em carvão vegetal, mas existem alguns outros usos de nicho, conforme visto na tabela a seguir. Árvores bonsai são uma excelente maneira de coletar uma quantidade significativa de troncos no início do jogo. Crie bonsais clicando com o botão direito em estacas de cultivo com qualquer muda vanilla — abeto e selva são as melhores porque produzem mais por colheita. Outro método é fabricar um Machado Lenhador do Tinker's Construct e colher repetidamente árvores de carvalho sagrado, ou qualquer outra árvore massiva que possa derrubar milhares de troncos de uma vez. Árvores de carvalho sagrado surgem naturalmente no bioma Sacred Springs e sua muda pode ser obtida como recompensa de missão no Livro de Missões.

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
O <Color id="GREEN">Óleo de Creosoto</Color> é um subproduto de quase todas as receitas do Forno de Coque. Extraia o óleo de creosoto manualmente com baldes, células de fluido, tanques chamuscados e super tanques, ou automaticamente com tubos de fluido conectados a uma escotilha de forno de coque. Armazene o óleo de creosoto em um Tanque do Railcraft, super tanque ou qualquer outro tanque de fluido. O óleo de creosoto pode ser usado como combustível em uma variedade de lugares, incluindo fornalhas vanilla, a Caldeira do Railcraft e a Caldeira Grande. Ele também pode ser usado para fabricar tochas com muita eficiência e produzir lubrificante em uma destilaria, cervejaria ou Torre de Destilação.

O Forno de Coque interrompe automaticamente o processamento quando não há mais espaço para óleo de creosoto ou carvão vegetal/coque. Portanto, ele precisa ser esvaziado de tempos em tempos para continuar funcionando. Isso pode ser feito manual ou automaticamente — veja a seção a seguir para um guia sobre a última opção. O óleo de creosoto também pode ser anulado imediatamente quebrando e recolocando o controlador. 

# Automação
O Forno de Coque pode ser totalmente automatizado com escotilhas de forno de coque, conforme visto no vídeo a seguir. As escotilhas de forno de coque não conseguem puxar automaticamente de inventários adjacentes, mas conseguem empurrar automaticamente, o que significa que um funil ou módulo esteira é tudo o que realmente é necessário. Se usar o último, defina o módulo esteira para IMPORTAR, pois ele provavelmente estará conectado ao tubo de itens em vez do inventário em si. 

<GameScene width="420" height="280" zoom={3} interactive={true}>
  <ImportStructure src="../assets/reworks/coke_oven.snbt" />
  <ImportPonder src="../assets/reworks/coke_oven.json"/>
</GameScene>