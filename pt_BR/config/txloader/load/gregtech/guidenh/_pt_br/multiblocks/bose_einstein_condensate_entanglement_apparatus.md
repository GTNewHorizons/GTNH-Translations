---
item_ids:
- gregtech:gt.blockmachines:15754
bindings:
- {type: "betterquesting", id: "So7OhYd8SVO3_Jl370cogA=="}
navigation:
  title: Bose-Einstein Condensate Entanglement Apparatus
  parent: ./bose_einstein_condensate_line.md
  icon: gregtech:gt.blockmachines:15754
  position: -11001
---
# Bose-Einstein Condensate Entanglement Apparatus
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15754" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15754" showIcon="left" /> é um multibloco de Nível UIV para converter fluidos em condensado emaranhado na [Linha BEC](./bose_einstein_condensate_line.md) — semelhante a uma escotilha de entrada (input hatch).

O Entanglement Apparatus não faz overclock, mas possui paralelos ilimitados para processar o máximo possível com base na quantidade de energia fornecida.  
Escotilhas de energia multi-amp e a laser são suportadas para alta vazão, e o Entanglement Apparatus pode até emaranhar diferentes fluidos simultaneamente, mas o tempo de processamento será sempre a duração máxima das receitas ativas.  
A cota de EU nas receitas é simplesmente o EU/t exigido para cada paralelo adicional, mas o EU/t realmente consumido por paralelo é apenas 5% desse valor.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UIV |
| Tamanho da Estrutura (CxLxA) | 34x19x19 |
| Energia | Qualquer escotilha permitida, incluindo Escotilhas Multi-Amp e a Laser |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:15754" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:3" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:2" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:4" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:1" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockglass1:9" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:5" handlerBlacklist="gt.recipe.researchStation" />

### Estrutura

O Entanglement Apparatus não possui componentes escalonados por nível.

O Entanglement Apparatus pode ser girado ou espelhado.

Escotilhas de energia multi-amp e a laser são suportadas para alta vazão.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15754" showIcon="left" /> | 1, Centro frontal, 10ª camada |
| <ItemLink id="gregtech:gt.blockcasings.bec:3" showIcon="left" /> | 236 |
| <ItemLink id="gregtech:gt.blockcasings.bec:2" showIcon="left" /> | 232 |
| <ItemLink id="gregtech:gt.blockcasings.bec" showIcon="left" /> | 216 |
| <ItemLink id="gregtech:gt.blockcasings.bec:4" showIcon="left" /> | 184 |
| <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> | 136-158 |
| <ItemLink id="gregtech:gt.blockglass1:9" showIcon="left" /> | 148 |
| <ItemLink id="gregtech:gt.blockcasings.bec:5" showIcon="left" /> | 101 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Pode usar Regular, Multi-Amp, Laser</Tooltip> | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> ao redor do controlador |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilha de Entrada | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> ao redor do controlador |
| <ItemLink id="gregtech:gt.blockmachines:15476" showIcon="left" /> | 1, Centro traseiro |

### Compartilhamento de Paredes (Wallsharing)

O Entanglement Apparatus pode compartilhar paredes em cada um de seus lados para economizar poucos blocos, mas como o Entanglement Apparatus pode escalar seu processamento indefinidamente com paralelos ilimitados e a capacidade de executar múltiplas receitas de uma vez, geralmente não se constrói mais de um.

## Uso

O Entanglement Apparatus ou BEC Generator é a primeira etapa na [Linha BEC](./bose_einstein_condensate_line.md) e converte fluidos em condensado emaranhado ao custo de energia. O Entanglement Apparatus não faz overclock, mas possui paralelos ilimitados para processar o máximo possível com base na quantidade de energia fornecida.

Insira o fluido por meio de uma escotilha de entrada na frente da estrutura.  
O Entanglement Apparatus pode emaranhar diferentes fluidos simultaneamente, mas o tempo de processamento será sempre a duração máxima das receitas ativas.  
Por exemplo, se neutronium fundido (20 ticks) e spacetime fundido (60 ticks) estiverem presentes e houver energia suficiente para suportar ambos, o tempo de processamento será de 60 ticks, pois esse é o máximo entre os dois. Se não houver energia suficiente para suportar ambos, a prioridade seguirá a ordem padrão de multiblocos com escotilhas coloridas, localização etc.

