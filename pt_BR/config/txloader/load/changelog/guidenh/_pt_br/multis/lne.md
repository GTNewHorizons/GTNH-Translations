---
item_ids:
- gregtech:gt.blockmachines:31088
navigation:
  title: Grande Motor de Neutralização
  parent: multis.md
  icon: gregtech:gt.blockmachines:31088
categories:
- New Multiblocks
author: Skorched
date: 2026-05-25
---

# Grande Motor de Neutralização
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31088" />
</GameScene>
O <Color id="GREEN">Grande Motor de Neutralização (Large Neutralization Engine - LNE)</Color> é um multiblock gerador de ácidos de nível EV para requisitos de níveis de tensão (voltage tier) mais altos. O <Color id="GREEN">LNE</Color> é uma melhoria direta em relação aos geradores de ácido de bloco único (singleblock acid generators), pois oferece até <Color id="BLUE">500%</Color> de eficiência, pode emitir mais de 1A de energia e tem taxas configuráveis de consumo de combustível. <Color color="#55ffff">Bases</Color> podem ser usadas para melhorar a eficiência da máquina. A energia é extraída por meio de uma escotilha de dínamo (dynamo hatch) na parte traseira, e <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> são suportadas. O <Color id="GREEN">LNE</Color> tem seu próprio sistema de perigo em <Color id="RED">Resíduo Tóxico (Toxic Residue)</Color>. Se isso exceder a capacidade do controlador, o multiblock irá <Color id="RED">explodir!</Color>. Economize combustível alternando automaticamente o <Color id="GREEN">LNE</Color> com um latch RS conectado a um <ItemLink id="gregtech:gt.blockmachines:13106"/> <ItemImage id="gregtech:gt.blockmachines:13106"/>
<br clear="all"/>

## Construção:
O <Color id="GREEN">LNE</Color> possui um componente por nível (tiered). A "carcaça principal" ("main casing") usada determina o nível da máquina, o que, por sua vez, determina o Decaimento Base e a Capacidade da máquina. As escotilhas de entrada, barramentos de entrada, dínamo e escotilha sensora de resíduo tóxico (a ser explicada) podem substituir qualquer uma das carcaças "principais". Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/> <ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.
| Nível | Carcaça |
| -------------- | --------------- |
| 1 | Carcaça de Máquina Inanimada Reforçada (Strengthened Inanimate Machine Casing) <ItemImage id="gregtech:gt.blockcasings12:5"/> |
| 2 | Carcaça de Máquina Estacionária Precisa (Precise Stationary Machine Casing) <ItemImage id="gregtech:gt.blockcasings12:6"/> |
| 3 | Carcaça de Máquina Estática Definitiva (Ultimately Static Machine Casing) <ItemImage id="gregtech:gt.blockcasings12:7"/> |

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:31088"/> <ItemImage id="gregtech:gt.blockmachines:31088"/>
- 34 <ItemLink id="gregtech:gt.blockframes:473"/><ItemImage id="gregtech:gt.blockframes:473"/>
- 30-46 Carcaças "Principais" por Nível <ItemImage id="gregtech:gt.blockcasings12:5"/>
- 15 <ItemLink id="gregtech:gt.blockcasings8:1"/><ItemImage id="gregtech:gt.blockcasings8:1"/>
- 1+ Escotilha de Dínamo (qualquer carcaça por nível) <ItemImage id="gregtech:gt.blockmachines:15230"/>
- 1+ Escotilha de Entrada (qualquer carcaça por nível) <ItemImage id="gregtech:gt.blockmachines:50"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:3019"/> (qualquer carcaça por nível)<ItemImage id="gregtech:gt.blockmachines:3019"/>
- 0+ Barramento de Entrada (qualquer carcaça por nível) <ItemImage id="gregtech:gt.blockmachines:70"/>

### Compartilhamento de Paredes (Wallsharing):
Os <Color id="GREEN">LNEs</Color> podem compartilhar cada uma de suas laterais para economizar carcaças, caixas de estrutura (frame boxes) e barramentos/escotilhas.

