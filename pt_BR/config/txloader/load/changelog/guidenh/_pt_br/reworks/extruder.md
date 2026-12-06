---
item_ids:
- gregtech:gt.blockmachines:15549
navigation:
  title: Máquina de Extrusão Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15549
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---
# Máquina de Extrusão Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15549"/>
</GameScene>
A <Color id="GREEN">Máquina de Extrusão Industrial (MEI)</Color> é um multibloco de nível IV para extrudar metais em vários formatos e componentes. A <Color id="GREEN">MEI</Color> é uma melhoria direta da extrusora de bloco único porque opera a <Color id="BLUE">350%</Color> de velocidade e oferece <Color id="RED">6</Color> paralelos por nível de voltagem. Os barramentos de extrusão <ItemImage id="gregtech:gt.blockmachines:31785"/> possuem um espaço fantasma configurável para um molde de extrusora que se aplica apenas aos itens do próprio barramento, permitindo que uma única máquina lide com quantas receitas forem necessárias. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> Paralelos: Aumentaram de 4 -> 6 por Nível de Voltagem

## Construção
A <Color id="GREEN">MEI</Color> não possui componentes divididos por nível. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.

Exclusivo da <Color id="GREEN">MEI</Color> é o barramento de extrusão, que é essencialmente um barramento de entrada com um espaço fantasma configurável para um molde de extrusora. Clique com Shift no espaço do molde para abrir um menu com todas as opções disponíveis. O molde se aplica apenas aos itens do próprio barramento, independentemente das configurações de separação de entradas. Existem quatro níveis do barramento de extrusão para aumentar sua capacidade interna, sendo eventualmente substituído pelo buffer de entrada de criação. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15549"/><ItemImage id="gregtech:gt.blockmachines:15549"/>
- 8-33 <ItemLink id="gregtech:gt.blockcasings10:3"/><ItemImage id="gregtech:gt.blockcasings10:3"/>
- 24 <ItemLink id="gregtech:gt.blockcasings8"/><ItemImage id="gregtech:gt.blockcasings8"/>
- 20 <ItemLink id="gregtech:gt.blockcasings12:14"/><ItemImage id="gregtech:gt.blockcasings12:14"/>
- 3-7 <ItemLink id="gregtech:gt.blockcasings4:1"/><ItemImage id="gregtech:gt.blockcasings4:1"/>
- 1+ Escotilha de Energia (qualquer carcaça de contenção ou de aço inoxidável) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça de contenção ou de aço inoxidável) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça de contenção ou de aço inoxidável) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Extrusão (qualquer carcaça de contenção)
- 0+ Barramento de Entrada (qualquer carcaça de contenção) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Barramento de Saída (qualquer carcaça de contenção) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">MEIs</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
A <Color id="GREEN">MEI</Color> é uma melhoria direta da extrusora de bloco único porque opera a 350% de velocidade e oferece 6 paralelos por nível de voltagem, conforme visto na tabela a seguir. 
| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 6 | 12 | 18 | 24 | 30 | 36 | 42 | 48 | 54 | 60 | 66 | 72 | 78 | 84 | 90 |


A separação de entradas é permanentemente ativada na <Color id="GREEN">MEI</Color>, o que impede que ingredientes SÓLIDOS em diferentes barramentos de entrada sejam usados na mesma receita, incluindo quaisquer moldes de extrusora. Isso significa que uma única <Color id="GREEN">MEI</Color> com vários barramentos de extrusão/entrada pode suportar vários moldes de extrusora diferentes simultaneamente. Só não se esqueça de permanecer acima do número mínimo de carcaças de contenção e de aço inoxidável.