O condensado emaranhado é enviado para fora pelo <ItemLink id="gregtech:gt.blockmachines:15476" showIcon="left" /> na parte traseira da estrutura e armazenado nos [<ItemLink id="gregtech:gt.blockmachines:15755" showIcon="left">Containment Fields</ItemLink>](./bose_einstein_condensate_containment_field.md) até que o [<ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left">Observation Array</ItemLink>](./bose_einstein_condensate_observation_array.md) o puxe para os [<ItemLink id="gregtech:gt.blockmachines:15757" showIcon="left">IO Nodes</ItemLink>](./bose_einstein_condensate_teleportation_node.md) para receitas. O desafio, no entanto, é que o Entanglement Apparatus não verifica se há espaço suficiente disponível para o condensado antes de iniciar o processamento. Ele pode sobrecarregar sem querer o armazenamento da rede e descartar (void) o condensado se não houver cuidado. A solução é usar um <ItemLink id="gregtech:gt.blockmachines:15761" showIcon="left" /> no Containment Field para desativar temporariamente o Entanglement Apparatus caso os níveis fiquem altos demais, ou ajustar dinamicamente a força de campo do Containment Field com o OpenComputers.

Se múltiplos Containment Fields estiverem disponíveis na mesma rede, o condensado proveniente do Entanglement Apparatus é dividido proporcionalmente à força de campo total de cada um. Por exemplo, se um Containment Field tiver 150.000 de força de campo e outro tiver 50.000 de força de campo, o primeiro receberá 75% do condensado e o segundo receberá apenas 25% do condensado.

### Receitas

Cada receita consiste em um único fluido de entrada, uma cota de EU para o emaranhamento e uma duração fixa.  
A cota é o EU/t exigido por paralelo, mas o EU/t realmente consumido por paralelo é apenas 5% desse valor.  
Por exemplo, neutronium tem uma cota de 7.864.320 EU, o que significa que a cada 7.864.320 EU/t de vazão é concedido um paralelo adicional, mas cada um consome apenas 393.216 EU/t.  
As durações são bem longas para incentivar a produção passiva de condensado e, posteriormente, a filtragem dos corretos com um [<ItemLink id="gregtech:gt.blockmachines:15760" showIcon="left">Maxwell Gate</ItemLink>](./bose_einstein_condensate_maxwell_gate.md).

| Condensado Emaranhado | por Paralelo | Duração | Energia |||
| --- | --- | --- | --- | --- | --- |
| ^^ | ^^ | ^^ | Exigido por Paralelo || Consumido por Paralelo |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:941" showIcon="left">Neutronium</ItemLink> | 144 L | 30 s | 7.864.320 EU/t | 1A UEV | 393.216 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:942" showIcon="left">Cosmic Neutronium</ItemLink> | 144 L | 30 s | 7.864.320 EU/t | 1A UEV | 393.216 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:943" showIcon="left">Bedrockium</ItemLink> | 144 L | 30 s | 7.864.320 EU/t | 1A UEV | 393.216 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:944" showIcon="left">Chromatic Glass</ItemLink> | 144 L | 30 s | 31.457.280 EU/t | 1A UIV | 1.572.864 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:945" showIcon="left">Celestial Tungsten</ItemLink> | 144 L | 30 s | 31.457.280 EU/t | 1A UIV | 1.572.864 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:946" showIcon="left">Infinity</ItemLink> | 144 L | 30 s | 125.829.120 EU/t | 1A UMV | 6.291.456 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:949" showIcon="left">Dimensionally Shifted Superfluid</ItemLink> | 1.000 L | 60 s | 125.829.120 EU/t | 1A UMV | 6.291.456 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:950" showIcon="left">Lossless Phonon Transfer Medium</ItemLink> | 1.000 L | 90 s | 125.829.120 EU/t | 1A UMV | 6.291.456 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:951" showIcon="left">Degenerate Quark Gluon Plasma</ItemLink> | 1.000 L | 120 s | 125.829.120 EU/t | 1A UMV | 6.291.456 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:947" showIcon="left">Hypogen</ItemLink> | 144 L | 60 s | 503.316.480 EU/t | 1A UXV | 25.165.824 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:948" showIcon="left">Transcendent Metal</ItemLink> | 144 L | 60 s | 503.316.480 EU/t | 1A UXV | 25.165.824 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:952" showIcon="left">Spacetime</ItemLink> | 144 L | 120 s | 503.316.480 EU/t | 1A UXV | 25.165.824 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:953" showIcon="left">Tachyon Rich Temporal Fluid</ItemLink> | 144 L | 120 s | 503.316.480 EU/t | 1A UXV | 25.165.824 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:954" showIcon="left">Spatially Enlarged Fluid</ItemLink> | 144 L | 120 s | 503.316.480 EU/t | 1A UXV | 25.165.824 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:955" showIcon="left">Boundless Cosmic Solder</ItemLink> | 1.000 L | 120 s | 503.316.480 EU/t | 1A UXV | 25.165.824 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:956" showIcon="left">MHDCSM</ItemLink> | 144 L | 180 s | 2.013.265.920 EU/t | 1A MAX | 100.663.296 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:957" showIcon="left">Magmatter</ItemLink> | 144 L | 180 s | 2.013.265.920 EU/t | 1A MAX | 100.663.296 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:958" showIcon="left">Universium</ItemLink> | 144 L | 180 s | 2.013.265.920 EU/t | 1A MAX | 100.663.296 EU/t |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:959" showIcon="left">Eternity</ItemLink> | 144 L | 180 s | 2.013.265.920 EU/t | 1A MAX | 100.663.296 EU/t |
{: widths="220,60,60, 120, 40, 120"}


## Referências
- [Wiki do GTNH : Bose-Einstein Condensate Entanglement Apparatus](https://wiki.gtnewhorizons.com/wiki/Bose-Einstein_Condensate_Entanglement_Apparatus)