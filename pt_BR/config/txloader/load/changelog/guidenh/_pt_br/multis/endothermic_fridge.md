---
item_ids:
- gregtech:gt.blockmachines:15518
navigation:
  title: Geladeira Endotérmica
  parent: multis.md
  icon: gregtech:gt.blockmachines:15518
categories:
- New Multiblocks
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Geladeira Endotérmica
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15518" />
</GameScene>
A <Color id="GREEN">Geladeira Endotérmica (EnF)</Color> é um multibloco de nível ZPM para resfriar lingotes e fluidos quentes em massa. A <Color id="GREEN">ENF</Color> é uma melhoria direta do <ItemLink id="gregtech:gt.blockmachines:1002"/><ItemImage id="gregtech:gt.blockmachines:1002"/> porque opera a até <Color id="BLUE">1.200%</Color> de velocidade, oferece <Color id="RED">256</Color> paralelos, suporta <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> para overclocking pesado e possui pulos de nível ilimitados. A <Color id="GREEN">EnF</Color> substitui o Mega Congelador a Vácuo. Isso significa que ela pode executar qualquer receita independentemente do nível de voltagem, desde que haja energia suficiente. A velocidade aumenta lentamente até 1,5x durante a atividade e diminui de volta para 1,0x quando ociosa. Opcionalmente, ative o resfriamento por crioteo na interface do controlador para multiplicar por 5x a taxa na qual o modificador de velocidade aumenta, ao custo de 250-375 L/s de crioteo gélido. Aprimore a estrutura com carcaças resfriadas de infinito para desbloquear o resfriamento subespacial, que multiplica ainda mais tanto a velocidade da máquina quanto a taxa de consumo de crioteo gélido ao custo de refrigerantes exóticos. A EnF só supera o <ItemLink id="gregtech:gt.blockmachines:15565"/><ItemImage id="gregtech:gt.blockmachines:15565"/> se puder aproveitar ao máximo seus 256 paralelos (4+ overclocks) ou usar o resfriamento subespacial. Também vale notar que o [Congelador Criogênico](../reworks/cryogenic_freezer.md) foi aprimorado para acomodar essas novas mudanças, com o dobro de paralelos (8->16) e maior velocidade (220%->300%) 

<br clear="all"/>

## Construção:
A <Color id="GREEN">EnF</Color> está disponível em dois níveis, mas a única diferença estrutural entre eles são as carcaças resfriadas de infinito <ItemImage id="gregtech:gt.blockcasings8:14"/> adicionadas à estrutura N2. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça de geladeira em qualquer lugar da estrutura. <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> são suportadas para overclocking pesado independentemente do nível do vidro. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro e a quantidade de projetores segurados em uma única pilha para especificar o nível da máquina.

