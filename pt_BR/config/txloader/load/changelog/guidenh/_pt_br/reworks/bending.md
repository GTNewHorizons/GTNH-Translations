---
item_ids:
- gregtech:gt.blockmachines:15553
navigation:
  title: Máquina de Dobragem Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15553
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Máquina de Dobragem Industrial
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15553"/>
</GameScene>

A <Color id="GREEN">Máquina de Dobragem Industrial (MDI)</Color> é um multibloco de nível EV para dobrar lingotes em placas. A <Color id="GREEN">MDI</Color> é uma melhoria direta em relação à máquina de dobragem de bloco único porque funciona a <Color id="RED">600%</Color> de velocidade e oferece <Color id="BLUE">6</Color> paralelos por nível de tensão. A separação de entrada deve ser ativada na <Color id="GREEN">MDI</Color> para usar diferentes circuitos programados na mesma máquina. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Separação de Máquinas: A funcionalidade de Dobragem e Conformação foi separada em dois multiblocos distintos ([Veja Prensa de Conformação Industrial](forming.md))
> - Mais Paralelos: 4 -> 6 por Nível de Tensão

## Construção
A <Color id="GREEN">MDI</Color> não possui componentes por nível. Barramentos/escotilhas podem substituir qualquer carcaça de máquina de metalurgia em qualquer lugar da estrutura. <Color id="GREEN">Escotilhas de Energia Multi-Amp e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclock. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15553"/>
- 4-15 <ItemLink id="miscutils:miscutils.blockcasings:4"/><ItemImage id="miscutils:miscutils.blockcasings:4"/>
- 9 <ItemLink id="gregtech:gt.blockcasings12:14"/><ItemImage id="gregtech:gt.blockcasings12:14"/>
- 6 <ItemLink id="gregtech:gt.blockframes:28"/><ItemImage id="gregtech:gt.blockframes:28"/>
- 3 <ItemLink id="gregtech:gt.blockcasings2:4"/><ItemImage id="gregtech:gt.blockcasings2:4"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">MDIs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura, núcleos de estampagem e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
A <Color id="GREEN">MDI</Color> é uma melhoria direta em relação à máquina de dobragem de bloco único porque funciona a 600% de velocidade e oferece 6 paralelos por nível de tensão, conforme visto na tabela a seguir.

| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 | 60 | 66 | 72 | 78 | 84 | 90 |


A separação de entrada deve ser ativada na <Color id="GREEN">MDI</Color> para impedir que ingredientes SÓLIDOS em diferentes barramentos de entrada sejam usados na mesma receita, incluindo quaisquer circuitos programados. Isso significa que uma única <Color id="GREEN">MDI</Color> com vários barramentos de entrada pode suportar muitos circuitos programados diferentes simultaneamente. Apenas não se esqueça de manter acima do número mínimo de carcaças de máquina de metalurgia.

Os circuitos programados mais comuns para receitas de máquina de dobragem são 1, 2, 3, 4, 5, 9 e 10.