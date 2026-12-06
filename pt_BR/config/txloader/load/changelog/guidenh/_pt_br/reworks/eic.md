---
item_ids:
- gregtech:gt.blockmachines:15563
navigation:
  title: Compressor de Implosão Elétrico
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15563
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Compressor de Implosão Elétrico
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15563"/>
</GameScene>
O <Color id="GREEN">Compressor de Implosão Elétrico (EIC)</Color> é um multibloco de nível UHV para comprimir placas e pós com eletricidade. O <Color id="GREEN">EIC</Color> é uma melhoria direta do Compressor de Implosão <ItemImage id="gregtech:gt.blockmachines:1001"/> e do Density^2 <ItemImage id="gregtech:gt.blockmachines:15547"/> porque não consome explosivos, reduz a duração das receitas para apenas 1 tick (em vez de 1 segundo) e oferece até 256 paralelos. O <Color id="GREEN">EIC</Color> também é a única máquina capaz de fabricar peças de matéria estelar confinada magnetohidrodinamicamente (MHDCSM) e, portanto, é obrigatório para a progressão até UXV, mas altamente recomendado para ser construído o quanto antes. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Vidro: Como a estrutura agora possui vidro, ele é outro componente dividido por nível. O vidro de nível UMV remove restrições.

## Construção
O <Color id="GREEN">EIC</Color> possui dois componentes divididos por nível. Os blocos de contenção determinam o número de paralelos e o vidro determina o nível máximo da escotilha de energia. O vidro de nível UMV remove todas as restrições. Barramentos/escotilhas podem substituir qualquer bloco reforçado com naquadah em qualquer lugar da estrutura. <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> são suportadas para overclocking pesado, mas o <Color id="GREEN">EIC</Color> só pode pular um nível. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com os subcanais "piston_block" e "glass" para especificar o nível dos blocos de contenção e do vidro, respectivamente. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15563"/><ItemImage id="gregtech:gt.blockmachines:15563"/>
- 230-247 <ItemLink id="gregtech:gt.blockreinforced:10"/><ItemImage id="gregtech:gt.blockreinforced:10"/>
- 36 <ItemLink id="gregtech:gt.blockcasings4"/><ItemImage id="gregtech:gt.blockcasings4"/>
- 24 Bloco de Contenção (por Nível) <ItemImage id="gregtech:gt.blockmetal5:2"/>
- 22 Vidro por Nível <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 10 <ItemLink id="gregtech:gt.blockcasings8:1"/><ItemImage id="gregtech:gt.blockcasings8:1"/>
- 2 <ItemLink id="gregtech:gt.blockframes:324"/><ItemImage id="gregtech:gt.blockframes:324"/>
- 1+ Escotilha de Energia (qualquer bloco reforçado) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer bloco reforçado) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0+ Barramento de Entrada (qualquer bloco reforçado) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer bloco reforçado) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer bloco reforçado) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer bloco reforçado) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
Os <Color id="GREEN">EICs</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Isso inclui todas as três camadas das asas à esquerda e à direita da estrutura. Isso NÃO inclui os blocos de contenção devido à restrição em sua localização. 

## Uso
A maioria das receitas do <Color id="GREEN">EIC</Color> tem classificação de voltagem UEV e duração de apenas 1 tick. Isso significa que o <Color id="GREEN">EIC</Color> é incrivelmente rápido e surpreendentemente eficiente em energia por não usar explosivos. Níveis mais altos também adicionam um número significativo de paralelos, conforme visto na tabela a seguir. 

| Nível | Bloco de Contenção | Paralelos |
| --------------- | --------------- | --------------- |
| 1 | Bloco de Neutrônio | 1 |
| 2 | Bloco de Infinito | 4 |
| 3 | Bloco de Metal Transcendental | 16 |
| 4 | Bloco de Espaço-Tempo | 64 |
| 5 | Bloco de Universium | 256 |

No entanto, o <Color id="GREEN">EIC</Color> só pode pular um nível. Se uma receita tiver classificação de voltagem MAX, por exemplo, então o <Color id="GREEN">EIC</Color> precisará de pelo menos uma escotilha de energia UXV de 4A para executá-la. Nenhuma quantidade de amperes de UMV será suficiente. Essa limitação fica mais evidente ao tentar fabricar MHDCSM fundido com nanites de eternidade. 
<RecipeFor id="gregtech:gt.metaitem.99:583" input="gregtech:gt.metaitem.03:4141"/>