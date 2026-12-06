---
item_ids:
- gregtech:gt.blockmachines:368
navigation:
  title: Solidificador em Massa
  parent: reworks.md
  icon: gregtech:gt.blockmachines:368
categories:
- New Multiblocks
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Solidificador em Massa

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:368"/>
</GameScene>
O <Color id="GREEN">Solidificador em Massa</Color> é um multibloco de nível IV para fundir metais líquidos em moldes. O <Color id="GREEN">Solidificador em Massa</Color> é uma melhoria direta do solidificador de fluidos de bloco único porque opera a até <Color id="RED">300%</Color> de velocidade, usa apenas <Color id="BLUE">80%</Color> do EU/t normalmente exigido e oferece <Color id="GREEN">10</Color> paralelos por nível de voltagem. A velocidade aumenta em 5% por segundo enquanto a máquina está ativa e diminui em 10% por segundo enquanto inativa. As Escotilhas Solidificadoras <ItemImage id="gregtech:gt.blockmachines:31781"/> possuem um espaço fantasma configurável para um molde que se aplica apenas ao fluido em sua própria escotilha, permitindo que uma máquina lide com quantas receitas forem necessárias. O <Color id="GREEN" >Solidificador em Massa</Color> é substituído pela [Exo-Fundição](../multis/exo_foundry.md) em UEV. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Descontinuação: Isto substitui o antigo Moldador de Fluidos
> - Escotilhas Solidificadoras: Novas escotilhas que recebem fluidos e possuem um espaço fantasma para molde
> - Paralelos: 10 Paralelos por Nível de Voltagem em vez de 2 + 3 por "fatia"


## Construção
O <Color id="GREEN">Solidificador em Massa</Color> possui um componente dividido por nível. O vidro determina o nível máximo da escotilha de energia. Vidro de nível UEV permite qualquer nível, removendo efetivamente a restrição. Barramentos/escotilhas podem substituir qualquer carcaça de solidificador em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

Exclusiva do <Color id="GREEN">Solidificador em Massa</Color> é a <Color id="BLUE">Escotilha Solidificadora</Color> <ItemImage id="gregtech:gt.blockmachines:31781"/>, que é efetivamente uma escotilha de entrada com um espaço fantasma configurável para um molde. Clique com Shift no espaço do molde para abrir um menu com todas as opções disponíveis. O molde se aplica apenas ao fluido em sua própria escotilha, independentemente das configurações de separação de entradas. Existem quatro níveis da escotilha solidificadora para aumentar sua capacidade interna e ela é eventualmente substituída pelo buffer de entrada de fabricação. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:368"/><ItemImage id="gregtech:gt.blockmachines:368"/>
- 24-73 <ItemLink id="gregtech:gt.blockcasings10:13"/><ItemImage id="gregtech:gt.blockcasings10:13"/>
- 42 Vidro por Nível <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 34 <ItemLink id="gregtech:gt.blockcasings10:14"/><ItemImage id="gregtech:gt.blockcasings10:14"/>
- 13 <ItemLink id="gregtech:gt.blockcasings:11"/><ItemImage id="gregtech:gt.blockcasings:11"/>
- 7 <ItemLink id="gregtech:gt.blockcasings4:1"/><ItemImage id="gregtech:gt.blockcasings4:1"/>
- 3 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
Os <Color id="GREEN">Solidificadores em Massa</Color> podem compartilhar cada um de seus lados para economizar carcaças, vidro e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">Solidificador em Massa</Color> é uma melhoria direta do solidificador de fluidos de bloco único porque opera a até 300% de velocidade, usa apenas 80% do EU/t normalmente exigido e oferece 10 paralelos por nível de voltagem, conforme visto na tabela a seguir.



| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 | 110 | 120 | 130 | 140 | 150 |


A velocidade do <Color id="GREEN">Solidificador em Massa</Color> aumenta em 5% por segundo enquanto ativo e diminui em 10% por segundo enquanto inativo. Isso significa que leva 40 segundos de tempo de operação para atingir sua velocidade máxima, mas apenas 20 segundos para perdê-la completamente. É altamente recomendável multiplicar padrões e manter a máquina funcionando pelo maior tempo possível para aproveitar ao máximo o bônus.