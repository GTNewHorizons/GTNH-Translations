---
item_ids:
- gregtech:gt.blockmachines:15535
navigation:
  title: Motor de Combustível Químico Universal
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15535
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Motor de Combustível Químico Universal
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15535"/>
</GameScene>
O <Color id="GREEN">Motor de Combustível Químico Universal (UCFE)</Color> é um multibloco de nível IV para gerar energia a partir de quase qualquer tipo de líquido combustível. O <Color id="GREEN">UCFE</Color> combina efetivamente as receitas da Turbina a Gás Grande <ItemImage id="gregtech:gt.blockmachines:15527"/>, do Motor Rocketdyne F-1A <ItemImage id="gregtech:gt.blockmachines:996"/> e do Motor de Combustão Grande <ItemImage id="gregtech:gt.blockmachines:15533"/> em uma única máquina muito eficiente, SEM limite superior para seu EU/t. A única exceção são os semifluídos, que ainda exigem o Queimador de Semifluídos Grande <ItemImage id="gregtech:gt.blockmachines:31026"/>. O único outro requisito de entrada é o promotor de combustão, que também melhora a eficiência do combustível até o máximo de 150%. Combustíveis de foguete usam significativamente menos promotor de combustão do que combustíveis a gás/diesel.

[Planejador de Energia do GTNH ](https://docs.google.com/spreadsheets/d/1KDitUw4xMIhlRBaEzPe62n_0hlhH37H9E1voBPCXKN4/edit?gid=589078529#gid=589078529)
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura em si mudou; a funcionalidade principal do multibloco continua igual à anterior

## Construção
O <Color id="GREEN">UCFE</Color> não possui componentes divididos por nível. A escotilha dínamo é limitada à carcaça central na parte traseira da estrutura. Os barramentos/escotilhas restantes podem substituir qualquer carcaça de máquina de titânio estável em qualquer lugar da estrutura. <Color id="BLUE">Escotilhas Dínamo Multi-Ampere e a Laser</Color> são suportadas para geração pesada de energia. O combustível e o promotor de combustão podem ser fornecidos através da mesma escotilha de entrada, se preferir. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15535"/><ItemImage id="gregtech:gt.blockmachines:15535"/>
- 100-115 <ItemLink id="gregtech:gt.blockcasings4:2"/><ItemImage id="gregtech:gt.blockcasings4:2"/>
- 72 <ItemLink id="gregtech:gt.blockframes:473"/><ItemImage id="gregtech:gt.blockframes:473"/>
- 39 <ItemLink id="gregtech:gt.blockcasings8"/><ItemImage id="gregtech:gt.blockcasings8"/>
- 20 <ItemLink id="gregtech:gt.blockcasings4:13"/><ItemImage id="gregtech:gt.blockcasings4:13"/>
- 12 <ItemLink id="gregtech:gt.blockcasings2:14"/><ItemImage id="gregtech:gt.blockcasings2:14"/>
- 10 <ItemLink id="gregtech:gt.blockcasings4:3"/><ItemImage id="gregtech:gt.blockcasings4:3"/>
- 1 Escotilha Dínamo (carcaça de máquina central traseira) <ItemImage id="gregtech:gt.blockmachines:30"/>
- 1 Escotilha de Manutenção (qualquer carcaça de máquina) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça de máquina) <ItemImage id="gregtech:gt.blockmachines:91" />
- 1+ Escotilha de Entrada (qualquer carcaça de máquina) <ItemImage id="gregtech:gt.blockmachines:50" />

### Compartilhamento de Paredes
Os <Color id="GREEN">UCFEs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Isso NÃO inclui a escotilha de entrada devido à restrição em sua localização. Recomenda-se compartilhá-los verticalmente para economizar a quantidade máxima de recursos; no entanto, isso exige que o controlador seja invertido.

## Uso
O <Color id="GREEN">UCFE</Color> consome todo o combustível e promotor de combustão na(s) escotilha(s) de entrada a cada segundo. A energia gerada é passada para a escotilha dínamo ao longo do segundo seguinte. Se o buffer da escotilha dínamo encher, a máquina para imediatamente. Se o EU/t total gerado for maior que a vazão da escotilha dínamo, a energia excedente será anulada.

Apesar do que diz a dica de ferramenta, o <Color id="GREEN">UCFE</Color> NÃO possui nenhum tipo de período de aquecimento e libera imediatamente a quantidade máxima de energia que pode gerar. Isso significa que ele NÃO requer um latch RS conectado a um Supercapacitor Lapotrônico para economizar combustível. Em vez disso, basta usar uma cobertura detectora de energia e uma cobertura controladora de máquina para ativar o <Color id="GREEN">UCFE</Color> sempre que a energia estiver abaixo de 95%. 

## Combustível
O <Color id="GREEN">UCFE</Color> gera energia a partir de combustíveis a gás, diesel e de foguete. As opções mais populares são nitrobenzeno, diesel impulsionado por cetano, gasolina de alta octanagem, mistura densa de combustível de hidrazina e o combustível de foguete verde. Observe que semifluídos como combustível pesado, óleo bruto e óleo nefasto NÃO estão incluídos, pois só podem ser queimados no Queimador de Semifluídos Grande <ItemImage id="gregtech:gt.blockmachines:31026"/>.

## Promotor de Combustão
Além do combustível, a única outra entrada para o <Color id="GREEN">UCFE</Color> é o promotor de combustão, uma substância fluida que fornece as condições necessárias para reações de combustão. O promotor de combustão também melhora a eficiência do combustível de acordo com a seguinte equação, onde $$C$$ é uma constante associada ao tipo de combustível que está sendo queimado e $$R$$ é a proporção de promotor de combustão para combustível. A eficiência máxima é de 150% e NÃO há limites suaves ou superiores no EU/t total.

<Latex formula="EU/t = L/s \times EU/L \times 1.5e^{-C/R} \div 20">
  Onde:
- $$C$$: Constante associada ao tipo de combustível
- $$R$$: Proporção de Promotor de Combustão para combustível
</Latex>

O gráfico a seguir ilustra a relação entre a eficiência e a proporção ($$R$$) de promotor de combustão para combustível para os dois valores diferentes de $$C$$. Observe que os combustíveis de foguete atingem o máximo em torno de uma proporção de 0,5, o que significa que a taxa de entrada do promotor de combustão não deve exceder 50% da taxa de entrada de combustível. Combustíveis a gás/diesel, no entanto, atingem o máximo em torno de uma proporção de 2,0, o que significa que a taxa de entrada do promotor de combustão não deve exceder 200% da taxa de entrada de combustível. Essa relação permanece verdadeira independentemente do valor energético do combustível, pois a proporção é baseada apenas em L/s. 

<FunctionGraph title="Eficiência dos Combustíveis com Base na Proporção de Promotor" xRange="0..2" domain="0..2" xLabel="Proporção de Promotor de Combustão para Combustível ($$R$$)" yLabel="Eficiência (%)"> <Plot expr="1.5*e^((-0.04)/x)*100" color="#ff55ff" label="Combustíveis a Gás/Diesel (C=0.04)"/>
<Plot expr="1.5*e^((-0.005)/x)*100" color="#ffff55" label="Combustíveis de Foguete (C=0.005)"/>
</FunctionGraph>