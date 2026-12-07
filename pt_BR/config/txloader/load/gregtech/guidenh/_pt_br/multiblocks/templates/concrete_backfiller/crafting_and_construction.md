### Fabricação

<RecipesFor id={<Param name="controllerId" />} />
<RecipesFor id={<Param name="casingId" />} handlerBlacklist="codechicken.nei.recipe.ShapelessRecipeHandler,bq_quest" />
<RecipesFor id={<Param name="frameId" />} />

### Estrutura

O Concrete Backfiller está disponível em dois níveis, mas a única diferença estrutural entre eles é o tipo de revestimentos (casings) e o próprio controlador. 

Pode haver múltiplas energy hatches comuns para overclock. 

Um input/output bus é opcional e serve exclusivamente para armazenar canos de mineração (mining pipes) (note que o controlador é fixado no modo de descarte "Void all" — a máquina descartará os canos de mineração se não houver espaço no inventário do controlador).

O Concrete Backfiller não pode ser girado nem espelhado.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id={<Param name="controllerId" />} showIcon="left" /> | 1, Centro inferior frontal |
| <ItemLink id={<Param name="casingId" />} showIcon="left" /> | 3-8 |
| <ItemLink id={<Param name="frameId" />} showIcon="left" /> | 15 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Energy Hatch">Apenas Hatches Comuns permitidas, precisam ser pelo menos <Param name="tier" />+ </Tooltip> | 1+, Qualquer revestimento da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Maintenance Hatch | 1, Qualquer revestimento da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Input Bus | 0+, Qualquer revestimento da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Input Hatch | 1+, Qualquer revestimento da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Output Bus | 0+, Qualquer revestimento da 1ª camada |