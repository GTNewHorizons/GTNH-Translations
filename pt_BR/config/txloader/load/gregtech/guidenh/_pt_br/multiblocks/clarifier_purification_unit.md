---
item_ids:
- gregtech:gt.blockmachines:9403
- gregtech:gt.metaitem.01:30554
- NotEnoughItems:neiFluidDisplay:390
bindings:
- {type: "betterquesting", id: "mMCFuGqxQTuuLnJgEldztA=="}
navigation:
  title: Clarifier Purification Unit
  parent: ./water_line.md
  icon: gregtech:gt.blockmachines:9403
  position: -6001
---
# Clarifier Purification Unit
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9403" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:9403" showIcon="left" /> (CPU) é um multibloco de Nível LuV usado na primeira etapa da [Linha de Água (Water Line)](./water_line.md).

O CPU processa água comum em Água de Grau 1 (Grade 1 Water). Ele não exige Escotilhas de Energia ou Manutenção (Energy/Maintenance Hatches) para funcionar, pois recebe energia diretamente da [<ItemLink id="gregtech:gt.blockmachines:9402" showIcon="left" />](./water_purification_plant.md) assim que vinculado com um data stick, e pode ser gerenciado pela Purification Plant, assim como o restante dos multiblocos da Water Line. 


| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | LuV |
| Tamanho da Estrutura (CxLxA) | 11x11x4 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:9403" handlerId="gt.recipe.fakeAssemblylineProcess" />

<RecipesFor id="gregtech:gt.blockcasings9:5" />

<RecipesFor id="gregtech:gt.blockcasings3:11" />

<RecipesFor id="gregtech:gt.blockframes:84" />

<RecipesFor id="gregtech:gt.blockframes:335" />

<RecipesFor id="gregtech:gt.blockcasings8:1" />

### Estrutura
O CPU não pode ser girado ou espelhado.

A água é gerada gratuitamente assim que a estrutura é formada e, portanto, NÃO precisa ser colocada manualmente. 

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:9403" showIcon="left" /> | 1, Centro frontal, 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings9:5" showIcon="left" /> | 123-128 |
| <ItemLink id="gregtech:gt.blockcasings3:11" showIcon="left" /> | 21 |
| <ItemLink id="gregtech:gt.blockframes:84" showIcon="left" /> | 12 |
| <ItemLink id="gregtech:gt.blockframes:335" showIcon="left" /> | 12 |
| <ItemLink id="gregtech:gt.blockcasings8:1" showIcon="left" /> | 3, Centro das 2ª a 4ª camadas |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Input Bus | 1+, Pode substituir <ItemLink id="gregtech:gt.blockcasings9:5" showIcon="left" /> da 2ª camada, exceto bordas ou o centro da lateral |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Input Hatch | 1+, Pode substituir <ItemLink id="gregtech:gt.blockcasings9:5" showIcon="left" /> da 2ª camada, exceto bordas ou o centro da lateral |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Output Bus | 0+, Pode substituir <ItemLink id="gregtech:gt.blockcasings9:5" showIcon="left" /> da 2ª camada, exceto bordas ou o centro da lateral |
| <ItemImage id="gregtech:gt.blockmachines:61" noTooltip />Output Hatch | 1+, Pode substituir <ItemLink id="gregtech:gt.blockcasings9:5" showIcon="left" /> da 2ª camada, exceto bordas ou o centro da lateral |

### Compartilhamento de Paredes (Wallshare)

Não há necessidade de compartilhar paredes no CPU, já que ele pode executar um número quase infinito de paralelos se energia suficiente for fornecida.

## Uso
<RecipeFor id="NotEnoughItems:neiFluidDisplay:390" wrap="square" align="right" />

O CPU é a primeira etapa do processamento da [Water Line](./water_line.md). Como você pode ver na receita ao lado, o CPU filtra água normal em Grade 1 Water, com uma chance fixa de sucesso de 70%. 

Você pode aumentar a chance de sucesso para 85% realimentando Grade 1 Water nele, conforme descrito no [Guia da Water Line](./water_line.md#shared-mechanics). Esta é a única forma de aumentar a taxa de sucesso.

O CPU também exige um <ItemLink id="gregtech:gt.metaitem.03:32233" showIcon="left" /> para funcionar e tem 20% de chance de consumir esse filtro em cada ciclo, então você precisa produzir filtros passivamente para operar o CPU de forma contínua.

Assim como outros multiblocos da Water Line, o CPU pode processar receitas em paralelo sem nenhuma melhoria estrutural. Defina quantos paralelos o CPU deve executar clicando no botão "Open parallel configuration window"<FloatingImage src="gregtech:textures/gui/overlay_button/batch_mode_on.png" wrap="inline" x={0} y={0} w={16} h={16} scaleX={3.0} scaleY={3.0} />. A probabilidade de consumo do filtro não é afetada pelos paralelos.

> [!WARNING]
> O CPU não pode alterar seu modo de descarte (void mode), e **todos os itens e fluidos em excesso serão descartados (voided)**. Certifique-se de que a saída máxima do CPU não exceda a capacidade da escotilha de saída (output hatch). 

## Referências
- [Wiki do GTNH : Clarifier Purification Unit](https://wiki.gtnewhorizons.com/wiki/Clarifier_Purification_Unit)