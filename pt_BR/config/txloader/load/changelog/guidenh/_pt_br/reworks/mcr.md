---
navigation:
  title: Mega Reator Químico
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15515
categories:
- Structure Reworks
author: Skorched
date: 2026-05-23
---

# Mega Reator Químico 

<GameScene wrap="square">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15515"/>
</GameScene>
O <Color id="GREEN">Mega Reator Químico</Color> é um multibloco de nível LuV para realizar reações químicas ainda maiores e mais avançadas. O <Color id="GREEN">MCR</Color> é uma melhoria direta do Reator Químico Grande<ItemImage id="gregtech:gt.blockmachines:1169"/> porque oferece <Color id="RED">256</Color> paralelos, suporta <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> para overclocking pesado e possui pulos de nível (tier skips) <Color id="BLUE">ilimitados</Color>. Isso significa que ele pode executar qualquer receita independentemente da voltagem, desde que haja energia suficiente. Espere construir apenas alguns destes, pois eles escalam muito bem. 

<br clear="all"/>

> [!NOTE]
> As principais alterações no Mega Reator Químico são as seguintes:
> - As restrições de escotilhas foram removidas, então agora você pode colocar qualquer escotilha em qualquer lugar nas carcaças! (Ainda há o limite de uma escotilha de energia por estrutura)
> - Há uma nova textura de sobreposição para distingui-lo do <ItemLink id="gregtech:gt.blockmachines:1169" />
> - As <ItemLink id="gregtech:gt.blockcasings5:13" /> <ItemImage id="gregtech:gt.blockcasings5:13" /> (opcionais) agora brilham quando a máquina está ativa


## Construção
O <Color id="GREEN">MCR</Color> possui um componente dividido por nível. O vidro determina o nível máximo da escotilha de energia, mas não há limite na amperagem. Os blocos de bobina de fusão podem ser substituídos por bobinas de aquecimento eternas, se preferir. Barramentos/escotilhas podem substituir qualquer carcaça de máquina quimicamente inerte em qualquer lugar da estrutura. <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> são suportadas para overclocking pesado, mas as últimas exigem vidro de pelo menos nível UV. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro. 
### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15515"/><ItemImage id="gregtech:gt.blockmachines:15515"/>
- 0-79 <ItemLink id="gregtech:gt.blockcasings8"/><ItemImage id="gregtech:gt.blockcasings8"/>
- 64 Vidro por Nível <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 28 <ItemLink id="gregtech:gt.blockcasings8:1"/><ItemImage id="gregtech:gt.blockcasings8:1"/>
- 7 <ItemLink id="gregtech:gt.blockcasings4:7"/><ItemImage id="gregtech:gt.blockcasings4:7"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />
### Compartilhamento de Paredes
Os <Color id="GREEN">MCRs</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Porém, não compartilhe a escotilha de energia, pois a máquina puxa o máximo de amperes possível enquanto ainda houver paralelos ou overclocks disponíveis. 
## Uso
O <Color id="GREEN">MCR</Color> é uma melhoria direta do Reator Químico Grande porque oferece 256 paralelos, suporta escotilhas de energia multi-ampere e a laser para overclocking pesado e possui pulos de nível ilimitados. Isso significa que ele pode executar qualquer receita independentemente da voltagem, desde que haja energia suficiente.