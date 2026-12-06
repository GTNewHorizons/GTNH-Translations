---
item_ids:
- gregtech:gt.blockmachines:12791
navigation:
  title: Reator Resfriado a Gás de Alta Temperatura
  parent: multis.md
  icon: gregtech:gt.blockmachines:12791
categories:
- New Multiblocks
author: Skorched
date: 2026-05-31
---

# Reator Resfriado a Gás de Alta Temperatura
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:12791" />
</GameScene>
O <Color id="GREEN">Reator Resfriado a Gás de Alta Temperatura (High Temperature Gas-Cooled Reactor - HTGR)</Color> é um multiblock de nível IV que decai esferas TRISO <ItemImage id="kubatech:htgr_item_triso_fuel:1"/> por fissão para obter seus valiosos subprodutos. O <Color id="GREEN">HTGR</Color> precisa ser abastecido inicialmente com pelo menos 100 esferas TRISO e 51,200L de hélio para começar a processar, mas ter qualquer quantidade abaixo do máximo de 10,000 esferas TRISO e 512,000L de hélio reduz a eficiência e aumenta o consumo de energia. Opcionalmente, forneça refrigerante do IC2 (IC2 coolant) e/ou água destilada para acelerar drasticamente o processo de decaimento e reduzir a duração máxima de 1,000 segundos para apenas 10 segundos. O <Color id="GREEN">TRISO</Color> consome até 0.14% das esferas TRISO e 0.05% do hélio logo no início de cada operação, mas então usa apenas 1,536 EU/t para produzir até 5,000 L/t de refrigerante quente (hot coolant) e 160,000 L/t de vapor pelos próximos 10 segundos. Esferas TRISO esgotadas podem ser recicladas em uma Centrífuga Industrial (Industrial Centrifuge) para recuperar a maior parte das entradas originais e alguns subprodutos extras, como sunnarium, índio, pó de lutécio e lantânio. A vazão máxima de combustível é de 5,094 esferas TRISO por hora.

O refrigerante quente é usado pela Caldeira Térmica (Thermal Boiler) <ItemImage id="gregtech:gt.blockmachines:15557"/>, Grande Trocador de Calor (Large Heat Exchanger) <ItemImage id="gregtech:gt.blockmachines:1154"/> ou Whakawhiti Wera XL <ItemImage id="gregtech:gt.blockmachines:31079"/> para produzir vapor superaquecido (superheated steam), ou no Trocador de Calor Extremo (Extreme Heat Exchanger) para produzir vapor supercrítico (supercritical steam). O vapor é então usado para gerar energia em Grandes Turbinas a Vapor (Large Steam Turbines). Espere mais de 111A de energia LuV na eficiência máxima.

O <Color id="GREEN">HTGR</Color> é muito semelhante ao <Color id="RED">Reator de Alta Temperatura de Tório (Thorium High Temperature Reactor - THTR)</Color>. A diferença é que o <Color id="RED">THTR</Color> funciona por muito mais tempo e produz quase nenhum subproduto. Em outras palavras, use o <Color id="GREEN">HTGR</Color> para recursos e o <Color id="RED">THTR</Color> para energia. 
<br clear="all"/>

