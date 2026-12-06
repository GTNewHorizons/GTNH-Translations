---
item_ids:
- gregtech:gt.blockmachines:1033
navigation:
  title: Spinmatron-2737
  parent: multis.md
  icon: gregtech:gt.blockmachines:1033
categories:
- New Multiblocks
author: Skorched
date: 2026-05-25
---

# Spinmatron-2737
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:1033" />
</GameScene>
O <Color id="GREEN">Spinmatron-2737</Color> é um multiblock de nível ZPM para centrifugação em massa de pós, líquidos e outros itens em seus subcomponentes ou elementos constituintes. No modo padrão (standard mode), o <Color id="GREEN">Spinmatron</Color> é uma melhoria direta em relação à Centrífuga Industrial (Industrial Centrifuge) <ItemImage id="gregtech:gt.blockmachines:15512"/>, pois funciona a <Color id="RED">300%</Color> de velocidade, usa apenas <Color id="BLUE">70%</Color> do EU/t normalmente exigido e oferece <Color id="GREEN">4</Color> paralelos por soma do nível de turbina (turbine tier). Turbinas não enormes (non-huge turbines) contribuem com menos paralelos e devem ser evitadas. Ele também tem pulos de nível (tier skips) ilimitados, o que significa que pode executar qualquer receita independentemente da tensão. O <Color id="GREEN">Spinmatron</Color> exige $$\text{Nível da Receita} \times 10\text{ L/s}$$ de querosene (kerosene) para funcionar OU a mesma quantidade de fluido de propulsão biocatalisado (biocatalyzed propulsion fluid) para multiplicar ainda mais o número de paralelos por 1.25.

O <Color id="GREEN">Spinmatron</Color> também tem três modos (Leve / Light, Padrão / Standard ou Pesado / Heavy) que afetam seu desempenho e suas capacidades. O modo Leve concede um bônus de velocidade de +100%, mas o nível máximo da receita é limitado a $$\text{Nível de Tensão} - 3$$. O Modo Padrão é descrito acima. O Modo Pesado divide o número de paralelos por 32, exige uma estrutura T3 e requer fluido de propulsão biocatalisado. O modo Pesado só deve ser usado nos casos que exijam especificamente isso. 
<br clear="all"/>

## Construção:
O <Color id="GREEN">Spinmatron</Color> tem quatro níveis de estrutura (structure tiers) correlacionados ao material das caixas de estrutura (frame boxes) e dos blocos centrais de rotor (central rotor blocks). Cada nível de estrutura concede 2 espaços de turbina (turbine slots) adicionais dentro do controlador para aumentar o número máximo de paralelos. Barramentos/escotilhas podem substituir qualquer carcaça à prova de vibração (vibration-safe casing)<ItemImage id="gregtech:gt.blockcasings12:9"/> em qualquer parte da estrutura. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> são suportadas, mas os overclocks são limitados ao nível da escotilha + 1. Use uma chave de fenda (screwdriver) no controlador para desativar as animações. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro e a quantidade de projetores segurados em uma única pilha para determinar o nível geral da estrutura.