As 208 carcaças resfriadas de infinito exigem 255k (L) de infinito, 240k (L) de espaço-tempo e 59,9k (L) de hipogênio para serem construídas. Recomenda-se aguardar até que o hipogênio possa ser fabricado na Forja de Plasma Dimensionalmente Transcendente <ItemImage id="gregtech:gt.blockmachines:1004"/> em vez de depender da receita do Reator de Fusão Mk-IV.
### Requer para N1:
- 1 <ItemLink id="gregtech:gt.blockmachines:15518"/><ItemImage id="gregtech:gt.blockmachines:15518"/>
- 750-773 <ItemLink id="gregtech:gt.blockcasings14:4"/><ItemImage id="gregtech:gt.blockcasings14:4"/>
- 351 <ItemLink id="gregtech:gt.blockcasings2:1"/><ItemImage id="gregtech:gt.blockcasings2:1"/>
- 148 <ItemLink id="gregtech:gt.blockreinforced:3"/><ItemImage id="gregtech:gt.blockreinforced:3"/>
- 148 <ItemLink id="gregtech:gt.blockcasings2:15"/><ItemImage id="gregtech:gt.blockcasings2:15"/>
- 146 <ItemLink id="gregtech:gt.blockframes:389"/><ItemImage id="gregtech:gt.blockframes:389"/>
- 135 <ItemLink id="gregtech:gt.blockcasings4"/><ItemImage id="gregtech:gt.blockcasings4"/>
- 51 <ItemLink id="gregtech:gt.blockcasings10:9"/><ItemImage id="gregtech:gt.blockcasings10:9"/>
- 40 <ItemLink id="gregtech:gt.sheetmetal:390"/><ItemImage id="gregtech:gt.sheetmetal:390"/>
- 18 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 1+ Escotilha de Energia (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:40"/>
- 1 Escotilha de Manutenção (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:90"/>
- 0+ Barramento de Entrada (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:70"/>
- 0+ Escotilha de Entrada (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:50"/>
- 0+ Barramento de Saída (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:80"/>
- 0+ Escotilha de Saída (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:60"/>

### Requer para N2:

- 1 <ItemLink id="gregtech:gt.blockmachines:15518"/><ItemImage id="gregtech:gt.blockmachines:15518"/>
- 750-773 <ItemLink id="gregtech:gt.blockcasings14:4"/><ItemImage id="gregtech:gt.blockcasings14:4"/>
- 208 <ItemLink id="gregtech:gt.blockcasings8:14"/><ItemImage id="gregtech:gt.blockcasings8:14"/>
- 148 <ItemLink id="gregtech:gt.blockreinforced:3"/><ItemImage id="gregtech:gt.blockreinforced:3"/>
- 148 <ItemLink id="gregtech:gt.blockcasings2:15"/><ItemImage id="gregtech:gt.blockcasings2:15"/>
- 146 <ItemLink id="gregtech:gt.blockframes:389"/><ItemImage id="gregtech:gt.blockframes:389"/>
- 143 <ItemLink id="gregtech:gt.blockcasings2:1"/><ItemImage id="gregtech:gt.blockcasings2:1"/>
- 135 <ItemLink id="gregtech:gt.blockcasings4"/><ItemImage id="gregtech:gt.blockcasings4"/>
- 51 <ItemLink id="gregtech:gt.blockcasings10:9"/><ItemImage id="gregtech:gt.blockcasings10:9"/>
- 40 <ItemLink id="gregtech:gt.sheetmetal:390"/><ItemImage id="gregtech:gt.sheetmetal:390"/>
- 18 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 1+ Escotilha de Energia (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:40"/>
- 1 Escotilha de Manutenção (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:90"/>
- 0+ Barramento de Entrada (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:70"/>
- 0+ Escotilha de Entrada (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:50"/>
- 0+ Barramento de Saída (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:80"/>
- 0+ Escotilha de Saída (qualquer carcaça de geladeira) <ItemImage id="gregtech:gt.blockmachines:60"/>

### Compartilhamento de Paredes:
As <Color id="GREEN">EnFs</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Isso NÃO inclui nenhuma das carcaças resfriadas de infinito. 

## Uso:
A <Color id="GREEN">EnF</Color> é uma melhoria direta do Congelador a Vácuo porque opera a até 1.200% de velocidade, oferece 256 paralelos, suporta escotilhas de energia multi-ampere e a laser para overclocking pesado e possui pulos de nível ilimitados. Isso significa que ela pode executar qualquer receita independentemente do nível de voltagem, desde que haja energia suficiente. Por exemplo, uma escotilha de energia a laser ZPM 256A pode executar receitas de UIV.

O modificador de velocidade da <Color id="GREEN">EnF</Color> aumenta até 1,5x durante a atividade e diminui de volta para 1,0x quando ociosa, conforme visto abaixo. Leva 5 minutos de atividade contínua para atingir o modificador de velocidade máximo, mas apenas 20 segundos para perdê-lo completamente. Opcionalmente, ative o resfriamento por crioteo na interface do controlador para multiplicar por 5x a taxa na qual o modificador de velocidade aumenta, ao custo de 250-375 L/s de crioteo gélido. A taxa de consumo escala linearmente com o modificador de velocidade, mas permite que a <Color id="GREEN">EnF</Color> atinja o modificador de velocidade máximo de 1,5x em apenas 1 minuto. Ficar sem crioteo gélido enquanto o resfriamento por crioteo está ativado faz com que a máquina desligue imediatamente e anule a receita atual.

- +0,00833 de modificador de velocidade a cada 5 segundos enquanto ativa (resfriamento por crioteo desativado), 5 minutos até o máximo
- +0,04167 de modificador de velocidade a cada 5 segundos enquanto ativa (resfriamento por crioteo ativado), 1 minuto até o máximo
- -0,025 de modificador de velocidade por segundo enquanto ociosa, 20 segundos até o mínimo

## Resfriamento Subespacial
Aprimore a estrutura da <Color id="GREEN">EnF</Color> com carcaças resfriadas de infinito para desbloquear o resfriamento subespacial, que multiplica instantaneamente a velocidade da máquina ao custo de refrigerantes exóticos. Se o resfriamento por crioteo estiver ativado, o bônus de velocidade também se aplica à taxa de consumo de crioteo gélido. Observe que isso acumula multiplicativamente com o modificador de velocidade de 1,5x mencionado anteriormente para atingir até 1.200% de velocidade. O tempo até o máximo continua sendo de 5 minutos sem o resfriamento por crioteo e 1 minuto com o resfriamento por crioteo, porque esses bônus de velocidade são aplicados imediatamente. Os refrigerantes exóticos não acumulam, e ficar sem eles após fornecê-los faz com que a máquina desligue imediatamente e anule a receita atual. 

| Refrigerante Exótico | Taxa de Entrada | Bônus de Velocidade | Velocidade Máxima | Crioteo Gélido |
| --------------- | --------------- | --------------- | --------------- | --------------- |
| Nenhum | 0 L/s | 1,0x | 150% | 250 - 375 L/s |
| Infinito Fundido | 20 L/s | 2,0x | 300% | 500 - 750 L/s |
| Espaço-Tempo Fundido | 20 L/s | 4,0x | 600% | 1.000 - 1.500 L/s |
| Eternidade Fundida | 20 L/s | 8,0x | 1.200% | 1.500 - 3.000 L/s |