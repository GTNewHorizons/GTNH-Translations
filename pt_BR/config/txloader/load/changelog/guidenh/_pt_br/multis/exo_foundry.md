---
item_ids:
- gregtech:gt.blockmachines:14050
navigation:
  title: Exo-Fundição
  parent: multis.md
  icon: gregtech:gt.blockmachines:14050
categories:
- New Multiblocks
author: Skorched
date: 2026-05-25
---

# Exo-Fundição
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:14050" />
</GameScene>
A <Color id="GREEN">Exo-Fundição</Color> é um multibloco de nível UEV para fundir metais líquidos em moldes em larga escala. A <Color id="GREEN">Exo-Fundição</Color> é uma melhoria direta do <ItemLink id="gregtech:gt.blockmachines:368" /> <ItemImage id="gregtech:gt.blockmachines:368" /> porque pode operar muito mais rápido com um desconto de energia maior e muito mais paralelos. Os valores exatos variam significativamente de acordo com a quantidade e o número de módulos instalados. Há sete módulos no total, e cada um concede um bônus único à máquina, mas há apenas 2/3/4 espaços dependendo do nível da estrutura. Os módulos podem ser todos diferentes ou potencialmente iguais para acumular bônus. Há também quatro combinações de módulos que oferecem bônus únicos para um desempenho ainda melhor. 
<br clear="all"/>

## Construção:
A <Color id="GREEN">Exo-Fundição</Color> está disponível em três níveis. A única diferença estrutural entre eles são os blocos de chassi magnético, e a única diferença funcional entre eles é o número de espaços de módulo (2/3/4). Barramentos/escotilhas podem substituir qualquer carcaça principal da <Color id="GREEN">Exo-Fundição</Color> em qualquer lugar da estrutura. O requisito mínimo de carcaças suporta até 25 entradas para os 35 moldes totais. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> são suportadas, mas a <Color id="GREEN">Exo-Fundição</Color> não pode fazer overclock além do nível de voltagem da escotilha de energia sem os módulos Hiper-Resfriador <ItemImage id="gregtech:gt.foundrycasings:9"/> ou Reforço Heliocast <ItemImage id="gregtech:gt.foundrycasings:7" />. Não há escotilha de manutenção ou de silenciador. Clique com o botão direito no controlador com uma chave de fenda para desativar as animações. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura com o subcanal "chassis" para especificar o nível dos blocos de chassi magnético.

Selecione quais módulos usar na interface do controlador e, em seguida, use o Projetor de Holograma de Estrutura Multibloco para construí-los. Eles aparecem como anéis ao redor da coluna central e suas estatísticas são resumidas em "display machine information" na interface do controlador. A ordem não tem efeito na operação da máquina. Remova módulos clicando com Shift + botão esquerdo neles no menu de seleção e, em seguida, destruindo-os fisicamente com uma <ItemLink id="gregtech:gt.Tool_Vajra" /> <ItemImage id="gregtech:gt.Tool_Vajra" /> ou outra ferramenta. 
### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:14050" /> <ItemImage id="gregtech:gt.blockmachines:14050" />
- 548 <ItemLink id="gregtech:gt.blockglass1:7" /> <ItemImage id="gregtech:gt.blockglass1:7" />
- 462-486 <ItemLink id="gregtech:gt.foundrycasings" /> <ItemImage id="gregtech:gt.foundrycasings" />
- 281 <ItemLink id="gregtech:gt.foundrycasings:11" /> <ItemImage id="gregtech:gt.foundrycasings:11" />
- 260 _Chassi Magnético (por Nível)_ <ItemImage id="gregtech:gt.foundrycasings:1" />
- 224 <ItemLink id="gregtech:gt.blockframes:132" /> <ItemImage id="gregtech:gt.blockframes:132" />
- 196 <ItemLink id="gregtech:gt.foundrycasings:12" /> <ItemImage id="gregtech:gt.foundrycasings:12" />
- 173 <ItemLink id="gregtech:gt.blockcasings11:7" /><ItemImage id="gregtech:gt.blockcasings11:7" />
- 1+ _Escotilha de Energia (qualquer carcaça principal da Exo-Fundição)_ <ItemImage id="gregtech:gt.blockmachines:40" />
- 0+ _Barramento de Entrada (qualquer carcaça principal da Exo-Fundição)_ <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ _Escotilha de Entrada (qualquer carcaça principal da Exo-Fundição)_ <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ _Barramento de Saída (qualquer carcaça principal da Exo-Fundição)_ <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes:
As <Color id="GREEN">Exo-Fundações</Color> podem compartilhar cada um de seus lados para economizar carcaças, componentes de módulos e barramentos/escotilhas. Porém, não compartilhe a escotilha de energia, pois a máquina puxa o máximo de amperes possível enquanto ainda houver paralelos ou overclocks disponíveis. 

