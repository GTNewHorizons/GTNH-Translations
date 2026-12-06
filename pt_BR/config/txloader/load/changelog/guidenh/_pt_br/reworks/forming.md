---
item_ids:
- gregtech:gt.blockmachines:15552
navigation:
  title: Prensa de Moldagem Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15552
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Prensa de Moldagem Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15552"/>
</GameScene>
A <Color id="GREEN">Prensa de Moldagem Industrial (IFP)</Color> é um multibloco de nível EV para prensar metais em moldes. A <Color id="GREEN">IFP</Color> é uma melhoria direta da prensa de moldagem de bloco único porque opera a <Color id="BLUE">600%</Color> de velocidade e oferece <Color id="RED">6</Color> paralelos por nível de voltagem. A separação de entradas deve ser ativada na <Color id="GREEN">IFP</Color> para usar diferentes moldes e circuitos programados dentro da mesma máquina. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Separação de Máquinas: A funcionalidade de Dobramento e Moldagem foi separada em dois multiblocos distintos ([Veja Máquina de Dobramento Industrial](bending.md))
> - Mais Paralelos: 4 -> 6 por Nível de Voltagem

## Construção
A <Color id="GREEN">IFP</Color> não possui componentes divididos por nível. Barramentos/escotilhas podem substituir qualquer carcaça de máquina de metalurgia em qualquer lugar da estrutura. <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15552"/>
- 5-20 <ItemLink id="miscutils:miscutils.blockcasings:4"/><ItemImage id="miscutils:miscutils.blockcasings:4"/>
- 6 <ItemLink id="gregtech:gt.blockframes:28"/><ItemImage id="gregtech:gt.blockframes:28"/>
- 6 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 5 <ItemLink id="gregtech:gt.blockcasings12:14"/><ItemImage id="gregtech:gt.blockcasings12:14"/>
- 1 <ItemLink id="gregtech:gt.blockcasings2:4"/><ItemImage id="gregtech:gt.blockcasings2:4"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">IFPs</Color> podem compartilhar cada um de seus lados para economizar carcaças, núcleos de moldagem e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
A <Color id="GREEN">IFP</Color> é uma melhoria direta da prensa de moldagem de bloco único porque opera a 600% de velocidade e oferece 6 paralelos por nível de voltagem, conforme visto na tabela a seguir. 


| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 | 60 | 66 | 72 | 78 | 84 | 90 |

A separação de entradas deve ser ativada na <Color id="GREEN">IFP</Color> para evitar que ingredientes SÓLIDOS em diferentes barramentos de entrada sejam usados na mesma receita, incluindo quaisquer moldes ou circuitos programados. Isso significa que uma única <Color id="GREEN">IFP</Color> com vários barramentos de entrada pode suportar vários moldes ou circuitos programados diferentes simultaneamente. Só não se esqueça de permanecer acima do número mínimo de carcaças de máquina de metalurgia. O molde de placa (para folhas à base de mica) e todas as quatro prensas de circuito do AE2 podem ocupar o mesmo barramento de entrada sem nenhum conflito.