---
item_ids:
- gregtech:gt.blockmachines:15554
navigation:
  title: Copiadora 3D Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15554
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Copiadora 3D Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15554"/>
</GameScene>
A <Color id="GREEN">Copiadora 3D Industrial</Color> é um multibloco de nível EV para cinzelar blocos em quaisquer de suas variantes decorativas. A <Color id="GREEN">Copiadora 3D Industrial</Color> é uma melhoria direta do cinzelador automático de bloco único porque opera a <Color id="RED">300%</Color> de velocidade, usa apenas <Color id="BLUE">75%</Color> do EU/t normalmente exigido e oferece <Color id="GREEN">16</Color> paralelos por nível de voltagem. O bloco de destino é escolhido com um circuito programado no barramento de entrada ou no controlador, ou com o próprio bloco se estiver usando um barramento de cinzel. 
<br clear="all"/>

> [!NOTE]
> Não há alterações mecânicas neste multibloco além da nova estrutura

## Construção
A <Color id="GREEN">Copiadora 3D Industrial</Color> não possui componentes divididos por nível. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. A bobina de aquecimento deve ser especificamente de cuproníquel e também não tem efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça de impressora resistente em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

Exclusivo da <Color id="GREEN">Copiadora 3D Industrial</Color> é o barramento de cinzel, que é essencialmente um grande barramento de entrada com um espaço adicional para especificar o bloco de destino. O bloco de destino deve ser colocado fisicamente dentro do barramento de cinzel, o que o torna não uma ótima alternativa em comparação a apenas usar um circuito programado em um barramento de entrada comum. Existem três níveis de barramentos de cinzel (LV, MV, HV), sendo a única diferença o número de espaços (32, 48, 64). 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15554"/><ItemImage id="gregtech:gt.blockmachines:15554"/>
- 40-48 <ItemLink id="miscutils:gtplusplus.blockcasings.5:5"/><ItemImage id="miscutils:gtplusplus.blockcasings.5:5"/>
- 37 <ItemLink id="gregtech:gt.blockframes:305"/><ItemImage id="gregtech:gt.blockframes:305"/>
- 18 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 12 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 6 <ItemLink id="gregtech:gt.blockcasings2:3"/><ItemImage id="gregtech:gt.blockcasings2:3"/>
- 1 <ItemLink id="IC2:blockFenceIron"/><ItemImage id="IC2:blockFenceIron"/>
- 1 <ItemLink id="gregtech:gt.blockcasings5"/><ItemImage id="gregtech:gt.blockcasings5"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Barramento de Cinzel (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:31778"/>
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">Copiadoras 3D Industriais</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura, vidro e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
A <Color id="GREEN">Copiadora 3D Industrial</Color> é uma melhoria direta do cinzelador automático de bloco único porque opera a 300% de velocidade, usa apenas 75% do EU/t normalmente exigido e oferece 16 paralelos por nível de voltagem, conforme visto na tabela a seguir.

### Paralelos:

| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 16 | 32 | 48 | 64 | 80 | 96 | 112 | 128 | 144 | 160 | 176 | 192 | 208 | 224 | 240 |


Toda receita de cinzelamento tem duração base de 1,0s e consome 16 EU/t (LV) antes de quaisquer overclocks ou bônus de velocidade. A <Color id="GREEN">Copiadora 3D Industrial</Color> usa um circuito programado para determinar a saída das receitas, a menos que esteja usando um barramento de cinzel, que exige o bloco de destino em vez disso. Este último não é recomendado porque ele DEVE ser fabricado e colocado fisicamente dentro do barramento de cinzel — arrastar do NEI NÃO funciona. Se nenhum bloco de destino for especificado, a máquina recorre por padrão à próxima receita de cinzelamento disponível.