# Módulos:
A <Color id="GREEN">Exo-Fundição</Color> opera a <Color id="RED">150%</Color> de velocidade e oferece <Color id="BLUE">16</Color> paralelos por nível de voltagem sem nenhum módulo, conforme visto na tabela a seguir. Ela também não pode executar receitas de UIV+ sem o módulo Reforço Heliocast <ItemImage id="gregtech:gt.foundrycasings:7" />. Isso é mais lento, menos eficiente e mais restritivo do que o <Color id="RED">Solidificador em Massa</Color> na velocidade máxima, mas essas são apenas as estatísticas base da máquina e melhoram significativamente a cada módulo instalado. A voltagem efetiva para determinar os paralelos NÃO é limitada pelo nível da escotilha de energia como ocorre nos overclocks, mas deve haver várias escotilhas de energia independentemente do número de amperes. 

Na tabela a seguir, "SCB" refere-se aos módulos <Color id="BLUE">Bacias de Fundição Superdensas</Color>, e "SCB+" refere-se ao mesmo módulo com bônus de combinação, ambos explicados mais adiante nesta seção.
### Paralelos:

|  | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |------------- |
| Base | 16 | 32 | 48 | 64 | 80 | 96 | 112 | 128 | 144 | 160 | 176 | 192 | 208 | 224 | 240 |
| 1 SCB | 28 | 56 | 84 | 112 | 140 | 168 | 196 | 224 | 252 | 280 | 308 | 336 | 364 | 392 | 420 |
| 2 SCB | 40 | 80 | 120 | 160 | 200 | 240 | 280 | 320 | 360 | 400 | 440 | 480 | 520 | 560 | 600 |
| 1 SCB+ | 34 | 68 | 102 | 136 | 170 | 204 | 238 | 272 | 306 | 340 | 374 | 408 | 442 | 476 | 510 |
| 2 SCB+ | 46 | 92 | 138 | 184 | 230 | 276 | 322 | 368 | 414 | 460 | 506 | 552 | 598 | 644 | 690 |

Há sete módulos no total e 2/3/4 espaços de módulo dependendo do nível da estrutura. Selecione quais módulos usar na interface do controlador. Os módulos podem ser todos diferentes ou potencialmente iguais para acumular bônus. As únicas exceções são os módulos Hiper-Resfriador <ItemImage id="gregtech:gt.foundrycasings:9" />, Overclocker Senciente <ItemImage id="gregtech:gt.foundrycasings:5" /> e Colapsador Universal <ItemImage id="gregtech:gt.foundrycasings:4" />, que são todos limitados a 1 por <Color id="GREEN">Exo-Fundição</Color>.

Os módulos Reforço Heliocast <ItemImage id="gregtech:gt.foundrycasings:7" /> e Overclock Senciente <ItemImage id="gregtech:gt.foundrycasings:5" /> aumentam o fator de overclock da máquina, que é uma mecânica única que simplesmente aumenta o bônus de velocidade a cada overclock. Por exemplo, um overclock imperfeito consome 4x a energia para 2x a velocidade, mas aumentar o fator de overclock em 0,35 faz com que a Exo-Fundição consuma 4x a energia para 2,35x a velocidade em vez disso. 

## Bacias de Fundição Superdensas <ItemImage id="gregtech:gt.foundrycasings:8"/>
O módulo SCB (UEV) adiciona 12 paralelos por nível de voltagem além dos 16 paralelos base por nível de voltagem, e reduz o número mínimo de carcaças em 36. Isso dá um total de 28 paralelos por nível de voltagem e espaço suficiente para 61 entradas para os 35 moldes totais. Não há limite na quantidade de módulos SCB por Exo-Fundição. Combinar o SCB com o módulo Fundidores Otimizados desbloqueia Produção Ótima (Optimum Production), que é um bônus único de +6 paralelos por nível de voltagem e +75% de velocidade. 