## Construção:
O <Color id="GREEN">HTGR</Color> consiste em quatro estruturas individuais. As localizações exatas dessas estruturas são fixas em relação ao controlador, e todas as quatro são necessárias para que a estrutura se forme. A grande esfera roxa é o reator, que possui um barramento de entrada (input bus) no topo para esferas TRISO e um barramento de saída (output bus) na parte inferior para esferas TRISO esgotadas <ItemImage id="kubatech:htgr_item_burned_triso_fuel:3"/>. A estrutura vertical alta no meio é a torre de refrigerante primária, que tem uma escotilha de entrada (input hatch) na lateral para refrigerante do IC2 e uma escotilha de saída (output hatch) no topo para refrigerante quente. A estrutura vertical menor na borda é a torre de refrigerante secundária, que tem uma escotilha de entrada perto do topo para água destilada e uma escotilha de saída perto da base para vapor. A escotilha de entrada de hélio, a escotilha de energia e a escotilha de manutenção ficam limitadas às três carcaças superiores acima da bomba no centro da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas e não pode haver mais de uma escotilha de energia comum. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:12791"/><ItemImage id="gregtech:gt.blockmachines:12791"/>
- 273 <ItemLink id="gregtech:gt.blockcasings13:3"/><ItemImage id="gregtech:gt.blockcasings13:3"/>
- 272 <ItemLink id="gregtech:gt.blockcasings10:3"/><ItemImage id="gregtech:gt.blockcasings10:3"/>
- 164 <ItemLink id="gregtech:gt.blockframes:81"/><ItemImage id="gregtech:gt.blockframes:81"/>
- 162 <ItemLink id="gregtech:gt.blockcasings13:1"/><ItemImage id="gregtech:gt.blockcasings13:1"/>
- 45 <ItemLink id="gregtech:gt.blockcasings2:15"/><ItemImage id="gregtech:gt.blockcasings2:15"/>
- 41 <ItemLink id="gregtech:gt.blockcasings13:2"/><ItemImage id="gregtech:gt.blockcasings13:2"/>
- 30 <ItemLink id="gregtech:gt.blockcasings2:14"/><ItemImage id="gregtech:gt.blockcasings2:14"/>
- 24 <ItemLink id="gregtech:gt.blockcasings13"/><ItemImage id="gregtech:gt.blockcasings13"/>
- 23 <ItemLink id="gregtech:gt.blockcasings:5"/><ItemImage id="gregtech:gt.blockcasings:5"/>
- 20 <ItemLink id="gregtech:gt.blockcasings13:4"/><ItemImage id="gregtech:gt.blockcasings13:4"/>
- 17 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 3 <ItemLink id="gregtech:gt.blockcasings2:10"/><ItemImage id="gregtech:gt.blockcasings2:10"/>
- 2 <ItemLink id="gregtech:gt.blockcasings2:11"/><ItemImage id="gregtech:gt.blockcasings2:11"/>
- 1 <ItemLink id="gregtech:gt.blockcasings2:6"/><ItemImage id="gregtech:gt.blockcasings2:6"/>
- 1 Escotilha de Energia (qualquer carcaça superior na bomba) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça superior na bomba) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Barramento de Entrada (um para esferas TRISO) <ItemImage id="gregtech:gt.blockmachines:70" />
- 3 Escotilhas de Entrada (uma para refrigerante do IC2, uma para água destilada, uma para hélio) <ItemImage id="gregtech:gt.blockmachines:50" />
- 1 Barramento de Saída (um para esferas TRISO esgotadas) <ItemImage id="gregtech:gt.blockmachines:80" />
- 2 Escotilhas de Saída (uma para refrigerante quente, uma para vapor) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes (Wallsharing):
Os <Color id="GREEN">HTGRs</Color> não podem compartilhar nenhuma parte significativa de sua estrutura devido às restrições na localização dos barramentos/escotilhas e à incapacidade de girar ou espelhar o controlador. Nem mesmo a parte do reator pode ser compartilhada porque não é perfeitamente simétrica. 

## Uso:
O <Color id="GREEN">HTGR</Color> possui dois modos de operação, listados abaixo. Alterne os modos clicando com o botão direito no controlador com uma chave de fenda (screwdriver) enquanto a máquina estiver ociosa.

- Normal - Armazena esferas TRISO e hélio internamente e inicia o processamento quando as condições mínimas são atendidas.
- Esvaziamento (Emptying) - Devolve todas as esferas TRISO armazenadas internamente para o barramento de saída.

