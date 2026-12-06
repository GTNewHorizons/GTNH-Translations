---
item_ids:
- gregtech:gt.blockmachines:15512
navigation:
  title: Centrífuga Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15512
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Centrífuga Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15512"/>
</GameScene>
A <Color id="GREEN">Centrífuga Industrial (CI)</Color> é um multibloco de nível EV para centrifugar pós, líquidos e outros itens em suas partes constituintes. É uma melhoria direta em relação à centrífuga de bloco único. Ela é substituída em ZPM pela <Color id="RED">Spinmatron-2737</Color>
<br clear="all"/>

> [!NOTE]
> As alterações para este multibloco são relativamente pequenas; por ter uma estrutura base maior, há mais espaço para a colocação de escotilhas. Além do custo de construção e do novo design, a funcionalidade desta máquina não foi alterada!

## Construção
A <Color id="GREEN">Centrífuga Industrial</Color> consiste em um único tipo de carcaça, mas usa <Color id="RED">Grades de Peneira</Color> e <Color id="BLUE">Caixas de Estrutura de Aço Eglin</Color> em sua estrutura. Barramentos/escotilhas podem substituir qualquer carcaça na estrutura. Escotilhas de energia Multi-Amp e a Laser não são suportadas, mas várias escotilhas de energia comuns podem ser usadas para overclock. Clique com o botão direito no controlador com uma chave de fenda para desativar as animações. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15512" /> <ItemImage id="gregtech:gt.blockmachines:15512" />
- 6-32 <ItemLink id="miscutils:miscutils.blockcasings" /> <ItemImage id="miscutils:miscutils.blockcasings" />
- 24 <ItemLink id="miscutils:blockFrameGtEglinSteel" /> <ItemImage id="miscutils:blockFrameGtEglinSteel" />
- 18 <ItemLink id="miscutils:gtplusplus.blockcasings.2:6" /> <ItemImage id="miscutils:gtplusplus.blockcasings.2:6" />
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">Centrífugas Industriais</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas.

## Uso
A <Color id="GREEN">Centrífuga Industrial</Color> é uma melhoria direta em relação à centrífuga de bloco único porque funciona a 225% de velocidade, usa apenas 90% do EU/t normalmente necessário e oferece 6 paralelos por nível de tensão, conforme visto na tabela a seguir. 
| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| -------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 | 60 | 66 | 72 | 78 | 84 | 90 |