### Requer:
- 64 <ItemLink id="gregtech:gt.foundrycasings:8" /> <ItemImage id="gregtech:gt.foundrycasings:8" />
- 64 <ItemLink id="gregtech:gt.blockcasings10:13" /> <ItemImage id="gregtech:gt.blockcasings10:13" />
- 36 <ItemLink id="gregtech:gt.foundrycasings" /> <ItemImage id="gregtech:gt.foundrycasings" />
- 32 <ItemLink id="gregtech:gt.blockcasings10:14" /> <ItemImage id="gregtech:gt.blockcasings10:14" />
- 30 <ItemLink id="gregtech:gt.blockframes:75" /> <ItemImage id="gregtech:gt.blockframes:75" />
- 8 <ItemLink id="bartworks:bw.werkstoffblockscasing.01:10109"/> <ItemImage id="bartworks:bw.werkstoffblockscasing.01:10109"/>
- 8 <ItemLink id="gregtech:bw.sheetmetal:10109" /> <ItemImage id="gregtech:bw.sheetmetal:10109" />
- 6 <ItemLink id="gregtech:gt.sheetmetal:75" /> <ItemImage id="gregtech:gt.sheetmetal:75" />
- 4 <ItemLink id="bartworks:bw.werkstoffblockscasingadvanced.01:10109"/> <ItemImage id="bartworks:bw.werkstoffblockscasingadvanced.01:10109"/>

## Estabilizador Proto-Volt <ItemImage id="gregtech:gt.foundrycasings:6" />
O módulo PVS (UEV) subtrai 10% do custo base de EU/t das receitas e multiplica o resultado por 0,8, conforme visto na equação a seguir. Isso representa um desconto de 28% de EU/t com um PVS e um desconto de 49% de EU/t com dois PVS. Observe que isso NÃO aumenta a velocidade da Exo-Fundição, pois a duração da receita permanece inalterada. O bônus aditivo acumula com o módulo Reforço Heliocast e o bônus multiplicativo acumula com o módulo Colapsador Universal. Não há limite na quantidade de módulos PVS por Exo-Fundição. Combinar o PVS com o módulo Overclocker Senciente desbloqueia Eficiência Harmônica (Harmonic Efficiency), que é um bônus único de -50% de EU/t e +0,1 de fator de overclock. 
<Latex formula="\text{EU/t} = (100\% - \sum \text{AddBonus}) \times \prod \text{MultBonus}"/>

| Módulos   | Consumo de Energia (EU/t)    |
|--------------- | --------------- |
| 1 PVS   | $$(100\% - 10\%) \times 0.8 = 72\%$$   |
| 2 PVS   | $$(100\% - 20\%) \times 0.8^2 = 51\%$$   |
| 1 PVS+   | $$(100\% - 60\%) \times 0.8 = 32\%$$   |
| 2 PVS+   | $$(100\% - 70\%) \times 0.8^2 = 19\%$$   |

### Requer:
- 64 <ItemLink id="gregtech:gt.foundrycasings:6" /><ItemImage id="gregtech:gt.foundrycasings:6" />
- 32 <ItemLink id="gregtech:gt.blockframes:73" /><ItemImage id="gregtech:gt.blockframes:73" />
- 28 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.2:3" /> <ItemImage id="miscutils:gtplusplus.blockspecialcasings.2:3"/>
- 16 <ItemLink id="gregtech:gt.sheetmetal:112" /><ItemImage id="gregtech:gt.sheetmetal:112"/>
- 16 <ItemLink id="gregtech:gt.sheetmetal:391" /><ItemImage id="gregtech:gt.sheetmetal:391"/>
- 16 <ItemLink id="gregtech:gt.sheetmetal:69" /><ItemImage id="gregtech:gt.sheetmetal:69"/>
- 4 <ItemLink id="gregtech:gt.sheetmetal:112" /><ItemImage id="gregtech:gt.sheetmetal:112"/>
- 4 <ItemLink id="gregtech:gt.blockcasings11:5" /><ItemImage id="gregtech:gt.blockcasings11:5" />

