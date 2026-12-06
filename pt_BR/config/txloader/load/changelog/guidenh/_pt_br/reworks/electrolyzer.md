---
item_ids:
- gregtech:gt.blockmachines:15514
navigation:
  title: Eletrolisador Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15514
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Eletrolisador Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15514"/>
</GameScene>
O <Color id="GREEN">Eletrolisador Industrial</Color> é um multibloco de nível IV para eletrolisar pós e líquidos em seus subcompostos ou elementos constituintes (ex.: metano em carbono e hidrogênio). O <Color id="GREEN">Eletrolisador Industrial</Color> é uma melhoria direta do eletrolisador de bloco único porque opera a 280% de velocidade, usa apenas 90% do EU/t normalmente exigido e oferece 4 paralelos por nível de voltagem. 

<br clear="all"/>

> [!NOTE]
> A única mudança em relação à versão anterior (além da estrutura em si) é que agora ele oferece 4 paralelos por Nível de Voltagem. Só isso!

## Construção
O <Color id="GREEN">Eletrolisador Industrial</Color> não possui componentes divididos por nível. Barramentos/escotilhas podem substituir qualquer carcaça de eletrolisador em qualquer lugar da estrutura. Escotilhas de energia multi-ampere e a laser não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura.

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15514" /> <ItemImage id="gregtech:gt.blockmachines:15514" />
- 6-43 <ItemLink id="miscutils:miscutils.blockcasings:5" /> <ItemImage id="miscutils:miscutils.blockcasings:5" />
- 12 <ItemLink id="miscutils:blockFrameGtPotin" /> <ItemImage id="miscutils:blockFrameGtPotin" />
- 4 <ItemLink id="gregtech:gt.blockcasings11" /> <ItemImage id="gregtech:gt.blockcasings11" />
- 4 <ItemLink id="gregtech:gt.blockcasings11:1" /> <ItemImage id="gregtech:gt.blockcasings11:1" />
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
O <Color id="GREEN">Eletrolisador Industrial</Color> pode compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Isso inclui as carcaças de tubo de item em cada lado, mas elas não podem ser trocadas sem antes inverter horizontalmente um dos controladores (clique direito agachado com uma chave inglesa). Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">Eletrolisador Industrial</Color> é uma melhoria direta do eletrolisador de bloco único porque opera a <Color id="GREEN">280%</Color> de velocidade, usa apenas <Color id="BLUE">90%</Color> do EU/t normalmente exigido e oferece <Color color="#ed6401">4</Color> paralelos por nível de voltagem, conforme visto na tabela a seguir. 


| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| -------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 |