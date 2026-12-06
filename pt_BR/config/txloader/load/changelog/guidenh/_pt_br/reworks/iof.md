---
item_ids:
- gregtech:gt.blockmachines:15564
navigation:
  title: Fábrica de Minérios Integrada
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15564
categories:
- Structure Reworks
author: Skorched
date: 2026-05-23
---

# Fábrica de Minérios Integrada

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15564"/>
</GameScene>
A <Color id="GREEN">Fábrica de Minérios Integrada (IOF)</Color> é um multibloco de nível UHV que realiza todo o processamento de minérios em uma única etapa. Ela foi projetada para substituir completamente quaisquer configurações existentes de processamento de minérios, melhorar a vazão geral e economizar lag. A <Color id="GREEN">IOF</Color> é desbloqueada logo após o <ItemLink id="gregtech:gt.blockmachines:14003" />, que é quando o jogador começa a acumular uma quantidade massiva de minérios e precisa de uma maneira mais fácil/rápida de processar tudo em pós. A <Color id="GREEN">IOF</Color> suporta todas as variantes de minérios (triturados, purificados etc.) e pode até processar receitas diferentes simultaneamente se houver paralelos suficientes disponíveis. O número total de paralelos escala linearmente com a energia de entrada e não tem limite superior. Os subprodutos são gerados com base no modo atual da <Color id="GREEN">IOF</Color>. Existem sete modos no total para os sete diferentes caminhos de processamento de minérios (peneiração, lavagem de minério, banho químico etc.). 
<br clear="all"/>

> [!NOTE]
> As alterações em relação à Fábrica de Minérios Integrada anterior são as seguintes (sem incluir a nova estrutura):
> - Suporte a Laser: Agora aceita Escotilhas de Energia a Laser para overclocking pesado
> - Botões de Modo: Agora o botão de troca de modo pode ser encontrado na interface
> - Flexibilidade: As restrições de posição das escotilhas foram bastante reduzidas, permitindo maior flexibilidade no posicionamento


## Construção
A <Color id="GREEN">IOF</Color> não possui componentes divididos por nível. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça de máquina de aço inoxidável em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> são suportadas para alta vazão. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

Assumindo que o <ItemLink id="gregtech:gt.blockmachines:32026" /> __NÃO__ seja usado para peças de componentes, uma <Color id="GREEN">IOF</Color> exige 7,21k de neutrônio, 3,89k de irídio, 3,03k de neutrônio cósmico, 3,02k de naquádria e 880 de bedrockium para ser construída, entre outras coisas. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15564" /> <ItemImage id="gregtech:gt.blockmachines:15564" />
- 462 <ItemLink id="gregtech:gt.blockcasings8:7" /> <ItemImage id="gregtech:gt.blockcasings8:7" />
- 0-163 <ItemLink id="gregtech:gt.blockcasings4:1" /> <ItemImage id="gregtech:gt.blockcasings4:1" />
- 96 <ItemLink id="gregtech:gt.sheetmetal:84" /> <ItemImage id="gregtech:gt.sheetmetal:84" />
- 90 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15" />
- 23 <ItemLink id="gregtech:gt.blockframes:306" /> <ItemImage id="gregtech:gt.blockframes:306" />
- 7 <ItemLink id="gregtech:gt.blockcasings5:8" /> <ItemImage id="gregtech:gt.blockcasings5:8" />
- 7 <ItemLink id="miscutils:gtplusplus.blockcasings.2:6" /> <ItemImage id="miscutils:gtplusplus.blockcasings.2:6" />
- 7 <ItemLink id="gregtech:gt.blockcasings3:10" /> <ItemImage id="gregtech:gt.blockcasings3:10" />
- 7 <ItemLink id="miscutils:miscutils.blockcasings" /> <ItemImage id="miscutils:miscutils.blockcasings" />
- 1 Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 1+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 1+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 1+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">IOFs</Color> podem compartilhar cada um de seus lados para economizar carcaças, chapas metálicas, caixas de estrutura e barramentos/escotilhas. Sobrepor a camada inferior com outra diretamente embaixo e de cabeça para baixo é o mais eficaz e altamente recomendado. Porém, não compartilhe a escotilha de energia, pois a máquina puxa o máximo de amperes possível enquanto ainda houver paralelos disponíveis. 

## Uso
A <Color id="GREEN">IOF</Color> pode processar quase qualquer minério no GTNH, incluindo suas variantes (triturados, purificados etc.). Cada minério custa um valor fixo de 30 EU/t, 2L de lubrificante e 200L de água destilada. Receitas com outras entradas, como persulfato de sódio para banho químico, ainda exigem esses insumos além dos custos padrão. A velocidade de processamento depende da energia fornecida e do modo da máquina.

Existem sete modos no total para os sete diferentes caminhos de processamento de minérios, listados abaixo. Alterne entre os modos na interface do controlador ou clicando com o botão direito no controlador com uma chave de fenda. Clique com o botão direito agachado no controlador com uma chave de fenda para anular automaticamente o pó de pedra. 
| Modo | Duração | Caminho | Vazão Máx. |
| --------------- | --------------- | --------------- | --------------- |
| 1 | 30s | Triturador -> Lavador de Minério -> Centrífuga Térmica -> Triturador | 357.914 /s |
| 2 | 15s | Triturador -> Lavador de Minério -> Triturador -> Centrífuga | 715.828 /s |
| 3 | 10s | Triturador -> Triturador -> Lavador de Minério | 1.073.742 /s |
| 4 | 20s | Triturador -> Lavador de Minério -> Peneirador | 536.871 /s |
| 5 | 17s | Triturador -> Banho Químico -> Triturador -> Centrífuga | 631.613 /s |
| 6 | 32s | Triturador -> Banho Químico -> Centrífuga Térmica -> Triturador | 335.544 /s |
| 7 | 1s | Martelo de Forja -> Martelo de Forja -> Lavador Simples | 10.737.418 /s |

Todas as receitas de processamento de minérios são de nível LV, de onde se originam os tempos base e os custos de energia. A <Color id="GREEN">IOF</Color> __NÃO__ faz overclock de forma alguma, mas adiciona um paralelo para cada 30 EU/t fornecidos. Tecnicamente não há limite superior para o número de paralelos, mas ainda assim atinge o teto em 10.737.418 ou 322.122.540 EU/t devido ao limite máximo de inteiro para água destilada. Isso significa que exceder 256A de UHV não tem efeito na operação da máquina, e adicionar mais escotilhas de entrada de estoque ME para fornecer mais de 2B de água destilada de uma vez também não ajuda.