## Fundidores Otimizados <ItemImage id="gregtech:gt.foundrycasings:10" />
O módulo SC (UEV) aumenta a velocidade base da Exo-Fundição em 150% além da velocidade base de 150%, conforme visto na equação a seguir. Isso dá um total de 300% de velocidade com um SC e 450% com dois SC. O bônus aditivo acumula com o módulo Reforço Heliocast e o bônus multiplicativo do módulo Colapsador Universal é aplicado em seguida. Não há limite na quantidade de módulos SC por Exo-Fundição. Combinar o SC com o módulo Bacias de Fundição Superdensas desbloqueia Produção Ótima (Optimum Production), que é um bônus único de +6 paralelos por nível de voltagem e +75% de velocidade. 
<Latex formula="(150\% + \sum \text{AddBonus}) \times \prod \text{MultBonus}" />

| Módulos   | Velocidade    |
|--------------- | --------------- |
| 1 SC   | $$(150\% + 150\%) \times 1 = 300\%$$   |
| 2 SC   | $$(150\% + 300\%) \times 1 = 450\%$$   |
| 1 SC+   | $$(150\% + 225\%) \times 1 = 375\%$$   |
| 2 SC+   | $$(150\% + 375\%) \times 1 = 525\%$$   |

### Requer:
- 64 <ItemLink id="gregtech:gt.foundrycasings:10" /><ItemImage id="gregtech:gt.foundrycasings:10" />
- 28 <ItemLink id="gregtech:gt.blockframes:974" /><ItemImage id="gregtech:gt.blockframes:974" />
- 24 <ItemLink id="gregtech:gt.blockframes:329" /><ItemImage id="gregtech:gt.blockframes:329" />
- 16 <ItemLink id="gregtech:gt.sheetmetal:974" /><ItemImage id="gregtech:gt.sheetmetal:974" />
- 12 <ItemLink id="miscutils:gtplusplus.blockcasings.5:3" /><ItemImage id="miscutils:gtplusplus.blockcasings.5:3" />
- 12 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.1:13" /><ItemImage id="miscutils:gtplusplus.blockspecialcasings.1:13" />

## Hiper-Resfriador <ItemImage id="gregtech:gt.foundrycasings:9" />
O módulo HC (UIV) consome refrigerante enquanto a máquina está funcionando para aumentar o número máximo de overclocks além do nível de voltagem da escotilha de energia. Forneça o refrigerante por meio de uma escotilha de entrada no próprio módulo, NÃO na Exo-Fundição. O número de overclocks adicionais depende do tipo de refrigerante fornecido, conforme visto na tabela a seguir. Há um limite de 1 módulo HC por Exo-Fundição. Combinar o HC com o módulo Colapsador Universal desbloqueia Potencial Realizado (Realized Potential), que é um bônus único que permite que a eternidade seja usada como refrigerante para até 3 overclocks adicionais, multiplica o consumo de energia por 2x e multiplica a velocidade por 2x. 
| Refrigerante | Taxa | Overclocks |
| --------------- | --------------- | --------------- |
| Super Refrigerante | 100 L/s | +1 |
| Espaço-Tempo | 50 L/s | +2 |
| Eternidade* | 25 L/s | +3 |

### Requer:
- 64 <ItemLink id="gregtech:gt.sheetmetal:389" /> <ItemImage id="gregtech:gt.sheetmetal:389" />
- 48 <ItemLink id="gregtech:gt.blockframes:394" /><ItemImage id="gregtech:gt.blockframes:394" />
- 36 <ItemLink id="gregtech:gt.foundrycasings:9" /><ItemImage id="gregtech:gt.foundrycasings:9"/>
- 20 <ItemLink id="gregtech:gt.blockcasings8:14" /> <ItemImage id="gregtech:gt.blockcasings8:14" />
- 19 <ItemLink id="miscutils:gtplusplus.blockcasings.3:10"/><ItemImage id="miscutils:gtplusplus.blockcasings.3:10" />
- 16 <ItemLink id="gregtech:gt.sheetmetal:985" /><ItemImage id="gregtech:gt.sheetmetal:985"/>
- 1 Escotilha de Entrada (qualquer carcaça criogênica) <ItemImage id="gregtech:gt.blockmachines:70" />

