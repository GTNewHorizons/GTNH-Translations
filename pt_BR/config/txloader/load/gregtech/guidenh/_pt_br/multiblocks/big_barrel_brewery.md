---
item_ids:
- gregtech:gt.blockmachines:3011
bindings:
- {type: "betterquesting", id: "3SzKMSj0StOAOzVmInDjZQ=="}
navigation:
  title: Big Barrel Brewery
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:3011
  position: -3001
---
# Big Barrel Brewery
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:3011" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:3011" showIcon="left">Big Barrel Brewery (BBB)</ItemLink> é um multibloco de Nível HV para fermentação em massa. A BBB é uma melhoria direta em relação à cervejaria monobloco (singleblock brewery), pois funciona a 150% de velocidade e oferece 4 paralelos por nível de tensão. A BBB é usada principalmente para produzir biomassa e bactérias para o [<ItemLink id="gregtech:gt.blockmachines:12712" showIcon="left" />](./bacterial_vat.md).

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | HV |
| Tamanho da Estrutura (CxLxA) | 3x3x5 |
| Energia | Regular |
| Overclocks | Imperfeitos |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:3011" />

<RecipesFor id="gregtech:gt.blockcasings10:15" />

<RecipesFor id="gregtech:gt.blockframes:305" />

### Estrutura
A BBB não possui componentes escalonados por nível. O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

Escotilhas de energia multi-amp e a laser não são suportadas, mas pode haver múltiplas escotilhas de energia regulares para overclocking/paralelos.

A BBB pode ser girada ou espelhada.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:3011" showIcon="left" /> | 1, Centro frontal, 3ª camada |
| <ItemLink id="gregtech:gt.blockcasings10:15" showIcon="left" /> | 14-22 |
| <ItemLink id="gregtech:gt.blockframes:305" showIcon="left" /> | 4, Cada canto da 1ª camada |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 6 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Apenas escotilhas regulares permitidas</Tooltip> | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings10:15" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Escotilha de Manutenção | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings10:15" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings10:15" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilha de Entrada | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings10:15" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída | 0+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings10:15" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:61" noTooltip />Escotilha de Saída | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings10:15" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)
BBBs podem compartilhar paredes em cada um de seus lados para economizar revestimentos, caixas de estrutura (frame boxes), vidro e barramentos/escotilhas.

Nenhuma receita usa mais de 1A de energia, então é possível compartilhar uma escotilha de energia entre duas máquinas.

## Uso
A BBB pode processar receitas de [Brewery](/singleblock/brewery.md) a 150% de velocidade.

Os paralelos aumentam em 4 por nível de tensão, conforme visto na tabela a seguir:

|  | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paralelos | 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 |
{: widths="60"}

Mesmo que uma única Escotilha de Energia possa fornecer 2A para a máquina, a máquina processa a receita usando 1A por escotilha. Portanto, uma única Escotilha de Energia fornecendo 2A não consegue processar receitas do mesmo nível em paralelo.

## Referências
- [Wiki do GTNH : Big Barrel Brewery](https://wiki.gtnewhorizons.com/wiki/Big_Barrel_Brewery)