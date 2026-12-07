---
item_ids:
- gregtech:gt.blockmachines:15565
- gregtech:gt.blockmachines:967
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAH8w=="}
navigation:
  title: Cryogenic Freezer
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:15565
  position: -5001
---
# Cryogenic Freezer
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15565" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15565" showIcon="left" /> é um multibloco de Nível IV para resfriar em massa lingotes quentes (hot ingots) e fluidos.

O Cryogenic Freezer é uma melhoria direta em relação ao [<ItemLink id="gregtech:gt.blockmachines:1002" showIcon="left" />](./vacuum_freezer.md), pois funciona a 300% de velocidade, usa apenas 90% do EU/t normalmente exigido e oferece 16 paralelos fixos.  
A outra opção de melhoria para a Vacuum Freezer é o [<ItemLink id="gregtech:gt.blockmachines:15518" showIcon="left" />](./endothermic_fridge.md), mas ele só supera o Cryogenic Freezer se puder aproveitar totalmente seus 256 paralelos (4+ overclocks) ou usar resfriamento subespacial (subspace cooling).

<Template 
  name="properties" 
  tier="IV" 
  size="7x5x4"
  reqMaintenance
  pollution="500" 
  reqMuffler 
/>

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:15565" handlerBlacklist="codechicken.nei.recipe.ShapelessRecipeHandler" />

<RecipesFor id="miscutils:gtplusplus.blockcasings.3:10" />

<RecipesFor id="miscutils:blockFrameGtGrisium" />

<RecipesFor id="gregtech:gt.blockmachines:967" />

### Estrutura
O Cryogenic Freezer não possui componentes escalonados por nível e pode ser girado ou espelhado.

O multibloco exige pelo menos 1 Input Bus/Hatch e 1 Output Bus/Hatch para se formar.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15565" showIcon="left" /> | 1, Centro frontal, 2ª camada |
| <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> | 46-56 |
| <ItemLink id="miscutils:blockFrameGtGrisium" showIcon="left" /> | 24 |
| <ItemLink id="gregtech:gt.blockmachines:967" showIcon="left" /> | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Energy Hatch">Apenas Escotilhas Regulares permitidas</Tooltip> | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Maintenance Hatch | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:91" noTooltip />Muffler Hatch | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Input Bus | 0+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Input Hatch | 0+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Output Bus | 0+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:61" noTooltip />Output Hatch | 0+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

Cryogenic Freezers podem compartilhar paredes em cada um de seus lados para economizar revestimentos (casings), frame boxes e barramentos/escotilhas. A maneira mais eficiente de economizar <ItemLink id="miscutils:gtplusplus.blockcasings.3:10" showIcon="left" /> é compartilhar toda a camada inferior girando uma máquina em 180 graus. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar uma energy hatch entre duas máquinas.

> [!WARNING]
> Compartilhar duas ou mais energy hatches entre duas máquinas pode causar falha de energia (powerfail), porque uma única máquina puxará 4A para realizar tier skipping. Certifique-se de que a amperagem total fornecida pelas escotilhas compartilhadas seja <Latex formula="2\times4^n" scale="0.6" />A (2, 8, 32...) para que cada máquina possa sempre puxar 1A.

## Uso

O Cryogenic Freezer consome 10 L/s de <ItemLink id="NotEnoughItems:neiFluidDisplay:1214" showIcon="left" /> durante a operação por meio de um <ItemLink id="gregtech:gt.blockmachines:967" showIcon="left" /> especializado. Se acabar em algum momento, a máquina trava imediatamente e causa um problema de manutenção aleatório. Cryotheum é obtido principalmente de evolved cold blazes em Europa ou da abelha de cryotheum (cryotheum bee). Blizz dust também pode ser feito a partir de blaze powder se necessário.

## Referências
- [Wiki do GTNH : Cryogenic Freezer](https://wiki.gtnewhorizons.com/wiki/Cryogenic_Freezer)