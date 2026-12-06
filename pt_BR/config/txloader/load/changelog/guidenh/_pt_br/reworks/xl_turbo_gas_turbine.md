---
item_ids:
- gregtech:gt.blockmachines:15522
navigation:
  title: Turbina a Gás Turbo XL
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15522
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Turbina a Gás Turbo XL

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15522"/>
</GameScene>
A <Color id="GREEN">Turbina a Gás Turbo XL (XLGT)</Color> é um multibloco de nível LuV para gerar imensa energia a partir de gás. A <Color id="GREEN">XLGT</Color> é uma melhoria direta da Turbina a Gás Grande porque tem 16x a vazão com apenas 12 turbinas, suporta escotilhas dínamo multi-ampere e a laser e não explode se a escotilha dínamo for quebrada enquanto a máquina estiver funcionando. No entanto, as turbinas devem ser idênticas para a máquina funcionar, há penalidades mais severas por exceder a taxa de fluxo ideal, o benzeno está na lista negra e a máquina deve funcionar por pelo menos 50 segundos para aquecer completamente. Economize combustível alternando automaticamente a <Color id="GREEN">XLGT</Color> com um latch RS conectado a um Supercapacitor Lapotrônico <ItemImage id="gregtech:gt.blockmachines:13106"/>. 

