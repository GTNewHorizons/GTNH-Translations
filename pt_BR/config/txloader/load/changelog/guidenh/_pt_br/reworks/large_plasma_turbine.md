---
item_ids:
- gregtech:gt.blockmachines:15528
navigation:
  title: Turbina de Plasma Grande
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15528
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Turbina de Plasma Grande

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15528"/>
</GameScene>
A <Color id="GREEN">Turbina de Plasma Grande (LPT)</Color> é um multibloco de nível LuV para gerar energia a partir de plasma. A <Color id="GREEN">LPT</Color> é uma melhoria direta dos geradores de plasma de bloco único porque gera até 4A de energia com uma eficiência muito maior. No entanto, uma turbina deve ser colocada dentro do controlador para que a máquina funcione, a taxa de entrada de plasma deve ser cuidadosamente regulada e ela deve funcionar por pelo menos 50 segundos para aquecer completamente. As turbinas vêm em quatro tamanhos diferentes e muitos materiais diferentes, cada um com seu próprio bônus de eficiência e taxa de fluxo ideal (L/s). A energia é extraída de uma escotilha dínamo de 4A na parte traseira da estrutura enquanto o plasma se condensa em líquido. Quebrar a escotilha dínamo enquanto a máquina estiver funcionando faz com que ela exploda. Economize combustível alternando automaticamente a <Color id="GREEN">LPT</Color> com um latch RS conectado a um Supercapacitor Lapotrônico <ItemImage id="gregtech:gt.blockmachines:13106"/>.

A <Color id="GREEN">LPT</Color> é substituída pela Turbina de Plasma Turbo XL <ItemImage id="gregtech:gt.blockmachines:15523"/>, que consome tanto plasma e produz tanta energia quanto 16 <Color id="GREEN">LPTs</Color>, mas exige apenas 12 turbinas. Ela também suporta escotilhas de energia multi-ampere e a laser para geração pesada de energia. 

