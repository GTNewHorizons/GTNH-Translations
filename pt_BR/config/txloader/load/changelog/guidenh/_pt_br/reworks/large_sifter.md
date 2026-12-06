---
item_ids:
- gregtech:gt.blockmachines:15542
navigation:
  title: Peneirador Grande
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15542
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Peneirador Grande

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15542"/>
</GameScene>
O <Color id="GREEN">Peneirador Grande</Color> é um multibloco de nível HV para peneirar gemas e minerais. O <Color id="GREEN">Peneirador Grande</Color> é uma melhoria direta do peneirador de bloco único porque opera a <Color id="RED">500%</Color> de velocidade, usa apenas <Color id="BLUE">75%</Color> do EU/t normalmente exigido e oferece <Color id="GREEN">4</Color> paralelos por nível de voltagem. Recomenda-se peneirar passivamente pós e líquidos sem outra utilidade. 
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura deste multibloco mudou; as mecânicas permanecem as mesmas

## Construção
O <Color id="GREEN">Peneirador Grande</Color> não possui componentes divididos por nível. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. Escotilhas de energia multi-ampere e a laser não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15542"/><ItemImage id="gregtech:gt.blockmachines:15542"/>
- 45-59 <ItemLink id="miscutils:gtplusplus.blockcasings.2:5"/><ItemImage id="miscutils:gtplusplus.blockcasings.2:5"/>
- 19 <ItemLink id="miscutils:gtplusplus.blockcasings.2:6"/><ItemImage id="miscutils:gtplusplus.blockcasings.2:6"/>
- 16 <ItemLink id="gregtech:gt.blockframes:305"/><ItemImage id="gregtech:gt.blockframes:305"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
Os <Color id="GREEN">Peneiradores Grandes</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">Peneirador Grande</Color> é uma melhoria direta do peneirador de bloco único porque opera a 500% de velocidade, usa apenas 75% do EU/t normalmente exigido e oferece 4 paralelos por nível de voltagem, conforme visto na tabela a seguir.

| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 |


Existem alguns pós e líquidos no GTNH que só são usados no peneirador e não servem para nenhum outro propósito. É altamente recomendável colocá-los em barramentos/escotilhas de estoque ME, ou em uma sub-rede AE2 com células de armazenamento particionadas e cartões adesivos (sticky cards).