## Uso:
O <Color id="GREEN">LNE</Color> gera energia a partir de ácidos. Uma grande variedade de ácidos está disponível, e muitos dos ácidos disponíveis tiveram seus valores de EU ajustados, então vale a pena verificar novamente alguns dos seus favoritos antigos. Além disso, algumas novas linhas de ácidos foram adicionadas, incluindo o inédito <ItemLink id="gregtech:gt.metaitem.01:2177"/><ItemImage id="gregtech:gt.metaitem.01:2177"/>.

### Reforço por Base (Base Boosting)
O <Color id="GREEN">LNE</Color> pode receber uma base no barramento de entrada para aumentar a eficiência dos seus combustíveis ácidos, conforme a tabela abaixo. Essas bases são consumidas uma por uma na ordem de entrada no barramento de entrada.
| Base | Eficiência | Taxa de Uso |
| --------------- | --------------- | --------------- |
| Hidróxido de Sódio (Sodium Hydroxide) | 150% | 60 / minuto |
| Hidróxido de Potássio (Potassium Hydroxide) | 190% | 24 / minuto |
| Hidróxido de Césio (Caesium Hydroxide) | 250% | 6 / minuto |
| Hidróxido de Frâncio (Francium Hydroxide) | 500% | 5 / minuto |

### Reforço de Decaimento (Decay Boosting)
O <Color id="GREEN">LNE</Color> pode aceitar <Color id="RED">Braços Robóticos (Robot Arms)</Color> no barramento de entrada para aumentar o Reforço de Decaimento. O reforço de decaimento é calculado como $$1.2^{\text{Nível do Braço}}$$ se for <Color id="GREEN">IV</Color> ou inferior, ou $$1.4^{\text{Nível do Braço}}$$ se for <Color color="#ff55ff">LuV</Color> ou superior. Insira vários braços robóticos até um máximo de 16 para multiplicar esse Reforço de Decaimento por $$\sqrt{\text{Contagem de Braços}}$$. A cada minuto, o <Color id="GREEN">LNE</Color> tem uma chance de apagar (void) __um__ braço robótico, calculada por
<Latex formula="\text{Chance de Apagar} = \frac{\text{Contagem de Braços}}{45 \times (1+\text{Nível do Braço})}"/>

### Resíduo Tóxico
O <Color id="GREEN">LNE</Color> produz <Color id="RED">Resíduo Tóxico (Toxic Residue)</Color> a partir da queima de ácidos. Se a quantidade de resíduo exceder a capacidade da máquina, a máquina irá explodir. A cada tick, o resíduo tóxico irá aumentar __e__ diminuir de acordo com as equações a seguir:
<Latex formula="\text{+Resíduo}=\text{Taxa de Resíduo} \times \text{Consumo de Combustível(L)} \times \text{Aleatório}(0.5:15)">
- <Latex formula="\text{Taxa de Resíduo} = 0.05 \times \text{Valor Base do Combustível (EU/L)}^{0.8}"/>
</Latex>
<Latex formula="\text{-Resíduo}=\text{Decaimento Base} \times \text{Reforço de Decaimento} \times (\text{Resíduo Tóxico})^{0.08}"/>
O resíduo decairá 10 vezes mais devagar quando o <Color id="GREEN">LNE</Color> estiver desativado e, portanto, as equações não devem ser tomadas isoladamente em todos os momentos.

## Escotilha Sensora de Resíduo Tóxico <ItemImage id="gregtech:gt.blockmachines:3019"/>
A <Color id="GREEN">Escotilha Sensora de Resíduo Tóxico (Toxic Residue Sensor Hatch)</Color> pode substituir qualquer carcaça por nível e permite uma automação mais fácil do gerador especificamente em relação ao sistema de perigo. Ela lê o <Color id="RED">Resíduo Tóxico</Color> do gerador e possui uma interface gráfica (GUI) para permitir a configuração de parâmetros que possibilitam entradas de redstone com base em determinados limites.