## Reforço Heliocast <ItemImage id="gregtech:gt.foundrycasings:7" />
O módulo HR (UIV) desbloqueia receitas de UIV+ para a Exo-Fundição. Isso inclui todas as receitas de solidificador de fluidos com hipogênio, eternidade, universium ou magmatter, bem como vidro borossilicato reforçado transcendentalmente e vidro de foco de realinhamento de radiação hawking. Não há limite na quantidade de módulos HR por Exo-Fundição. Combinar o HR consigo mesmo desbloqueia Núcleo Superestável (Superstable Core), que é um bônus escalonável baseado no número total de módulos HR, conforme visto na tabela a seguir. 

| Módulos   | Bônus    |
|--------------- | --------------- |
| $$\geq$$ 1 HR   | Desbloqueia Receitas de UIV+   |
| $$\geq$$ 2 HR   | +75% de Velocidade por HR   |
| $$\geq$$ 3 HR  | +6 Paralelos por Nível de Voltagem por HR, 0,1 de Fator de Overclock   |
| 4 HR   | +2 Overclocks   |

### Requer:
- 32 <ItemLink id="tectech:gt.godforgecasing:3" /><ItemImage id="tectech:gt.godforgecasing:3" />
- 24 <ItemLink id="gregtech:gt.blockframes:147" /><ItemImage id="gregtech:gt.blockframes:147" />
- 16 <ItemLink id="gregtech:gt.sheetmetal:588" /><ItemImage id="gregtech:gt.sheetmetal:588" />
- 16 <ItemLink id="tectech:tile.spatiallyTranscendentGravitationalLens" /> <ItemImage id="tectech:tile.spatiallyTranscendentGravitationalLens"/>
- 12 <ItemLink id="gregtech:gt.foundrycasings:7" /><ItemImage id="gregtech:gt.foundrycasings:7" />
- 12 <ItemLink id="gregtech:gt.blockframes:581"/><ItemImage id="gregtech:gt.blockframes:582"/>
- 12 <ItemLink id="gregtech:gt.blockframes:149"/><ItemImage id="gregtech:gt.blockframes:149"/>
- 12 <ItemLink id="gregtech:gt.blockframes:148"/><ItemImage id="gregtech:gt.blockframes:148"/>
- 12 <ItemLink id="gregtech:gt.blockframes:588"/><ItemImage id="gregtech:gt.blockframes:588"/>

## Overclocker Senciente <ItemImage id="gregtech:gt.foundrycasings:5"/>
O módulo SO (UMV) aumenta o fator de overclock da máquina em 0,35. Isso significa que cada overclock imperfeito fornece 35% de velocidade adicional, conforme visto na tabela a seguir. Há um limite de 1 módulo SO por Exo-Fundição. Combinar o SO com o módulo Estabilizador Proto-Volt desbloqueia Eficiência Harmônica (Harmonic Efficiency), que é um bônus único de -50% de EU/t e +0,1 de fator de overclock. 
| Velocidade | 1 OC | 2 OC | 3 OC | 4 OC | 5 OC |
| --------------- | --------------- | --------------- | --------------- | --------------- |--------------- |
| Base | 200% | 400% | 800% | 1.600% | 3.200% |
| $$\geq$$ 3 HR | 210% | 441% | 926% | 1.945% | 4.084% |
| 1 SO | 235% | 552% | 1.298% | 3.050% | 7.167% |
| 1 SO+ | 245% | 600% | 1.471% | 3.603% | 8.827% |

### Requer:
- 72 <ItemLink id="GoodGenerator:magneticFluxCasing"/><ItemImage id="GoodGenerator:magneticFluxCasing"/>
- 48 <ItemLink id="GoodGenerator:gravityStabilizationCasing"/><ItemImage id="GoodGenerator:gravityStabilizationCasing"/>
- 40 <ItemLink id="gregtech:gt.foundrycasings:5"/><ItemImage id="gregtech:gt.foundrycasings:5"/>
- 36 <ItemLink id="GoodGenerator:antimatterContainmentCasing"/><ItemImage id="GoodGenerator:antimatterContainmentCasing"/>
- 24 <ItemLink id="gregtech:gt.foundrycasings:1" <ItemImage id="gregtech:gt.foundrycasings:1" />
- 16 <ItemLink id="gregtech:gt.blockframes:327" /> <ItemImage id="gregtech:gt.blockframes:327" />

