### Fabricação

<RecipesFor id={<Param name="controllerId" />} handlerBlacklist="gt.recipe.scanner,gt.recipe.researchStation" />
<RecipesFor id={<Param name="casingId" />} handlerBlacklist="gt.recipe.researchStation" />
<RecipesFor id={<Param name="fusionCoilId" />} />
<RecipesFor id={<Param name="frameId" />} handlerBlacklist="gt.recipe.unpackager" />
<RecipesFor id={<Param name="glassId" />} handlerBlacklist="enhancedlootbags,gt.recipe.chemicalbath" />

### Estrutura

O Compact Fusion Reactor é, na prática, um Fusion Reactor maior com restrições semelhantes quanto ao local das buses/hatches. Input hatches são limitadas a blocos de vidro específicos em cada lado, output hatches são limitadas aos mesmos blocos de vidro em cada lado e energy hatches são limitadas a revestimentos (casings) específicos em cada curva. 

O vidro NÃO é escalonado por nível -- há um tipo bem específico de vidro necessário para cada nível da estrutura, mas ele pode ser normal ou transparente.

Todo nível tem uma tensão mínima para as energy hatches.

O Compact Fusion Reactor pode ser girado ou espelhado.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id={<Param name="controllerId" />} showIcon="left" /> | 1, Centro do meio, 4ª camada |
| <ItemLink id={<Param name="casingId" />} showIcon="left" /> | 1662-1695 |
| <ItemLink id={<Param name="fusionCoilId" />} showIcon="left" /> | 560 |
| <ItemLink id={<Param name="frameId" />} showIcon="left" /> | 128 |
| <ItemLink id={<Param name="glassId" />} showIcon="left" /> | 63-93 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Energy Hatch">Pode usar Regular, Multi-Amp, Laser</Tooltip> | 1-32 |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Input Hatch | 1+ |
| <ItemImage id="gregtech:gt.blockmachines:61" noTooltip />Output Hatch | 1+ |