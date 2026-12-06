---
item_ids:
- gregtech:gt.blockmachines:15519
navigation:
  title: Turbina a Vapor Turbo XL
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15519
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Turbina a Vapor Turbo XL

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15519"/>
</GameScene>
A <Color id="GREEN">Turbina a Vapor Turbo XL (XLST)</Color> é um multibloco de nível EV para gerar imensa energia a partir de vapor. A <Color id="GREEN">XLST</Color> é uma melhoria direta da Turbina a Vapor Grande <ItemImage id="gregtech:gt.blockmachines:15524"/> porque tem <Color id="RED">16x</Color> a vazão com apenas 12 turbinas, suporta <Color id="GREEN">Escotilhas Dínamo Multi-Ampere e a Laser</Color>, processa tanto vapor comum quanto denso e não explode se a escotilha dínamo for quebrada enquanto a máquina estiver funcionando. No entanto, as turbinas devem ser idênticas para a máquina funcionar, há penalidades mais severas por exceder a taxa de fluxo ideal e a máquina deve funcionar por pelo menos 50 segundos para aquecer completamente. Economize combustível alternando automaticamente a <Color id="GREEN">XLST</Color> com um latch RS conectado a um Supercapacitor Lapotrônico <ItemImage id="gregtech:gt.blockmachines:13106"/>.

As variantes de vapor denso vêm exclusivamente do uso de plasma no Trocador de Calor Extremo <ItemImage id="gregtech:gt.blockmachines:32017"/> e têm 1.000x a densidade de combustível das variantes de vapor comum. Isso significa que elas geram a mesma quantidade de energia com apenas 1/1000 da taxa de fluxo ideal. 