## Colapsador Universal <ItemImage id="gregtech:gt.foundrycasings:4"/>
O módulo UC (UXV) multiplica o consumo de energia por 4x, multiplica a velocidade por 2x e aumenta o número mínimo de carcaças em 20. Isso é efetivamente um overclock imperfeito forçado e deixa espaço para apenas 5 entradas para os 35 moldes totais. Há um limite de 1 módulo UC por Exo-Fundição. Combinar o UC com o módulo Hiper-Resfriador desbloqueia Potencial Realizado (Realized Potential), que é um bônus único que permite que a eternidade seja usada como refrigerante para até 3 overclocks adicionais, multiplica o consumo de energia por 2x e multiplica a velocidade por 2x. 

### Requer:
- 72 <ItemLink id="tectech:gt.blockcasingsBA0:11" /> <ItemImage id="tectech:gt.blockcasingsBA0:11" />
- 48 <ItemLink id="tectech:gt.blockcasingsBA0:10"/><ItemImage id="tectech:gt.blockcasingsBA0:10"/>
- 40 <ItemLink id="gregtech:gt.blockframes:583" /> <ItemImage id="gregtech:gt.blockframes:583" />
- 28 <ItemLink id="gregtech:gt.blockmetal9:6"/><ItemImage id="gregtech:gt.blockmetal9:6"/>
- 28 <ItemLink id="gregtech:gt.blockmetal9:7"/><ItemImage id="gregtech:gt.blockmetal9:7"/>
- 16 <ItemLink id="gregtech:gt.blockframes:139"/><ItemImage id="gregtech:gt.blockframes:139"/>
- 8 <ItemLink id="gregtech:gt.blockframes:585"/><ItemImage id="gregtech:gt.blockframes:585"/>
- 8 <ItemLink id="gregtech:gt.blockframes:586"/><ItemImage id="gregtech:gt.blockframes:586"/>
- 4 <ItemLink id="gregtech:gt.foundrycasings:4"/><ItemImage id="gregtech:gt.foundrycasings:4"/>
- 4 <ItemLink id="gregtech:gt.blockmetal9:13"/><ItemImage id="gregtech:gt.blockmetal9:13"/>

## Combinações
Há quatro combinações únicas de módulos que fornecem bônus adicionais à Exo-Fundição. Todas elas foram descritas nas subseções de módulos acima, mas estão resumidas aqui para referência. Esses bônus são aplicados apenas uma vez, mesmo que haja dois de cada módulo. Por exemplo, ter dois ECB e dois SC NÃO dobra o bônus de Produção Ótima. 

- Produção Ótima (Optimum Production): Bacia de Fundição Superdensa + Fundição Otimizada - +6 Paralelos por Nível de Voltagem, +75% de Velocidade
- Eficiência Harmônica (Harmonic Efficiency): Estabilizador Proto-Volt + Overclocker Senciente - -50% de EU/t, +0,1 de Fator de Overclock
- Núcleo Superestável (Superstable Core): Reforço Heliocast + Reforço Heliocast - Varia com a quantidade de HR (Veja a seção dedicada)
- Potencial Realizado (Realized Potential): Colapsador Universal + Hiper-Resfriador - Desbloqueia Refrigerante de Eternidade, x2 EU/t, x2 Velocidade

## Configurações Ideais
Existem muitas combinações possíveis de módulos e não é totalmente óbvio quais são as mais eficazes. Para ajudar a decidir entre todas elas, as tabelas a seguir comparam algumas que se destacam acima das demais em diferentes estágios do jogo. O espaço de escotilhas assume apenas uma escotilha de energia e a vazão relativa é calculada com a equação a seguir, onde N é o número de níveis de voltagem acima da receita.
<Latex formula="\text{Throughput} = \text{Parallels} \times \text{Speed} \times (\text{OC Factor})^N \times 2^{\text{Bonus OC}}" />

Pelo menos um módulo HR é necessário para executar receitas de UIV+, mas as configurações mais ideais nem sempre possuem isso. Portanto, recomenda-se ter pelo menos duas Exo-Fundações e dividir as receitas com base no nível de voltagem. 

Para configurações ideais específicas em cada nível de voltagem, confira as seções inferiores da [Página da Wiki!](https://wiki.gtnewhorizons.com/wiki/Exo-Foundry)