O <Color id="GREEN">HTGR</Color> usa gás hélio para estabilizar o decaimento por fissão das esferas TRISO dentro do reator. O refrigerante do IC2 e a água destilada são opcionais, mas altamente recomendados porque aceleram drasticamente o processo de decaimento para queimar o combustível mais rápido. O produto final são esferas TRISO esgotadas, que são recicladas em uma Centrífuga Industrial para recuperar parte dos recursos originais e alguns extras para usar em outro lugar. Se presentes, o refrigerante do IC2 é convertido em refrigerante quente e a água destilada é convertida em vapor a uma taxa proporcional à quantidade de esferas TRISO e hélio. 

## Combustível:
O <Color id="GREEN">HTGR</Color> usa esferas TRISO (NÃO pastilhas / pellets) como combustível. Há 9 tipos diferentes no total, mas todos podem ser usados na mesma máquina ao mesmo tempo, se necessário. A quantidade mínima de combustível para iniciar o processamento é de 100 esferas TRISO, mas ter qualquer quantidade abaixo do máximo de 10,000 esferas TRISO reduz a eficiência da máquina, conforme visto na equação e no gráfico a seguir.

As esferas TRISO têm suas próprias estatísticas de material com base no material de que são feitas. Na dica de ferramenta (tooltip) do NEI, isso é mostrado como "Properties: [x], [y], [z]", como visto ao passar o mouse aqui: <ItemImage id="kubatech:htgr_item_burnerd_triso_fuel:3"/>. Essas propriedades são Base ($$b$$), Multiplicador ($$m$$) e Expoente ($$e$$), respectivamente, e estão diretamente relacionadas à geração de energia e ao tempo de processamento, como detalhado mais adiante neste capítulo:

A eficiência não pode ser aumentada enquanto a máquina estiver ativa e não pode exceder 100%. Problemas de manutenção reduzem a eficiência máxima em 20% cada. 

<Latex formula="\text{Eficiência\%} = 0.1 + 0.9 \Biggl( 1 - \Biggl( 1 - \frac{\text{Esferas TRISO}}{10,000} \Biggr)^3 \Biggr)"/>


<FunctionGraph title="Eficiência do HTGR com base nas Esferas TRISO armazenadas" xRange="0..10000" domain="0..100" xLabel="Esferas TRISO" yLabel="Eficiência (%)"> 
<Plot expr="0.1 + 0.9 * (1 - (1 - (x)/(10000))^3) * 100" color="#ff55ff"/>
</FunctionGraph>


A eficiência do <Color id="GREEN">HGTR</Color> é diretamente proporcional à duração de cada operação e às estatísticas do material usado, conforme visto na equação a seguir.

<Latex formula="\text{Duração (s) } = (100 + (900 \times \text{Eficiência})) \times \eta">
  Onde:
  $$\eta$$: Modificador de Tempo de Processamento
</Latex>
<Latex formula="\eta = \frac{1}{e^2}">
  Onde:
  $$\eta$$: Modificador de Tempo de Processamento
  $$e$$: Estatística de Expoente da esfera TRISO usada
</Latex>

A eficiência do <Color id="GREEN">HGTR</Color> também é diretamente proporcional à quantidade de esferas TRISO consumidas/queimadas por operação, conforme visto na equação a seguir. O máximo é de 14.15 esferas TRISO por operação, mas a taxa (sem refrigerante) é fixa em 51 por hora independentemente da duração, já que ambas as variáveis escalam linearmente com a eficiência.

<Latex formula="-\text{Esferas/Operação} = \text{Esferas TRISO} \times \frac{\pi - 3}{100} \times \text{Eficiência}"/>

O <Color id="GREEN">HGTR</Color> emite o mesmo número de esferas TRISO esgotadas. Centrifugue as esferas TRISO para obter vários subprodutos úteis, conforme visto nas tabelas a seguir. A maioria das entradas é devolvida para fazer mais combustível e há algumas saídas adicionais para usar em outro lugar. Mais notavelmente, esferas TRISO de pedra luminosa (glowstone) produzem sunnarium, esferas TRISO de prata produzem índio, esferas TRISO de tório produzem lutécio e esferas TRISO de césio produzem lantânio. 