[Planejador de Energia do GTNH](https://docs.google.com/spreadsheets/d/1KDitUw4xMIhlRBaEzPe62n_0hlhH37H9E1voBPCXKN4/edit?gid=589078529#gid=589078529)
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura em si mudou; a funcionalidade principal do multibloco continua igual à anterior

## Construção
A <Color id="GREEN">LPT</Color> não possui componentes divididos por nível. A escotilha de manutenção, a escotilha de entrada e a escotilha de saída podem substituir qualquer carcaça de turbina na metade traseira da estrutura. A escotilha dínamo é limitada à carcaça central bem na parte traseira da estrutura e não pode ser maior que 4A. NÃO há escotilha de silenciador, portanto não inclua uma. Os 9 blocos diretamente na frente do controlador são ar obrigatório. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.

Exclusivo das turbinas grandes é o alojamento de turbina <ItemImage id="gregtech:gt.blockmachines:31025"/>, que é efetivamente um barramento de entrada ULV para armazenar uma turbina extra que substitui automaticamente a que está dentro do controlador assim que ela quebra. É completamente opcional e bloqueado até UV, mas ajuda a maximizar o tempo de atividade. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15528"/><ItemImage id="gregtech:gt.blockmachines:15528"/>
- 14 <ItemLink id="gregtech:gt.blockframes:316"/><ItemImage id="gregtech:gt.blockframes:316"/>
- 8-14 <ItemLink id="gregtech:gt.blockcasings4:12"/><ItemImage id="gregtech:gt.blockcasings4:12"/>
- 12 <ItemLink id="gregtech:gt.blockcasings2:15"/><ItemImage id="gregtech:gt.blockcasings2:15"/>
- 1 Escotilha Dínamo (carcaça de turbina central traseira) <ItemImage id="gregtech:gt.blockmachines:30"/>
- 1 Escotilha de Manutenção (qualquer carcaça de turbina traseira) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0+ <ItemLink id="gregtech:gt.blockmachines:31025"/><ItemImage id="gregtech:gt.blockmachines:31025"/>
- 0+ Escotilha de Entrada (qualquer carcaça de turbina traseira) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Escotilha de Saída (qualquer carcaça de turbina traseira) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">LPTs</Color> podem compartilhar cada um de seus lados para economizar espaço, carcaças e escotilhas. No entanto, NÃO compartilhe a escotilha de entrada porque o combustível não é dividido igualmente entre as <Color id="GREEN">LPTs</Color> — uma consome tudo e a outra não recebe nada. A restrição nos locais das escotilhas já torna isso difícil de fazer de qualquer maneira. 

## Uso
A <Color id="GREEN">LPT</Color> possui dois modos de operação, listados abaixo, mas veja o planejador vinculado no topo para as diferenças quantificáveis entre eles. O primeiro é melhor no início e meio de jogo, quando a produção de plasma é baixa, e o segundo é melhor no final de jogo, quando a saída de energia é mais importante do que a eficiência. Alterne os modos usando uma chave de fenda no controlador.

- Modo de Encaixe Justo (Tight Fitting) - Alta eficiência, Baixa taxa de fluxo ideal (energia).
- Modo de Encaixe Folgado (Loose Fitting) - Baixa eficiência, Alta taxa de fluxo ideal (energia).

A velocidade da <Color id="GREEN">LPT</Color> aumenta linearmente até 100% enquanto ativa e diminui de volta para 0% enquanto inativa. A velocidade é diretamente proporcional à saída de energia da máquina e leva 50 segundos para atingir seu valor máximo, independentemente do tamanho/material da turbina. A velocidade decai extremamente rápido quando a <Color id="GREEN">LPT</Color> é desativada, a turbina é removida, a estrutura é quebrada ou o combustível acaba. Veja a velocidade atual da turbina usando um Scanner Portátil no controlador ou observando o valor de "eficiência" no WAILA. 

## Taxa de Fluxo Ideal
A taxa (L/s) na qual o plasma entra na <Color id="GREEN">LPT</Color> é extremamente importante. Plasma de menos e apenas uma fração da energia potencial é gerada; plasma demais e uma quantidade tremenda de combustível é desperdiçada. Idealmente, o plasma entra na <Color id="GREEN">LPT</Color> na taxa de fluxo ideal da turbina, que muda significativamente com o tamanho/material e o modo de operação da máquina. Embora visível no NEI, a taxa de fluxo ideal ($$\dot{m}^*$$) em L/s é calculada com as seguintes equações, onde $$k$$ é um multiplicador associado a cada material, size é uma constante entre 1=pequena e 4=enorme e $$\eta_0$$ é a eficiência base da turbina.

<Latex formula="\dot{m}^* \text{Tight} = k \times \text{size} \times 1,000 \div EU/L">
  Onde:
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
- $$k$$: Multiplicador do Material
</Latex>
<Latex formula="\dot{m}^* \text{Loose} = k \times \text{size} \times 2,000 \div EU/L \times 1.03^{20(\eta_0 - 0.8)}">
  Onde:
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
- $$k$$: Multiplicador do Material
- $$\eta_0$$: Eficiência Base
</Latex>

A maneira mais rápida e fácil de calcular a taxa de fluxo ideal no modo de encaixe justo é dividir o EU/t ideal do plasma (visível no NEI) pela densidade do plasma e, em seguida, multiplicar o resultado por 40/3. Alguns plasmas têm densidades ligeiramente menores e, portanto, taxas de fluxo ideais mais altas — especialmente se a <Color id="GREEN">LPT</Color> estiver no modo folgado. O jogador pode precisar aprimorar seu regulador de fluido ou adicionar uma segunda escotilha de entrada para atender à demanda aumentada. Eventualmente, torna-se necessário mudar para túneis P2P de fluido do AE2, que efetivamente não têm limite de transferência e não se importam com temperatura ou capacidade térmica. 

## Energia e Transbordamento
A energia gerada pela <Color id="GREEN">LPT</Color> depende da taxa de fluxo atual ($$\dot{m}$$), da taxa de fluxo ideal ($$\dot{m}^*$$) e da eficiência da turbina ($$\eta$$). Exceder a taxa de fluxo ideal gera energia adicional com retornos decrescentes com base no nível de transbordamento ($$T$$) da turbina. Existem apenas três níveis de transbordamento no total e eles dependem estritamente do material da turbina. Um nível de transbordamento mais alto também aumenta a taxa máxima de fluxo ($$\dot{m}_{max}$$). Veja o transbordamento de uma turbina através do NEI e a saída de energia atual da máquina através do WAILA.

A energia é extraída de uma escotilha dínamo de 4A na parte traseira da estrutura. Não quebre a escotilha dínamo enquanto a máquina estiver funcionando, caso contrário a <Color id="GREEN">LPT</Color> explodirá. Exceder o EU/t máximo ou o EU total no buffer do dínamo é perfeitamente seguro; a <Color id="GREEN">LPT</Color> não explodirá se um buffer de bateria ou Supercapacitor Lapotrônico (LSC) conectado estiver cheio e não houver para onde o EU ir. Qualquer EU adicional é simplesmente anulado. É altamente recomendável alternar automaticamente a <Color id="GREEN">LPT</Color> com um latch RS de redstone para evitar desperdício de combustível.

<Latex formula="\text{EU/t} (\leq \dot{m}^*) = \dot{m} \times \Biggl( 1 - \frac{|\dot{m} - \dot{m}^*|}{\dot{m}^*} \Biggr) \times EU/L \times \eta \div 20">
- $$\dot{m}$$: Taxa de Fluxo Atual
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
- $$\eta$$: Eficiência
</Latex>
<Latex formula="\text{EU/t} (> \dot{m}^*) = \dot{m} \times \Biggl( 1 - \frac{|\dot{m} - \dot{m}^*|}{\dot{m}^* \times (3T+1)} \Biggr) \times EU/L \times \eta \div 20">
- $$\dot{m}$$: Taxa de Fluxo Atual
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
- $$\eta$$: Eficiência
- $$T$$: Nível de Transbordamento
</Latex>

<Latex formula="\dot{m}_{max} = \lfloor \dot{m}^* \rfloor \times (1.5T + 1)">
- $$\dot{m}$$: Taxa de Fluxo Atual
- $$\dot{m}_{max}$$: Taxa de Fluxo Máxima
- $$T$$ Nível de Transbordamento
</Latex>

# Turbinas
Uma turbina deve ser colocada dentro da interface do controlador para que a máquina funcione. As turbinas vêm em quatro tamanhos diferentes e muitos materiais diferentes, cada um com seu próprio bônus de eficiência e taxa de fluxo ideal. Há permutações diferentes demais para listar todas aqui, mas o planejador vinculado no topo tem todas as informações relevantes e até uma calculadora para determinar a saída de energia e a vida útil de qualquer turbina com qualquer combustível.

- Turbinas pequenas são fabricadas com hastes longas de magnálio (disponíveis já em LV)
- Turbinas normais são fabricadas com hastes longas de titânio (disponíveis no final de HV após viajar para a Lua <ItemImage id="gtneioreplugin:blockDimensionDisplay_Mo"/>)
- Turbinas grandes são fabricadas com hastes longas de aço de tungstênio (disponíveis em IV após a linha de processamento de tungstênio)
- Turbinas enormes são fabricadas com hastes longas de amerício (disponíveis em ZPM após construir um Reator de Fusão Mk-II <ItemImage id="gregtech:gt.blockmachines:32020"/>)

## Durabilidade
As turbinas perdem durabilidade lentamente de forma proporcional à energia gerada. A durabilidade total de uma turbina depende do material e é anulada instantaneamente assim que atinge 0%. As turbinas podem ser inseridas automaticamente no controlador através do barramento de entrada, mas não podem ser extraídas automaticamente.

A seguinte equação calcula a vida útil das turbinas (em horas) a partir da saída de energia atual de uma <Color id="GREEN">LPT</Color>. Observe que o modo de encaixe folgado fornece um bônus de durabilidade de 25% para compensar a vida útil reduzida de uma saída de energia mais alta, e as turbinas duram muito mais aqui do que na Turbina a Vapor Grande. As turbinas geralmente têm vida útil de várias centenas de horas (ou mais), portanto não precisam ser substituídas com muita frequência. 

<Latex formula="\text{Lifespan } (h) = \frac{50\times \text{Durability}}{36 \times \text{min}(36 \times EU/t,(0.2 \times EU/t)^{0.6})}"/>