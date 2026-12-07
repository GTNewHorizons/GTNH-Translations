---
item_ids:
- gregtech:gt.blockmachines:15756
bindings:
- {type: "betterquesting", id: "KV1vw68JTb-KiHQzBEPzBw=="}
navigation:
  title: Bose-Einstein Condensate Observation Array
  parent: ./bose_einstein_condensate_line.md
  icon: gregtech:gt.blockmachines:15756
  position: -11001
---
# Bose-Einstein Condensate Observation Array

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15756" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left" /> é um multibloco de Nível UIV para fornecer energia, condensado e nanites a quaisquer [<ItemLink id="gregtech:gt.blockmachines:15757" showIcon="left">IO Nodes</ItemLink>](./bose_einstein_condensate_teleportation_node.md) conectados na [Linha BEC](./bose_einstein_condensate_line.md). 

O Observation Array é, na verdade, apenas um grande roteador em vez de um montador (assembler), pois ele não processa receitas nem armazena condensado em si. Ele apenas armazena nanites localmente para que os IO Nodes façam a leitura e transfere condensado dos [<ItemLink id="gregtech:gt.blockmachines:15755" showIcon="left">Containment Fields</ItemLink>](./bose_einstein_condensate_containment_field.md) para os IO Nodes sob demanda. 

Até 16 IO Nodes podem se conectar ao mesmo Observation Array por meio de escotilhas conectoras em linha de visão, mas não é recomendado executar receitas diferentes ao mesmo tempo, pois isso pode introduzir penalidades e potencialmente descartar (void) as saídas. Os IO Nodes não possuem suas próprias escotilhas de energia, então seus custos individuais de energia são somados e cobertos pelo Observation Array, que suporta escotilhas de energia multi-amp e a laser para alta vazão.

As receitas de BEC aparecem como receitas de [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md) no NEI, mas não há uma ordem estrita de itens ou condensados a seguir. Em vez disso, elas possuem um certo número de etapas de mesma duração equivalente ao número de entradas sólidas. As etapas não são exatamente paradas rígidas, mas cada uma solicita um nível específico de nanite ou superior para funcionar, e exceder o nível solicitado reduz significativamente a velocidade de processamento do IO Node.  
Os nanites nunca são realmente consumidos, mas precisam ser trocados rapidamente no Observation Array para corresponder perfeitamente ao nanite solicitado o tempo todo.  
A ordem dos nanites é constante por receita, mas varia entre receitas, então qualquer método de automação precisa ser altamente preciso e flexível.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UIV |
| Tamanho da Estrutura (CxLxA) | 61x31x31 |
| Energia | Qualquer escotilha permitida, incluindo Escotilhas Multi-Amp e a Laser |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação

<RecipesFor id="gregtech:gt.blockmachines:15756" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:2" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:1" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:3" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:4" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockglass1:9" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:5" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:6" handlerBlacklist="gt.recipe.researchStation" />

### Estrutura

O Observation Array não possui componentes escalonados por nível e pode ser girado ou espelhado.

Cada <ItemLink id="gregtech:gt.blockmachines:15481" showIcon="left" /> deve ficar voltado diretamente para um em um [<ItemLink id="gregtech:gt.blockmachines:15757" showIcon="left">IO Node</ItemLink>](./bose_einstein_condensate_teleportation_node.md) para que eles se conectem, mas não há cabeamento entre eles e eles podem ficar a até 128 blocos de distância, se necessário. 

Escotilhas de energia multi-amp e a laser são suportadas para alta vazão. 

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

O <ItemLink id="gregtech:gt.blockmachines:9415" showIcon="left" /> é efetivamente um barramento de entrada exclusivo para nanites e pode armazenar até 2.147.483.647 de uma vez.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left" /> | 1, Centro frontal, 16ª camada |
| <ItemLink id="gregtech:gt.blockcasings.bec:2" showIcon="left" /> | 1700 |
| <ItemLink id="gregtech:gt.blockcasings.bec" showIcon="left" /> | 1515 |
| <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> | 1444-1458 |
| <ItemLink id="gregtech:gt.blockcasings.bec:3" showIcon="left" /> | 838 |
| <ItemLink id="gregtech:gt.blockcasings.bec:4" showIcon="left" /> | 790 |
| <ItemLink id="gregtech:gt.blockglass1:9" showIcon="left" /> | 664 |
| <ItemLink id="gregtech:gt.blockcasings.bec:5" showIcon="left" /> | 560 |
| <ItemLink id="gregtech:gt.blockcasings.bec:6" showIcon="left" /> | 464 |
| <ItemLink id="gregtech:gt.blockmachines:9415" showIcon="left" /> | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |
| <ItemLink id="gregtech:gt.blockmachines:15481" showIcon="left" /> | 1+, Pode substituir <ItemLink id="gregtech:gt.blockcasings.bec:2" showIcon="left" /> no centro de cada borda do anel |
| <ItemLink id="gregtech:gt.blockmachines:15476" showIcon="left" /> | 1-2, Substitui o <ItemLink id="gregtech:gt.blockcasings.bec:2" showIcon="left" /> na parte central da extremidade esquerda ou direita da máquina |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Energy Hatch">Pode usar Regular, Multi-Amp, Laser</Tooltip> | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

Usar wallshare economiza uma pequena quantidade de revestimentos (casings), mas em contrapartida você perde 4 conexões de [<ItemLink id="gregtech:gt.blockmachines:15757" showIcon="left">IO Node</ItemLink>](./bose_einstein_condensate_teleportation_node.md) (8 no total, já que há 2 Observation Arrays), e as escotilhas de condensado não podem ser compartilhadas.

