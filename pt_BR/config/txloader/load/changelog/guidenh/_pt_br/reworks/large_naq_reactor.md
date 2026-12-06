---
item_ids:
- gregtech:gt.blockmachines:15537
navigation:
  title: Reator de Naquadah Grande
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15537
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Reator de Naquadah Grande

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15537"/>
</GameScene>
O <Color id="GREEN">Reator de Naquadah Grande (LNR)</Color> é um multibloco de nível ZPM para gerar energia a partir de combustíveis líquidos à base de naquadah. O <Color id="GREEN">LNR</Color> converte o combustível diretamente em EU, não possui período de aquecimento e não usa turbinas. O único desafio é atender aos requisitos de entrada: só pode haver UM tipo de combustível nas escotilhas de entrada a qualquer momento, e o <Color id="GREEN">LNR</Color> deve ser abastecido com 2.400 L/s de ar líquido para gerar energia. Opcionalmente, forneça um refrigerante para aumentar a eficiência da máquina e/ou um líquido excitado para aumentar a vazão geral da máquina. Um único <Color id="GREEN">LNR</Color> pode gerar até 665B EU/t (com os líquidos de nível mais alto), o que significa que ele escala muito bem nos níveis de voltagem superiores. O <Color id="GREEN">LNR</Color> é substituído pela Unidade Terrestre de Enxame de Dyson <ItemImage id="gregtech:gt.blockmachines:14001"/> ou pelo Sequenciador de Estabilização de Antimatéria Semi-Estável (SSASS) <ItemImage id="gregtech:gt.blockmachines:32027"/>.

Os dois primeiros níveis de combustível líquido à base de naquadah (combustível naq) são fabricados no Reator de Fusão e no Reator Químico Grande, respectivamente. Os quatro níveis restantes são todos fabricados na [Refinaria de Combustível de Naquadah](./naq_refinery.md), que usa bobinas avançadas de restrição de campo para desbloquear novas receitas. O combustível Mk-V também é usado para fabricar combustível estelar, e os combustíveis exauridos Mk-V e Mk-VI são usados pelo SSASS para estabilização de ativação. O Ativador de Nêutrons <ItemImage id="gregtech:gt.blockmachines:32013"/> pode acelerar significativamente o decaimento do combustível naq, mas não gera energia.

[Planejador de Energia do GTNH](https://docs.google.com/spreadsheets/d/1KDitUw4xMIhlRBaEzPe62n_0hlhH37H9E1voBPCXKN4/edit?gid=589078529#gid=589078529)
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura deste multibloco mudou; as mecânicas permanecem as mesmas

## Construção
O <Color id="GREEN">LNR</Color> não possui componentes divididos por nível. Barramentos/escotilhas podem substituir qualquer carcaça de reator de naquadah em qualquer lugar da estrutura. Uma escotilha de entrada de estoque é altamente recomendada para armazenar os quatro fluidos de entrada diferentes. Escotilhas dínamo multi-ampere e a laser são suportadas para geração pesada de energia, mas não pode haver mais de uma. O <Color id="GREEN">LNR</Color> desliga se a escotilha dínamo não puder suportar 100% da saída de energia atual, portanto é praticamente obrigatório usar uma escotilha dínamo a laser de alta amperagem. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15537"/><ItemImage id="gregtech:gt.blockmachines:15537"/>
- 130-141 <ItemLink id="gregtech:gt.blockcasings13:15"/><ItemImage id="gregtech:gt.blockcasings13:15"/>
- 81 <ItemLink id="GoodGenerator:MAR_Casing"/><ItemImage id="GoodGenerator:MAR_Casing"/>
- 32 <ItemLink id="GoodGenerator:radiationProtectionSteelFrame"/><ItemImage id="GoodGenerator:radiationProtectionSteelFrame"/>
- 1 Escotilha Dínamo (qualquer carcaça de reator) <ItemImage id="gregtech:gt.blockmachines:30"/>
- 1 Escotilha de Manutenção (qualquer carcaça de reator) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0+ Escotilha de Entrada (qualquer carcaça de reator) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Escotilha de Saída (qualquer carcaça de reator) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
<FloatingImage src="../assets/reworks/lnr_wallshare.png" displayWidth="128" align="right">
  <ImageAnnotation>
    Um exemplo de um reator duplo com compartilhamento de paredes
  </ImageAnnotation>
</FloatingImage>
O <Color id="GREEN">LNR</Color> pode compartilhar cada um de seus lados ou a esfera no centro da estrutura para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Isso inclui a escotilha dínamo a laser se ela tiver vazão suficiente para suportar de 2 a 4 máquinas simultaneamente. A imagem acima mostra duas máquinas, mas uma terceira poderia ser colocada no eixo restante, se preferir (requer um espelho a laser). 

## Uso
Comparado a outros multiblocos geradores, o <Color id="GREEN">LNR</Color> é muito simples de usar. O <Color id="GREEN">LNR</Color> converte o combustível diretamente em EU, não possui período de aquecimento e não usa turbinas. O único desafio é atender aos seguintes requisitos de entrada:

- Só pode haver UM tipo de combustível nas escotilhas de entrada a qualquer momento, caso contrário a máquina EXPLODE.
- O <Color id="GREEN">LNR</Color> deve ser abastecido com 2.400 L/s de ar líquido para gerar energia, caso contrário o combustível é anulado.
- A escotilha dínamo deve ser grande o suficiente para suportar 100% da saída de energia atual, caso contrário a máquina desliga.

## Refrigerante
Opcionalmente, um refrigerante pode ser fornecido para aumentar a eficiência do <Color id="GREEN">LNR</Color>. Cada um dos fluidos a seguir multiplica o EU/t atual sem aumentar a taxa de consumo de combustível nem reduzir a duração da receita. O refrigerante é estritamente um benefício para a máquina. Não pode haver mais de um tipo de refrigerante, pois eles não acumulam. 

| Refrigerante | Eficiência | Quantidade |
| --------------- | --------------- | --------------- |
| Refrigerante IC2 | 105% | 1.000 L/s |
| Super Refrigerante | 150% | 1.000 L/s |
| Crioteo | 275% | 1.000 L/s |
| Fluido Temporal Rico em Táquions | 500% | 20 L/s |

## Impulsionador
Opcionalmente, um impulsionador pode ser fornecido para aumentar a vazão do <Color id="GREEN">LNR</Color>. Cada um dos fluidos a seguir multiplica o EU/t atual e a quantidade de combustível consumida, de forma semelhante aos paralelos. Isso não aumenta o consumo de oxigênio ou refrigerante. Impulsionadores economizam estritamente a necessidade de espalhar máquinas adicionais. Não pode haver mais de um tipo de impulsionador, pois eles não acumulam. 

| Impulsionador | Multiplicador | Quantidade |
| --------------- | --------------- | --------------- |
| Césio Fundido | 2x | 180 L/s |
| Urânio-235 Fundido | 3x | 180 L/s |
| Naquadah Fundido | 4x | 20 L/s |
| Catalisador de Separação Atômica Fundido | 16x | 20 L/s |
| Fluido Espacialmente Ampliado | 64x | 20 L/s |