As turbinas em si NÃO vão nos conjuntos de rotor (rotor assemblies). Em vez disso, coloque-as no controlador nas configurações do controlador de câmara (chamber controller settings). Elas ainda aparecerão visualmente nos conjuntos de rotor sem de fato estarem colocadas lá. Clique com o botão direito no controlador com uma chave de fenda para alternar entre texturas de turbina estáticas e animadas. As configurações do controlador de câmara também têm a opção de ativar o fluido de propulsão biocatalisado T2; o <Color id="GREEN">Spinmatron</Color> não detecta automaticamente quando ele está presente dentro da máquina no lugar do querosene. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:1033"/><ItemImage id="gregtech:gt.blockmachines:1033"/>
- 550-711 <ItemLink id="gregtech:gt.blockcasings12:9"/><ItemImage id="gregtech:gt.blockcasings12:9"/>
- 264 <ItemLink id="GoodGenerator:supercriticalFluidTurbineCasing"/><ItemImage id="GoodGenerator:supercriticalFluidTurbineCasing"/>
- 160 <ItemLink id="gregtech:gt.blockcasings9"/><ItemImage id="gregtech:gt.blockcasings9"/>
- 144 <ItemLink id="gregtech:gt.blockglass1:6"/><ItemImage id="gregtech:gt.blockglass1:6"/>
- 81 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks"/>
- 56 Bloco Central de Rotor (por nível do multi) <ItemImage id="gregtech:gt.blockmetal4:13"/>
- 54 <ItemLink id="miscutils:gtplusplus.blockcasings.5:2"/><ItemImage id="miscutils:gtplusplus.blockcasings.5:2"/>
- 24 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.1"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.1"/>
- 9 Caixa de Estrutura (por nível do multi) <ItemImage id="miscutils:blockFrameGtPikyonium64B"/>
- 8 <ItemLink id="gregtech:gt.blockmachines:30010"/> <ItemImage id="gregtech:gt.blockmachines:30010"/>
- 1+ Escotilha de Energia (qualquer carcaça à prova de vibração) <ItemImage id="gregtech:gt.blockmachines:40"/>
- 1 Escotilha de Manutenção (qualquer carcaça à prova de vibração) <ItemImage id="gregtech:gt.blockmachines:90"/>
- 0+ Barramento de Entrada (qualquer carcaça à prova de vibração) <ItemImage id="gregtech:gt.blockmachines:70"/>
- 0+ Escotilha de Entrada (qualquer carcaça à prova de vibração) <ItemImage id="gregtech:gt.blockmachines:50"/>
- 0+ Barramento de Saída (qualquer carcaça à prova de vibração) <ItemImage id="gregtech:gt.blockmachines:80"/>
- 0+ Escotilha de Saída (qualquer carcaça à prova de vibração) <ItemImage id="gregtech:gt.blockmachines:60"/>
### Compartilhamento de Paredes (Wallsharing):
Os <Color id="GREEN">Spinmatrons</Color> podem compartilhar cada uma de suas laterais para economizar carcaças, conjuntos de rotor e barramentos/escotilhas. No entanto, isso não inclui as turbinas em si, pois elas ficam armazenadas dentro do controlador. 

## Uso:
No modo padrão, o <Color id="GREEN">Spinmatron</Color> é uma melhoria direta em relação à Centrífuga Industrial, pois funciona a 300% de velocidade, usa apenas 70% do EU/t normalmente exigido e oferece 4 paralelos por soma do nível de turbina. Turbinas enormes (huge turbines) são as mais eficazes, já que turbinas grandes/normais/pequenas contribuem apenas com 75%/50%/25% de seu valor de nível para a soma total. Por exemplo, um Spinmatron com duas turbinas enormes de adamantium (Nível 10) tem um total de 4 x (10+10) = 80 paralelos.

O Spinmatron tem três modos de operação, listados abaixo. Altere os modos em "display machine information" na interface gráfica (GUI) do controlador. O modo Leve é excelente para receitas de níveis mais baixos, como favos (combs) e pós impuros (impure dusts). O modo Padrão é ideal para receitas de níveis mais altos acima da restrição de $$\text{Nível de Tensão} - 3$$. E o modo Pesado só deve ser usado nos casos que exijam especificamente isso.

- Modo Leve (Light Mode) - Concede um bônus de velocidade de +100%, mas o nível máximo da receita é limitado a $$\text{Nível de Tensão} - 3$$.
- Modo Padrão (Standard Mode) - Sem alteração em relação à descrição original.
- Modo Pesado (Heavy Mode) - Divide os paralelos por 32, exige pelo menos uma estrutura T3 e requer fluido de propulsão biocatalisado em vez de querosene.