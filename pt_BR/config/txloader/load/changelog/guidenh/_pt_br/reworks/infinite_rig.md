---
item_ids:
- gregtech:gt.blockmachines:15567
navigation:
  title: Plataforma de Perfuração de Fluidos Infinita
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15567
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Plataforma de Perfuração de Fluidos Infinita
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15567"/>
</GameScene>
A <Color id="GREEN">Plataforma de Perfuração de Fluidos Infinita (IFDR)</Color> é um multibloco de nível UHV para extrair grandes reservatórios de fluidos abaixo da rocha matriz (bedrock). Os reservatórios de fluidos têm o tamanho de 8x8 chunks comuns e variam significativamente tanto no tipo quanto na quantidade de fluido, especialmente entre planetas ou dimensões. Prospecte reservatórios de fluidos e adicione suas informações ao Journey Map clicando com o botão direito na rocha matriz com um scanner de prospector, ou usando um prospector sísmico. A <Color id="GREEN">IFDR</Color> pode coletar uma quantidade infinita de fluido em todo um reservatório. A taxa na qual o fluido é extraído é determinada pelo número de níveis de voltagem acima do mínimo e pela quantidade restante de fluido dentro do alcance de operação. Transporte fluidos de/para sua base com tubulações de fluido de longa distância, anéis quânticos ME ou tanques do fim (ender tanks). 
<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura): 
> - Paralelos Aumentados: +2 Paralelos por nível de energia acima de UHV

## Construção
A <Color id="GREEN">IFDR</Color> não possui componentes divididos por nível. Insira tubos de mineração no controlador e/ou em um barramento de entrada. O tubo de mineração surge fisicamente no mundo abaixo do bloco central da estrutura e destrói tudo em seu caminho enquanto desce em linha reta até a rocha matriz. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas e apenas UMA escotilha de energia comum é permitida. Cada nível da <Color id="GREEN">IFDR</Color> também exige uma voltagem mínima para funcionar. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. Não se esqueça de cobrir a máquina para evitar que ela exploda na chuva! Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15567"/><ItemImage id="gregtech:gt.blockmachines:15567"/>
- 90-103 <ItemLink id="gregtech:gt.blockcasings8:2"/><ItemImage id="gregtech:gt.blockcasings8:2"/>
- 38 <ItemLink id="gregtech:gt.blockframes:129"/><ItemImage id="gregtech:gt.blockframes:129"/>
- 20 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 12 <ItemLink id="gregtech:gt.blockcasings8:7"/><ItemImage id="gregtech:gt.blockcasings8:7"/>
- 12 <ItemLink id="tectech:gt.blockcasingsTT:3"/><ItemImage id="tectech:gt.blockcasingsTT:3"/>
- 9 <ItemLink id="gregtech:gt.blockcasings9"/><ItemImage id="gregtech:gt.blockcasings9"/>
- 8 <ItemLink id="gregtech:gt.sheetmetal:397"/><ItemImage id="gregtech:gt.sheetmetal:397"/>
- 1 Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0-1 Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">IFDRs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. A <Color id="GREEN">IFDR</Color> consome apenas 0,875A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
Uma vez ativada, a <Color id="GREEN">IFDR</Color> primeiro estende seu(s) tubo(s) de mineração em linha reta em direção à rocha matriz. Isso pode levar alguns segundos dependendo da coordenada Y atual da máquina. Se necessário, pressione o botão "abortar e retrair tubos de mineração" dentro da interface do controlador para interromper imediatamente o processo. Um barramento de saída não pode ser adicionado à estrutura, portanto os tubos de mineração são devolvidos ao espaço dentro do controlador. Nenhum fluido é coletado durante a extensão ou retração dos tubos de mineração.

Use circuitos programados para ignorar reservatórios/chunks de fluidos quase esgotados. A <Color id="GREEN">IFDR</Color> para e retrai automaticamente seus tubos de mineração sempre que os litros por operação (ciclo) forem menores que o número do circuito programado.

A <Color id="GREEN">Plataforma de Perfuração de Fluidos Infinita</Color> é única entre as outras plataformas porque oferece 2 paralelos por nível de escotilha de energia acima de UHV, conforme visto na tabela a seguir. O painel de energia pode listar apenas um paralelo, mas a taxa de bombeamento deve aumentar de acordo. 

|   | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |
| Paralelos | 1 | 3 | 5 | 7 | 9 | 11 | 13 |