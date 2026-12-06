---
item_ids:
- gregtech:gt.blockmachines:15539
navigation:
  title: Pilha de Maceração Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15539
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Pilha de Maceração Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15539"/>
</GameScene>

A <Color id="GREEN">Pilha de Maceração Industrial (IMS)</Color> é um multibloco de nível EV para esmagar e moer itens em pós. A <Color id="GREEN">IMS</Color> é uma melhoria direta do macerador de bloco único e do Moedor a Vapor porque está disponível em dois níveis e possui bônus escalonáveis. A estrutura N1 opera a <Color id="BLUE">160%</Color> de velocidade e oferece <Color id="RED">2</Color> paralelos por nível de voltagem. A estrutura N2 opera a <Color id="BLUE">640%</Color> de velocidade e oferece <Color id="RED">8</Color> paralelos por nível de voltagem. Aprimore a <Color id="GREEN">IMS</Color> inserindo um chip de aprimoramento de maceração <ItemImage id="miscutils:MU-metaitem.01:32152"/> no controlador, ou clicando com o botão direito no controlador com o chip em mãos.
<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - N1 não foi alterado de forma alguma.
> - N2: Nova estrutura, velocidade aumentada (160->640%)

## Construção
A <Color id="GREEN">IMS</Color> está disponível em dois níveis. A estrutura N1 não possui componentes divididos por nível e barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. A estrutura N2 também não possui componentes divididos por nível e barramentos/escotilhas podem substituir qualquer carcaça de pilha de maceração em qualquer lugar da estrutura. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro e a quantidade de projetores segurados em uma única pilha para especificar qual nível construir. 

### Requer para N1:
- 1 <ItemLink id="gregtech:gt.blockmachines:15539"/><ItemImage id="gregtech:gt.blockmachines:15539"/>
- 26-44 <ItemLink id="gregtech:gt.blockcasings4:2"/><ItemImage id="gregtech:gt.blockcasings4:2"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Requer para N2:
- 1 <ItemLink id="gregtech:gt.blockmachines:15539"/><ItemImage id="gregtech:gt.blockmachines:15539"/>
- 69-87 <ItemLink id="miscutils:miscutils.blockcasings:7"/><ItemImage id="miscutils:miscutils.blockcasings:7"/>
- 20 <ItemLink id="gregtech:gt.blockframes:372"/><ItemImage id="gregtech:gt.blockframes:372"/>
- 18 <ItemLink id="gregtech:gt.blockcasings2:3"/><ItemImage id="gregtech:gt.blockcasings2:3"/>
- 8 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 6 <ItemLink id="gregtech:gt.blockcasings3:10"/><ItemImage id="gregtech:gt.blockcasings3:10"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">IMS</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura, vidro e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
A <Color id="GREEN">IMS</Color> é uma melhoria direta do macerador de bloco único e do Moedor a Vapor porque está disponível em dois níveis e possui bônus escalonáveis. A estrutura N1 opera a 160% de velocidade e oferece 2 paralelos por nível de voltagem. A estrutura N2 opera a 640% de velocidade e oferece 8 paralelos por nível de voltagem. Aprimore a IMS inserindo um <ItemLink id="miscutils:MU-metaitem.01:32152"/><ItemImage id="miscutils:MU-metaitem.01:32152"/> no controlador, ou clicando com o botão direito no controlador com o chip em mãos. O chip é consumido imediatamente e não pode ser recuperado. 

### Paralelos:

|   | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- | --------------- |
| N1 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 |
| N2 | 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 | 104 | 112 | 120 |