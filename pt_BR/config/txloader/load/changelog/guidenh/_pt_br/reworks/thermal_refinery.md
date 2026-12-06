---
item_ids:
- gregtech:gt.blockmachines:15538
navigation:
  title: Refinaria Térmica Grande
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15538
categories:
- Structure Reworks
author: Skorched
date: 2026-05-23
---

# Refinaria Térmica Grande

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15538"/>
</GameScene>
A <Color id="GREEN">Refinaria Térmica Grande (LTR)</Color> é um multibloco de nível EV para refinar minérios triturados e reciclar barras de combustível esgotadas. A <Color id="GREEN">LTR</Color> é uma melhoria direta da centrífuga térmica de bloco único porque opera a até <Color id="RED">320%</Color> de velocidade, usa apenas <Color id="BLUE">39%</Color> do EU/t normalmente exigido e oferece <Color color="#ed6401">8</Color> paralelos por nível de voltagem e 2 paralelos por nível de solenoide. Além disso, cada nível de bobina de aquecimento concede um bônus de velocidade de 5% (aditivo) e um desconto de 5% no EU/t (multiplicativo). 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da nova estrutura):
> - Bobinas por Nível: Bônus de velocidade aditivo de 5% por nível, redução de energia multiplicativa de 5% por nível
> - Solenoides por Nível: 2 paralelos por nível de solenoide

## Construção
A <Color id="GREEN">LTR</Color> possui dois componentes divididos por nível. As <Color id="RED">Bobinas de Aquecimento</Color> aumentam o bônus de velocidade e o desconto de energia da máquina. Os <Color id="BLUE">Solenoides</Color> aumentam o número de paralelos. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça de processamento térmico em qualquer lugar da estrutura. Escotilhas de energia multi-ampere e a laser não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura com os subcanais "coil", "solenoid" e "glass" para especificar o nível desses componentes. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15538" /> <ItemImage id="gregtech:gt.blockmachines:15538" />
- 85-92 <ItemLink id="miscutils:gtplusplus.blockcasings.2" /> <ItemImage id="miscutils:gtplusplus.blockcasings.2" />
- 20 <ItemLink id="gregtech:gt.blockframes:348" /> <ItemImage id="gregtech:gt.blockframes:348" />
- 16 Bobina de Aquecimento <ItemImage id="gregtech:gt.blockcasings5:11" />
- 6 Bobina Supercondutora de Solenoide <ItemImage id="gregtech:gt.blockcasings.cyclotron_coils:10" />
- 6 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15" />
- 4 <ItemLink id="gregtech:gt.blockcasings:11" /> <ItemImage id="gregtech:gt.blockcasings:11" />
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">LTRs</Color> podem compartilhar cada um de seus lados para economizar carcaças, vidro, caixas de estrutura e barramentos/escotilhas. Muitas receitas usam 2A de energia, então NÃO é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas sem pelo menos bobinas de electro fundido. 

## Uso
A <Color id="GREEN">LTR</Color> é uma melhoria direta da centrífuga térmica de bloco único porque opera a até <Color id="RED">320%</Color> de velocidade, usa apenas <Color id="BLUE">39%</Color> do EU/t normalmente exigido e oferece <Color color="#ed6401">8</Color> paralelos por nível de voltagem e <Color id="GREEN">2</Color> paralelos por nível de solenoide, conforme visto na tabela a seguir. Além disso, cada nível de bobina de aquecimento concede um bônus de velocidade de 5% (aditivo) e um desconto de 5% no EU/t (multiplicativo). 
### Bobinas de Aquecimento:
|  Bobina | Velocidade | EU/t |
| --------------- | --------------- | --------------- |
| Cuproníquel | 255% | 76,0% |
| Kanthal | 260% | 72,2% |
| Nicromo | 265% | 68,6% |
| Liga TPV | 270% | 65,2% |
| HSS-G | 275% | 61,9% |
| HSS-S | 280% | 58,8% |
| Naquadah | 285% | 55,9% |
| Liga de Naquadah | 290% | 53,1% |
| Trínio | 295% | 50,4% |
| Electro Fundido | 300% | 47,9% |
| Dracônio Desperto | 305% | 45,5% |
| Infinito | 310% | 43,2% |
| Hipogênio | 315% | 41,1% |
| Eterno | 320% | 39,0% |

### Solenoides:

|  | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
|--------------- | -------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| MV | 12 | 20 | 28 | 36 | 44 | 52 | 60 | 68 | 76 | 84 | 92 | 100 | 108 | 116 | 124 |
| HV | 14 | 22 | 30 | 38 | 46 | 54 | 62 | 70 | 78 | 86 | 94 | 102 | 110 | 118 | 126 |
| EV | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 | 104 | 112 | 120 | 128 |
| IV | 18 | 26 | 34 | 42 | 50 | 58 | 66 | 74 | 82 | 90 | 98 | 106 | 114 | 122 | 130 |
| LuV | 20 | 28 | 36 | 44 | 52 | 60 | 68 | 76 | 84 | 92 | 100 | 108 | 116 | 124 | 132 |
| ZPM | 22 | 30 | 38 | 46 | 54 | 62 | 70 | 78 | 86 | 94 | 102 | 110 | 118 | 126 | 134 |
| UV | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 | 104 | 112 | 120 | 128 | 136 |
| UHV | 26 | 34 | 42 | 50 | 58 | 66 | 74 | 82 | 90 | 98 | 106 | 114 | 122 | 130 | 138 |
| UEV | 28 | 36 | 44 | 52 | 60 | 68 | 76 | 84 | 92 | 100 | 108 | 116 | 124 | 132 | 140 |
| UIV | 30 | 38 | 46 | 54 | 62 | 70 | 78 | 86 | 94 | 102 | 110 | 118 | 126 | 134 | 142 |
| UMV | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 | 104 | 112 | 120 | 128 | 136 | 144 |