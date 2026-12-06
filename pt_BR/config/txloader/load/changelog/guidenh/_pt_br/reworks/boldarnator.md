---
item_ids:
- gregtech:gt.blockmachines:15556
navigation:
  title: Boldarnator
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15556
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---
# Boldarnator

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15556"/>
</GameScene>
O <Color id="GREEN">Boldarnator</Color> é um multibloco de nível IV para criar e extrair rochas básicas. O <Color id="GREEN">Boldarnator</Color> é uma melhoria direta em relação ao quebrador de rochas de bloco único porque funciona a 300% de velocidade, usa apenas <Color id="BLUE">75%</Color> do EU/t normalmente necessário e oferece <Color id="RED">8</Color> paralelos por nível de tensão. As rochas disponíveis são pedregulho, pedra, obsidiana, basalto, ardósia profunda, rocha do Nether e pedra do End. O único requisito é um catalisador e/ou circuito programado dentro de um barramento de entrada. A lava, a água e o catalisador NÃO são consumidos durante o processamento, portanto o único custo é 1 pó de redstone por obsidiana e 1 pó de pedra luminosa por rocha do Nether. Todo o resto é completamente gratuito. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> Não é mais necessário fornecer lava e água, pois elas já existem na estrutura

## Construção
O <Color id="GREEN">Boldarnator</Color> não possui componentes por nível. O vidro pode ser de qualquer nível e não tem efeito sobre o funcionamento da máquina. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Amp e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclock. A lava e a água são geradas gratuitamente assim que a estrutura é formada e, portanto, NÃO precisam ser colocadas manualmente. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15556"/><ItemImage id="gregtech:gt.blockmachines:15556"/>
- 50-53 <ItemLink id="miscutils:gtplusplus.blockcasings.2"/><ItemImage id="miscutils:gtplusplus.blockcasings.2"/>
- 36 <ItemLink id="gregtech:gt.blockframes:81"/><ItemImage id="gregtech:gt.blockframes:81"/>
- 12 Vidros por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 1+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
O <Color id="GREEN">Boldarnator</Color> pode compartilhar cada um de seus lados para economizar carcaças, vidro, caixas de estrutura e barramentos/escotilhas. Isso inclui os tanques em ambos os lados, mas os fluidos não podem ser trocados sem inverter horizontalmente um dos controladores primeiro (agachar + clique direito com uma chave inglesa). Nenhuma receita usa mais de 0,5A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__quatro__</u> máquinas. 

## Uso
O <Color id="GREEN">Boldarnator</Color> é uma melhoria direta em relação ao quebrador de rochas de bloco único porque funciona a 300% de velocidade, usa apenas 75% do EU/t normalmente necessário e oferece 8 paralelos por nível de tensão. 

O <Color id="GREEN">Boldarnator</Color> tem sete receitas disponíveis, listadas abaixo pelo valor de seu circuito programado. Cinco delas são completamente gratuitas e exigem apenas catalisadores específicos não consumíveis no barramento de entrada. As outras duas consomem 1 pó de redstone por obsidiana e 1 pó de pedra luminosa por rocha do Nether. Apesar de aparecerem como um requisito no NEI, a lava e a água são retiradas diretamente dos tanques em ambos os lados e não precisam estar presentes em uma escotilha de entrada.

1. Pedregulho - Grátis
2. Pedra - Grátis
3. Obsidiana - Consome 1 redstone por operação.
4. Basalto - Grátis. Requer areia das almas e gelo azul no barramento de entrada.
5. Ardósia Profunda - Grátis. Requer areia das almas e bloco de magma no barramento de entrada.
6. Rocha do Nether - Consome 1 pedra luminosa por operação.
7. Pedra do End - Grátis.

O <Color id="GREEN">Boldarnator</Color> é particularmente útil para uma linha de processamento de pedregulho para silício. Triture o pedregulho em cascalho e depois novamente em areia. Eletrolise a areia em pó de dióxido de silício e reaja-o com pó de magnésio para obter um suprimento infinito de silício. O pó de magnésia pode ser eletrolisado de volta em pó de magnésio em um sistema de ciclo fechado sem perdas. Isso também produz um pouco de oxigênio como subproduto.

O <Color id="GREEN">Boldarnator</Color> também é útil para produzir pedregulho para mudas do Thaumcraft, que convertem automaticamente o pedregulho em areia das almas (muda do Nether) ou pedra do End (muda do End). Centrifugue a areia das almas para obter salitre, pó de carvão, areia e petróleo ilimitados. Centrifugue o pó de pedra do End para obter tungstato, pó metálico de platina, areia e hélio ilimitados. Um tutorial em vídeo sobre como configurar isso pode ser encontrado [aqui](https://www.youtube.com/watch?v=-Xvlm86FScA).

Outros usos para o Boldarnator incluem produzir obsidiana suficiente para a Pedreira do End em LuV e pedregulho suficiente para bedróquio em UV (26.244 pedregulhos por lingote).