## Uso

O Observation Array funciona como um roteador que fornece energia, condensado e nanites para os [<ItemLink id="gregtech:gt.blockmachines:15757" showIcon="left">IO Nodes</ItemLink>](./bose_einstein_condensate_teleportation_node.md) conectados. Até 16 IO Nodes podem ser conectados ao Observation Array.  
Apesar de estar listado como um montador (assembler), pense no Observation Array como um grande roteador e no IO Node como o montador, já que este último é quem realmente processa as receitas.

> [!NOTE]
> Confira a [Linha BEC](./bose_einstein_condensate_line.md) para ver como a linha BEC opera como um todo e o que o Observation Array faz nela. Este guia cobre apenas informações específicas do Observation Array.

### Condensado

O Observation Array não armazena nenhum condensado em si, diferente dos [<ItemLink id="gregtech:gt.blockmachines:15755" showIcon="left">Containment Fields</ItemLink>](./bose_einstein_condensate_containment_field.md), apenas o transfere do Containment Field para o IO Node sob demanda.

Qualquer condensado na rede que não seja solicitado pela receita atual é considerado um contaminante ou fator de lentidão. Cada contaminante reduz significativamente a velocidade de processamento do IO Node e, se houver mais de três contaminantes na rede ao mesmo tempo, a receita falha imediatamente e descarta (voids) o conteúdo.  
O condensado fornecido a um IO Node não é mais considerado parte da rede e, portanto, não afeta outros IO Nodes processando outras receitas no mesmo Observation Array. No entanto, ainda é recomendado processar apenas uma receita por vez para evitar completamente essas penalidades.

### Nanites

<LineChart 
  wrap="square" align="right"
  categories="1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20"
  xAxisLabel="Quantidade de Nanites"
>
  <Series name="Δ=0, sem contaminantes não correspondentes" data="1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20" />
  <Series name="Δ=3, sem contaminantes não correspondentes" data="0,0,0,0,0,0,0,1,1,1,1,1,1,1,1,2,2,2,2,2" />
  <Series name="Δ=0, 2 contaminantes não correspondentes" data="0,0,1,1,1,2,2,2,3,3,3,4,4,4,5,5,5,6,6,6" />
  <Series name="Δ=3, 2 contaminantes não correspondentes" data="0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0" />
</LineChart>

As receitas são processadas em etapas sequenciais de mesma duração, equivalentes ao número de entradas sólidas.  
Por exemplo, o <ItemLink id="gregtech:gt.metaitem.03:32310" /> é processado em cinco etapas, cada uma correspondendo a 1/5 da duração total, porque possui cinco entradas sólidas em sua receita. 

As etapas não são exatamente paradas rígidas, mas cada uma solicita um nível específico de nanite ou superior para funcionar, e exceder o nível solicitado reduz significativamente a velocidade de processamento do IO Node, conforme visto nas equações e gráficos a seguir. 

<Latex formula="\Delta = \text{Nanite Tier Provided} - \text{Nanite Tier Requested}" scale="0.8" />
<Latex formula="d = \text{Max}(1 + \text{Unrequested Contaminant}, \text{Speed Divisor})" scale="0.8" />
<Latex formula="+\text{Progress Ticks/t} = \Biggl\lfloor \frac{\text{Min}(30720, \text{ Nanites Available})}{\text{Active Parallels} \times 2^\Delta \times d } \Biggl\rfloor" scale="0.8" />

É possível pular etapas ou concluir receitas inteiras em um tick se houver nanites suficientes disponíveis de uma vez, mas há um limite rígido de 30.720 nanites.

A tabela abaixo mostra o nível de cada nanite.
| Nível | Nanite |
| --- | --- |
| 1 | <ItemLink id="gregtech:gt.metaitem.03:4010" showIcon="left" >Carbon</ItemLink>/<ItemLink id="gregtech:gt.metaitem.03:4811" showIcon="left" >Glowstone</ItemLink> |
| 2 | <ItemLink id="gregtech:gt.metaitem.03:4054" showIcon="left" >Silver</ItemLink>/<ItemLink id="gregtech:gt.metaitem.03:4129" showIcon="left" >Neutronium</ItemLink> |
| 3 | <ItemLink id="gregtech:gt.metaitem.03:4086" showIcon="left" >Gold</ItemLink> |
| 4 | <ItemLink id="gregtech:gt.metaitem.03:4581" showIcon="left" >Transcendent Metal</ItemLink> |
| 5 | <ItemLink id="gregtech:gt.metaitem.03:4147" showIcon="left" >Six-Phased Copper</ItemLink> |
| 6 | <ItemLink id="gregtech:gt.metaitem.03:4585" showIcon="left" >White Dwarf Matter</ItemLink> |
| 7 | <ItemLink id="gregtech:gt.metaitem.03:4586" showIcon="left" >Black Dwarf Matter</ItemLink> |
| 8 | <ItemLink id="gregtech:gt.metaitem.03:4139" showIcon="left" >Universium</ItemLink> |
| 9 | <ItemLink id="gregtech:gt.metaitem.03:4141" showIcon="left" >Eternity</ItemLink> |
| 10 | <ItemLink id="gregtech:gt.metaitem.03:4143" showIcon="left" >Magmatter</ItemLink> |
{: widths="30" width="220"}

### Receitas

Você pode conferir as receitas com o nanite exigido para cada etapa em [Guia da Linha BEC - Receitas](./bose_einstein_condensate_line.md#recipes).

## Referências
- [Wiki do GTNH : Bose-Einstein Condensate Observation Array](https://wiki.gtnewhorizons.com/wiki/Bose-Einstein_Condensate_Observation_Array)