---
item_ids:
- gregtech:gt.blockmachines:15550
navigation:
  title: Planta de Lavagem de Minérios
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15550
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Planta de Lavagem de Minérios

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15550"/>
</GameScene>
A <Color id="GREEN">Planta de Lavagem de Minérios (OWP)</Color> é um multibloco de nível EV para lavar ou realizar lavagem simples em minérios triturados. A diferença entre lavagem e lavagem simples é que a segunda é significativamente mais rápida, mas não produz subprodutos dos minérios. A <Color id="GREEN">OWP</Color> é uma melhoria direta do lavador de minérios e do lavador simples de bloco único porque pode processar ambos os tipos de receitas, opera a <Color id="RED">500%</Color> de velocidade e oferece <Color id="BLUE">4</Color> paralelos por nível de voltagem. 
<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Separação: Este multibloco __não processa mais__ receitas de banho químico. Em vez disso, veja [Banho Químico Industrial](./chem_bath.md)

## Construção
A <Color id="GREEN">OWP</Color> não possui componentes divididos por nível. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. A água é um custo único para preparar a máquina e é inserida na estrutura por meio de uma escotilha de reservatório ou escotilha de entrada. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15550"/><ItemImage id="gregtech:gt.blockmachines:15550"/>
- 70-85 <ItemLink id="miscutils:gtplusplus.blockcasings.2:4"/><ItemImage id="miscutils:gtplusplus.blockcasings.2:4"/>
- 15 <ItemLink id="gregtech:gt.blockframes:305"/><ItemImage id="gregtech:gt.blockframes:305"/>
- 7 <ItemLink id="gregtech:gt.blockcasings2:3"/><ItemImage id="gregtech:gt.blockcasings2:3"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 1+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">OWPs</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Isso inclui a escotilha de reservatório para fornecer água. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar uma escotilha de energia entre duas máquinas. 

## Uso
A <Color id="GREEN">OWP</Color> é uma melhoria direta do lavador de minérios e do lavador simples de bloco único porque pode processar ambos os tipos de receitas, opera a 500% de velocidade e oferece 4 paralelos por nível de voltagem.


| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 |


A <Color id="GREEN">OWP</Color> possui dois modos de operação, listados abaixo. Alterne os modos na interface do controlador. O modo lavador de minérios é particularmente útil para configurações de processamento de minérios, pois é muito rápido e produz subprodutos.

- Lavador de Minérios - Lava minérios triturados com 200L de água cada. Produz subprodutos.
- Lavador Simples - Lava minérios triturados e pós impuros com 100L de água cada. Não produz subprodutos.