## Refrigerante:
O único refrigerante obrigatório no <Color id="GREEN">HGTR</Color> é o hélio. A quantidade mínima de hélio para iniciar o processamento é de 51,200L, mas ter qualquer quantidade abaixo do máximo de 512,000L aumenta o consumo de energia da máquina, conforme visto na equação a seguir. O consumo máximo de energia é de 61,440 EU/t e o consumo mínimo é de 1,536 EU/t. O <Color id="GREEN">HGTR</Color> consome exatamente 0.05% do hélio atual no início de cada operação, então o reator precisa ser reabastecido lentamente ao longo do tempo.

<Latex formula="-\text{EU/t} = 1,536 \times \Biggl( 1 + 39 \times \Biggl( 1 - \frac{\text{Hélio} - 51,200}{460,800} \Biggr) \Biggr)"/>

Opcionalmente, forneça refrigerante do IC2 e/ou água destilada para acelerar drasticamente o processo de decaimento das esferas TRISO. O refrigerante do IC2 pula 7% da duração total por segundo, a água destilada pula 3% da duração total por segundo e juntos pulam 10% da duração total por segundo. Isso significa que uma operação completa de 1,000 segundos pode terminar em menos de 10 segundos e ainda consome a mesma quantidade de esferas TRISO. Embora terrivelmente ineficiente para geração de energia, isso é extremamente útil para reprodução/criação (breeding) e coleta de subprodutos. A taxa base de 51 esferas TRISO por hora aumenta até 5,094 esferas TRISO por hora.

A quantidade de refrigerante do IC2 e água destilada usada pelo <Color id="GREEN">HGTR</Color> depende da quantidade atual de esferas TRISO e da quantidade atual de hélio, conforme visto na tabela a seguir. O refrigerante do IC2 é convertido em refrigerante quente na proporção exata de 1:1, enquanto a água destilada é convertida em vapor na proporção de 1:160. 

## Energia:
Apesar dos altos custos de manutenção, o <Color id="GREEN">HGTR</Color> emite impressionantes 5,000 L/t de refrigerante quente e 160,000 L/t de vapor por até 10 segundos por operação. A vazão do refrigerante por si só é ligeiramente maior que a do Reator de Alta Temperatura de Tório <ItemImage id="gregtech:gt.blockmachines:12733"/>, 72x maior que a saída de um Reator de Fluido (Fluid Reactor) e 26x maior que a saída de uma Bomba de Aquecimento Geotérmico Profundo (Deep Earth Heating Pump) <ItemImage id="gregtech:gt.blockmachines:12729"/>. Também é mais do que suficiente para gerar vapor supercrítico (SC) em um Trocador de Calor Extremo e vapor superaquecido (SH) em uma Caldeira Térmica, Grande Trocador de Calor ou Whakawhiti Wera XL. O único problema é que tanto refrigerante quente exige muitos trocadores de calor e um suprimento massivo de água destilada, conforme visto na tabela a seguir. O EHE é recomendado no lugar do WWXL porque o vapor supercrítico rende mais energia no geral, mesmo exigindo mais máquinas para construir.

Proporções de Conversão

- 1 L/t de Refrigerante Quente = 200 L/t de Vapor SC (EHE) ou 200 L/t de Vapor SH (Caldeira Térmica, LHE, WWXL)
- 200 L/t de Vapor SC = 200 L/t de Vapor SH = 200 L/t de Vapor
- 160 L/t de Vapor = 1 L/t de Água Destilada

Embora a saída de refrigerante quente e vapor seja de até 5,000 L/t e 160,000 L/t respectivamente, a taxa de saída está diretamente relacionada às estatísticas das esferas TRISO usadas por meio da equação a seguir:

<Latex formula="\text{Saídas /t} = \text{Saídas Base} \times b\times(m^e)">
  Onde:
    $$b$$: Estatística Base do Material
    $$m$$: Estatística de Multiplicador do Material
    $$e$$: Estatística de Expoente do Material
</Latex>