[Planejador de Energia do GTNH](https://docs.google.com/spreadsheets/d/1FTFdfmY_UWbTbFOyNzARKeI90pbHvPBH6M3JHJmaC-E/edit?gid=589078529#gid=589078529)
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura deste multibloco mudou; as mecânicas permanecem as mesmas

## Construção

A <Color id="GREEN">XLST</Color> não possui componentes divididos por nível. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. As bobinas solenoides devem ser especificamente de nível MV e também não têm efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça de turbina em qualquer lugar da estrutura. <Color id="GREEN">Escotilhas Dínamo Multi-Ampere e a Laser</Color> são suportadas para geração pesada de energia, e pode haver várias. Não há escotilha de silenciador, portanto não inclua uma. Insira turbinas através de um barramento de entrada ou pela interface do controlador. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

### Requer:
- 1 Controlador de Turbina a Vapor Turbo XL (Depende do tipo)<ItemImage id="gregtech:gt.blockmachines:15519"/>
- 372-439 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.1:1"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.1:1"/>
- 100 Carcaça de Tubulação (depende do tipo) <ItemImage id="gregtech:gt.blockcasings2:13"/>
- 36 Vidro por Nível (qualquer)
- 34 Caixa de Estrutura (depende do tipo) <ItemImage id="gregtech:gt.blockframes:305"/>
- 20 <ItemLink id="gregtech:gt.blockcasings.cyclotron_coils"/><ItemImage id="gregtech:gt.blockcasings.cyclotron_coils"/>
- 16 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.1"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.1"/>
- 1 Escotilha Dínamo (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:30"/>
- 1 Escotilha de Manutenção (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1+ Barramento de Entrada (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:70" />
- 1+ Escotilha de Entrada (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:50" />
- 1+ Escotilha de Saída (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">XLSTs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. No entanto, NÃO compartilhe a escotilha de entrada porque o combustível não é dividido igualmente entre as <Color id="GREEN">XLSTs</Color> — uma consome tudo e a outra não recebe nada. 

## Uso
A <Color id="GREEN">XLST</Color> possui dois modos de operação, listados abaixo, mas consulte o planejador vinculado no topo para ver as diferenças quantificáveis entre eles. O primeiro é melhor no início e meio de jogo, quando a produção de vapor é baixa, e o segundo é melhor no final de jogo, quando a saída de energia é mais importante que a eficiência. Alterne os modos usando uma chave de fenda no controlador.

- Modo de Encaixe Apertado - Alta eficiência, Baixa taxa de fluxo ideal (energia).
- Modo de Encaixe Folgado - Baixa eficiência, Alta taxa de fluxo ideal (energia).

A velocidade da <Color id="GREEN">XLST</Color> aumenta linearmente até 100% enquanto ativa e diminui de volta para 0% enquanto inativa. A velocidade é diretamente proporcional à saída de energia da máquina e leva 50 segundos para atingir seu valor máximo, independentemente do tamanho/material da turbina. A velocidade decai extremamente rápido quando a <Color id="GREEN">XLST</Color> é desativada, a turbina é removida, a estrutura é quebrada ou o combustível acaba. Veja a velocidade atual da turbina usando um Scanner Portátil <ItemImage id="gregtech:gt.metaitem.01:32762"/> no controlador ou observando o valor de "efficiency" no WAILA. 

## Taxa de Fluxo Ideal
A taxa (L/t) na qual o vapor entra na <Color id="GREEN">XLST</Color> é extremamente importante. Pouco vapor e apenas uma fração da energia potencial é gerada; vapor demais e uma quantidade tremenda de combustível é desperdiçada. Idealmente, o vapor entra na <Color id="GREEN">XLST</Color> na taxa de fluxo ideal da turbina, que muda significativamente com o tamanho/material e o modo de operação da máquina. Embora visível no NEI, a taxa de fluxo ideal ($$\dot{m}^*$$) em L/t é calculada com as seguintes equações, onde $$k$$ é um multiplicador associado a cada material, tamanho é uma constante entre 1=pequena e 4=enorme, e $$\eta_0$$ é a eficiência base da turbina. Observe que estes valores são exatamente 16x as taxas de fluxo ideais da Turbina a Vapor Grande e a taxa é dividida por 1.000 se o vapor for denso.

<Latex formula="\dot{m}^* (\text{Tight}) = k \times \text{size} \times 800">
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
- $$k$$: Multiplicador de Material
- $$\text{size}$$: Constante no intervalo (1:4) baseada no tamanho da turbina
</Latex>
<Latex formula="\dot{m}^* (\text{Loose}) = k \times \text{size} \times 2,400 \times 1.1^{20(\eta_0 - 0.8)}">
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
- $$k$$: Multiplicador de Material
- $$\text{size}$$: Constante no intervalo (1:4) baseada no tamanho da turbina
- $$\eta_0$$: Eficiência Base da Turbina
</Latex>

As taxas de fluxo ideais de algumas turbinas são incrivelmente altas porque o vapor tem uma densidade de combustível muito baixa de 0,5 EU/L, especialmente se a <Color id="GREEN">XLST</Color> estiver no modo folgado. Se não estiver usando vapor denso, é praticamente obrigatório usar túneis P2P de fluido do AE2, que efetivamente não têm limite de transferência nem preocupação com temperatura ou capacidade térmica.
| Combustível   | EU/L    |
|--------------- | --------------- |
| Vapor   | 0,5   |
| Vapor Superaquecido (SH)   | 1,0   |
| Vapor Supercrítico (SC)   | 1,0   |
| Vapor Denso   | 500   |
| Vapor Superaquecido (SH) Denso | 1.000 |
| Vapor Supercrítico (SC) Denso | 1.000 |

## Energia
A energia gerada pela <Color id="GREEN">XLST</Color> depende da taxa de fluxo atual ($$\dot{m}$$), da taxa de fluxo ideal ($$\dot{m}^*$$) e da eficiência das turbinas ($$\eta$$). Exceder a taxa de fluxo ideal não é apenas menos eficiente, mas também reduz a quantidade total de energia gerada. O nível de transbordamento não tem efeito na operação da máquina. Veja a saída de energia atual da máquina através do WAILA enquanto olha para o controlador, ou com um painel de informações industrial.

A energia é extraída de uma escotilha dínamo a laser ou multi-ampere em qualquer lugar da estrutura. Exceder o EU/t máximo ou o EU total no buffer do dínamo é perfeitamente seguro; a <Color id="GREEN">XLST</Color> não explodirá se um buffer de bateria conectado ou Supercapacitor Lapotrônico (LSC) estiver cheio e não houver para onde o EU ir. Qualquer EU adicional é simplesmente anulado. É altamente recomendável alternar automaticamente a <Color id="GREEN">XLST</Color> com um latch RS de redstone para evitar desperdício de combustível.

# Turbinas
As 12 turbinas devem ser exatamente iguais para a máquina funcionar. As turbinas vêm em quatro tamanhos diferentes e muitos materiais diferentes, cada um com seu próprio bônus de eficiência e taxa de fluxo ideal. Há muitas permutações diferentes para listar todas aqui, mas o planejador vinculado no topo tem todas as informações relevantes e até uma calculadora para determinar a saída de energia e a vida útil de qualquer turbina com qualquer combustível.

- Turbinas pequenas são fabricadas com hastes longas de magnálio (disponíveis já em LV)
- Turbinas normais são fabricadas com hastes longas de titânio (disponíveis no final de HV após viajar para a Lua <ItemImage id="gtneioreplugin:blockDimensionDisplay_Mo"/>)
- Turbinas grandes são fabricadas com hastes longas de aço de tungstênio (disponíveis em IV após a linha de processamento de tungstênio)
- Turbinas enormes são fabricadas com hastes longas de amerício (disponíveis em ZPM após construir um Reator de Fusão Mk-II <ItemImage id="gregtech:gt.blockmachines:32020"/>)

## Durabilidade
As turbinas perdem durabilidade lentamente de forma proporcional à energia gerada. A durabilidade total de uma turbina depende do material e é anulada instantaneamente assim que atinge 0%. As turbinas podem ser inseridas automaticamente no controlador através do barramento de entrada, mas não podem ser extraídas automaticamente.

A seguinte equação calcula a vida útil das turbinas (em horas) a partir da saída de energia atual de uma <Color id="GREEN">XLST</Color>. Observe que o modo de encaixe folgado fornece um aumento de 25% na durabilidade para compensar a vida útil reduzida de uma maior saída de energia, e as turbinas duram muito mais aqui do que na Turbina a Vapor Grande. As turbinas geralmente têm vida útil de várias centenas de horas (ou mais), portanto não precisam ser substituídas com muita frequência. 

<Latex formula="\text{Lifespan } (h) = \frac{50\times \text{Durability}}{36 \times \text{min}(0.04 \times EU/t,(0.2 \times EU/t)^{0.6})}"/>

- Multiplique o resultado da vida útil por 1,25 no modo de encaixe folgado.