[Planejador de Energia do GTNH](https://docs.google.com/spreadsheets/d/1KDitUw4xMIhlRBaEzPe62n_0hlhH37H9E1voBPCXKN4/edit?gid=589078529#gid=589078529)
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura deste multibloco mudou; as mecânicas permanecem as mesmas

## Construção
A <Color id="GREEN">XLGT</Color> não possui componentes divididos por nível. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. As bobinas solenoides devem ser especificamente de nível MV e também não têm efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça de turbina em qualquer lugar da estrutura. <Color id="GREEN">Escotilhas Dínamo Multi-Ampere e a Laser</Color> são suportadas para geração pesada de energia, e pode haver várias. Insira turbinas através de um barramento de entrada ou pela interface do controlador. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15522"/><ItemImage id="gregtech:gt.blockmachines:15522"/>
- 340-345 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.1:3"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.1:3"/>
- 104 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 80 <ItemLink id="gregtech:gt.blockframes:306"/><ItemImage id="gregtech:gt.blockframes:306"/>
- 76 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 20 <ItemLink id="gregtech:gt.blockcasings.cyclotron_coils"/><ItemImage id="gregtech:gt.blockcasings.cyclotron_coils"/>
- 16 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.1"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.1"/>
- 7 <ItemLink id="gregtech:gt.blockcasings2:3"/><ItemImage id="gregtech:gt.blockcasings2:3"/>
- 1+ Escotilha Dínamo (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:30"/>
- 1 Escotilha de Manutenção (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:90" />
- 4 Escotilha de Silenciador (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:91" />
- 1+ Barramento de Entrada (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:70" />
- 1+ Escotilha de Entrada (qualquer carcaça de turbina) <ItemImage id="gregtech:gt.blockmachines:50" />

### Compartilhamento de Paredes
As <Color id="GREEN">XLGTs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura, vidro e barramentos/escotilhas. No entanto, NÃO compartilhe a escotilha de entrada porque o combustível não é dividido igualmente entre as <Color id="GREEN">XLGTs</Color> — uma consome tudo e a outra não recebe nada. 

## Uso
A taxa (L/t) na qual o gás entra na <Color id="GREEN">XLGT</Color> é extremamente importante. Pouco gás e apenas uma fração da energia potencial é gerada; gás demais e uma quantidade tremenda de combustível é desperdiçada. Idealmente, o gás entra na <Color id="GREEN">XLGT</Color> na taxa de fluxo ideal da turbina, que muda significativamente com o tamanho/material e o modo de operação da máquina. Embora visível no NEI, a taxa de fluxo ideal ($$\dot{m}^*$$) em L/t é calculada com as seguintes equações, onde $$k$$ é um multiplicador associado a cada material, tamanho é uma constante entre 1=pequena e 4=enorme, e $$\eta_0$$ é a eficiência base da turbina. Observe que estes valores são exatamente 16x as taxas de fluxo ideais da Turbina a Gás Grande.

<Latex formula="\dot{m}^* (\text{Tight}) = k \times \text{size} \times 800 \div EU/L">
  Onde:
- $$\dot{m}^*$$: Taxa de Combustível Ideal
- $$k$$: Multiplicador de Material
- tamanho: Constante baseada no tamanho da turbina (1=pequena, 4=enorme)
</Latex>
<Latex formula="\dot{m}^* (\text{Loose}) = k \times \text{size} \times 1,600 \div EU/L \times 1.05^{20(\eta_0 - 0.8)}">
  Onde:
- $$\dot{m}^*$$: Taxa de Combustível Ideal
- $$k$$: Multiplicador de Material
- tamanho: Constante baseada no tamanho da turbina (1=pequena, 4=enorme)
- $$\eta_0$$: Eficiência Base
</Latex>

A maneira mais rápida e fácil de calcular a taxa de fluxo ideal no modo de encaixe apertado é dividir o EU/t ideal do gás (visível no NEI) pela densidade do gás, listada abaixo na tabela a seguir, e então multiplicar o resultado por 16. Alguns têm densidades muito baixas e, portanto, taxas de fluxo ideais muito altas — especialmente se a <Color id="GREEN">XLGT</Color> estiver no modo folgado. O jogador pode precisar aprimorar seu regulador de fluido ou adicionar uma segunda escotilha de entrada para atender à demanda aumentada. Eventualmente, torna-se necessário mudar para túneis P2P de fluido do AE2, que efetivamente não têm limite de transferência nem consideração por temperatura ou capacidade térmica. 

> [!IMPORTANT]
> O benzeno está na lista negra da <Color id="GREEN">XLGT</Color>

## Energia
A energia gerada pela <Color id="GREEN">XLGT</Color> depende da taxa de fluxo atual ($$\dot{m}$$), da taxa de fluxo ideal ($$\dot{m}^*$$) e da eficiência das turbinas ($$\eta$$). Exceder a taxa de fluxo ideal não é apenas menos eficiente, mas também reduz a quantidade total de energia gerada. O nível de transbordamento não tem efeito na operação da máquina. Veja a saída de energia atual da máquina através do WAILA enquanto olha para o controlador, ou com um painel de informações industrial.

A energia é extraída de uma escotilha dínamo a laser ou multi-ampere em qualquer lugar da estrutura. Exceder o EU/t máximo ou o EU total no buffer do dínamo é perfeitamente seguro; a <Color id="GREEN">XLGT</Color> não explodirá se um buffer de bateria conectado ou Supercapacitor Lapotrônico (LSC) estiver cheio e não houver para onde o EU ir. Qualquer EU adicional é simplesmente anulado. É altamente recomendável alternar automaticamente a <Color id="GREEN">XLGT</Color> com um latch RS de redstone para evitar desperdício de combustível.

<Latex formula="EU/t = \dot{m} \times \Biggl( 1 - \frac{| \dot{m} - \dot{m}^* |}{\dot{m}^*} \Biggr) \times EU/L \times \eta">
  Onde:
- $$\dot{m}$$: Taxa de Fluxo Atual
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
- $$\eta$$: Eficiência da Turbina
</Latex>

<Latex formula="\dot{m}_{max} = \lfloor \dot{m}^* \rfloor \times 1.25">
  Onde:
- $$\dot{m}_{max}$$: Taxa de Fluxo Máxima
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
</Latex>

# Turbinas
As 12 turbinas devem ser exatamente iguais para a máquina funcionar. As turbinas vêm em quatro tamanhos diferentes e muitos materiais diferentes, cada um com seu próprio bônus de eficiência e taxa de fluxo ideal. Há muitas permutações diferentes para listar todas aqui, mas o planejador vinculado no topo tem todas as informações relevantes e até uma calculadora para determinar a saída de energia e a vida útil de qualquer turbina com qualquer combustível.

- Turbinas pequenas são fabricadas com hastes longas de magnálio (disponíveis já em LV)
- Turbinas normais são fabricadas com hastes longas de titânio (disponíveis no final de HV após viajar para a Lua <ItemImage id="gtneioreplugin:blockDimensionDisplay_Mo"/>)
- Turbinas grandes são fabricadas com hastes longas de aço de tungstênio (disponíveis em IV após a linha de processamento de tungstênio)
- Turbinas enormes são fabricadas com hastes longas de amerício (disponíveis em ZPM após construir um Reator de Fusão Mk-II <ItemImage id="gregtech:gt.blockmachines:32020"/>)

## Durabilidade
As turbinas perdem durabilidade lentamente de forma proporcional à energia gerada. A durabilidade total de uma turbina depende do material e é anulada instantaneamente assim que atinge 0%. As turbinas podem ser inseridas automaticamente no controlador através do barramento de entrada, mas não podem ser extraídas automaticamente.

A seguinte equação calcula a vida útil das turbinas (em horas) a partir da saída de energia atual de uma <Color id="GREEN">XLGT</Color>. Observe que o modo de encaixe folgado fornece um aumento de 25% na durabilidade para compensar a vida útil reduzida de uma maior saída de energia, e as turbinas duram muito mais aqui do que na Turbina a Vapor Grande. As turbinas geralmente têm vida útil de várias centenas de horas (ou mais), portanto não precisam ser substituídas com muita frequência. 

<Latex formula="\text{Lifespan } (h) = \frac{50\times \text{Durability}}{36 \times \text{min}(0.04 \times EU/t,(0.2 \times EU/t)^{0.6})}"/>

- Multiplique o resultado da vida útil por 1,25 no modo de encaixe folgado.