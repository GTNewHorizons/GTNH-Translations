---
item_ids:
- gregtech:gt.blockmachines:3015
bindings:
- {type: "betterquesting", id: "xTkeDXIZSlmRkde8LZgzLw=="}
navigation:
  title: Beam Crafter
  parent: ./large_hadron_collider.md
  icon: gregtech:gt.blockmachines:3015
  position: -8001
---
# Beam Crafter

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:3015" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:3015" showIcon="left" /> é um multibloco de Nível UV que captura feixes de partículas para receitas de fabricação.

Se necessário, use o [<ItemLink id="gregtech:gt.blockmachines:3016" showIcon="left" />](./beam_mirror.md), o [<ItemLink id="gregtech:gt.blockmachines:3017" showIcon="left" />](./beam_splitter.md) e/ou o [<ItemLink id="gregtech:gt.blockmachines:3018" showIcon="left" />](./beam_stabilizer.md) para controlar o fluxo dos feixes de partículas provenientes do [<ItemLink id="gregtech:gt.blockmachines:3013" showIcon="left" />](./large_hadron_collider.md).

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UV |
| Tamanho da Estrutura (CxLxA) | 11x17x5 |
| Energia | Qualquer Escotilha permitida, incluindo Multi-Amp e a Laser |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção

### Fabricação

<RecipesFor id="gregtech:gt.blockmachines:3015" handlerBlacklist="gt.recipe.scanner" />

<RecipesFor id="gtnhlanth:casing.shielded_accelerator" handlerBlacklist="bq_quest" />

<RecipesFor id="gregtech:gt.blockcasings3:10" handlerBlacklist="bq_quest" />

<RecipesFor id="gregtech:gt.blockmachines:10503" handlerBlacklist="gt.recipe.scanner" />

### Estrutura

O Beam Crafter não possui componentes escalonados por nível. O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

O Beam Crafter pode ser girado ou espelhado.

<ItemLink id="gregtech:gt.blockmachines:2715" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:2714" showIcon="left" /> são incompatíveis com o Beam Crafter, portanto use barramentos/escotilhas comuns ou com estoque (stocking).

Escotilhas de Energia Multi-Amp e a Laser são suportadas, mas elas **não fazem overclock** na máquina.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:3015" showIcon="left" /> | 1, Frente central, 1ª camada |
| <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> | 0-225 |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer Vidro Escalonado | 26 |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 16 |
| <ItemLink id="gregtech:gt.blockmachines:10503" showIcon="left" /> | 2, Centro de ambas as extremidades da estrutura |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Pode usar Comum, Multi-Amp, Laser</Tooltip> | 1+, Pode substituir qualquer <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 1+, Pode substituir qualquer <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilha de Entrada | 0+, Pode substituir qualquer <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída | 1+, Pode substituir qualquer <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:61" noTooltip />Escotilha de Saída | 0+, Pode substituir qualquer <ItemLink id="gtnhlanth:casing.shielded_accelerator" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

Beam Crafters podem compartilhar paredes em cada um de seus lados para economizar revestimentos e vidro. No entanto, não é possível compartilhar as escotilhas de entrada de feixe devido às restrições em suas localizações.

## Uso
O Beam Crafter é a etapa final no [<ItemLink id="gregtech:gt.blockmachines:3013" showIcon="left" />](./large_hadron_collider.md) e captura um ou mais dos feixes de partículas de saída para receitas. Mais especificamente, ele armazena permanentemente em buffer até 2B de cada tipo de partícula e só os consome quando uma receita os exige.

Não há decaimento passivo e não importa por qual escotilha de entrada de feixe as partículas entrem.

As receitas do Beam Crafter começam imediatamente ao receber quaisquer entradas válidas e só terminam quando a máquina recebe partículas suficientes exigidas, de forma semelhante a como a [<ItemLink id="gregtech:gt.blockmachines:15331" showIcon="left" />](./research_station.md) consome computação. Portanto, a duração das receitas é estritamente determinada pela taxa na qual as partículas são consumidas. Ela pode ser instantânea se houver partículas suficientes armazenadas no buffer, ou durar para sempre se a energia de colisão do LHC não for alta o bastante para produzir as partículas exigidas.

Todas as receitas disponíveis estão listadas na tabela a seguir junto com seus requisitos e o(s) módulo(s) que podem produzir ambas as partículas por conta própria. A coluna "Nenhum" refere-se ao uso apenas de uma [<ItemLink id="gregtech:gt.blockmachines:10506" showIcon="left" />](./source_chamber.md) para produzir as partículas exigidas — sem necessidade do LHC.

| Receita | Nível | Partícula 1 || Partícula 2 || Módulos |||||
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ^^ | ^^ | Tipo | Quantidade | Tipo | Quantidade | Nenhum | CMS | ATLAS | ALICE | LHCb |
| <ItemLink id="miscutils:dustNeptunium238" showIcon="left" /> | EV | <ItemLink id="gtnhlanth:particle:12" showIcon="left" /> | 250 | <ItemLink id="gtnhlanth:particle:12" showIcon="left" /> | 250 | &a✓ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="miscutils:particleBase:24" showIcon="left" />(1) | LuV | <ItemLink id="gtnhlanth:particle:11" showIcon="left" /> | 120 | <ItemLink id="gtnhlanth:particle:5" showIcon="left" /> | 720 | &a✓ | &a✓ | &a✓ | &c✗ | &c✗ |
| <ItemLink id="miscutils:particleBase:24" showIcon="left" />(64) | ^^ | <ItemLink id="gtnhlanth:particle:11" showIcon="left" /> | 5 | <ItemLink id="gtnhlanth:particle:6" showIcon="left" /> | 3 | &c✗ | &a✓ | &a✓ | &c✗ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.03:32300" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:11" showIcon="left" /> | 20 | <ItemLink id="gtnhlanth:particle:12" showIcon="left" /> | 20 | &a✓ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="ExtraUtilities:unstableingot:2" showIcon="left" /> | ZPM | <ItemLink id="gtnhlanth:particle:1" showIcon="left" /> | 5 | <ItemLink id="gtnhlanth:particle:2" showIcon="left" /> | 5 | &c✗ | &c✗ | &a✓ | &c✗ | &c✗ |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:1306" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:15" showIcon="left" /> | 2 | <ItemLink id="gtnhlanth:particle:17" showIcon="left" /> | 2 | &c✗ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.03:32301" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:5" showIcon="left" /> | 20 | <ItemLink id="gtnhlanth:particle:5" showIcon="left" /> | 20 | &a✓ | &a✓ | &a✓ | &c✗ | &c✗ |
| <ItemLink id="miscutils:itemDustRadioactiveMineralMix" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:12" showIcon="left" /> | 250 | <ItemLink id="gtnhlanth:particle:12" showIcon="left" /> | 250 | &a✓ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="miscutils:MU-metaitem.01:32105" showIcon="left" /> | UV | <ItemLink id="gtnhlanth:particle:12" showIcon="left" /> | 250 | <ItemLink id="gtnhlanth:particle:12" showIcon="left" /> | 250 | &a✓ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="gregtech:gt.blockcasings13:11" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:5" showIcon="left" /> | 3000 | <ItemLink id="gtnhlanth:particle:5" showIcon="left" /> | 3000 | &a✓ | &a✓ | &a✓ | &c✗ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.03:32302" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:15" showIcon="left" /> | 20 | <ItemLink id="gtnhlanth:particle:16" showIcon="left" /> | 20 | &c✗ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="gregtech:gt.blockcasings13:12" showIcon="left">ATLAS Casing</ItemLink> | UHV | <ItemLink id="gtnhlanth:particle:7" showIcon="left" /> | 900 | <ItemLink id="gtnhlanth:particle:7" showIcon="left" /> | 900 | &c✗ | &a✓ | &a✓ | &c✗ | &c✗ |
| <ItemImage id="bartworks:BioLabParts" nbt='tag:{Name:"Xenoxene Xenoxsis"}' label="right" format='&7Xenoxene Petri Dish' /> | ^^ | <ItemLink id="gtnhlanth:particle:4" showIcon="left" /> | 20 | <ItemLink id="gtnhlanth:particle:4" showIcon="left" /> | 20 | &c✗ | &c✗ | &a✓ | &c✗ | &c✗ |
| <ItemLink id="gregtech:gt.blockcasings13:13" showIcon="left">ALICE Casing</ItemLink> | UEV | <ItemLink id="gtnhlanth:particle:9" showIcon="left" /> | 450 | <ItemLink id="gtnhlanth:particle:9" showIcon="left" /> | 450 | &c✗ | &c✗ | &a✓ | &c✗ | &c✗ |
| <ItemLink id="gregtech:gt.blockcasings13:14" showIcon="left">LHCb Casing</ItemLink> | UIV | <ItemLink id="gtnhlanth:particle:17" showIcon="left" /> | 750 | <ItemLink id="gtnhlanth:particle:14" showIcon="left" /> | 750 | &c✗ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.01:32417" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:8" showIcon="left" /> | 50 | <ItemLink id="gtnhlanth:particle:10" showIcon="left" /> | 30 | &c✗ | &c✗ | &a✓ | &c✗ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.03:32270" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:4" showIcon="left" /> | 20 | <ItemLink id="gtnhlanth:particle:4" showIcon="left" /> | 20 | &c✗ | &c✗ | &c✗ | &c✗ | &a✓ |
| <ItemLink id="gregtech:gt.metaitem.03:32235" showIcon="left" /> | UMV | <ItemLink id="gtnhlanth:particle:11" showIcon="left" /> | 1000 | <ItemLink id="gtnhlanth:particle:13" showIcon="left" /> | 1000 | &c✗ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.03:32236" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:12" showIcon="left" /> | 1000 | <ItemLink id="gtnhlanth:particle:13" showIcon="left" /> | 1000 | &c✗ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.03:32238" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:16" showIcon="left" /> | 1000 | <ItemLink id="gtnhlanth:particle:16" showIcon="left" /> | 1000 | &c✗ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.03:32237" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:15" showIcon="left" /> | 1000 | <ItemLink id="gtnhlanth:particle:15" showIcon="left" /> | 1000 | &c✗ | &c✗ | &a✓ | &a✓ | &c✗ |
| <ItemLink id="gregtech:gt.metaitem.03:32239" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:17" showIcon="left" /> | 200 | <ItemLink id="gtnhlanth:particle:17" showIcon="left" /> | 200 | &c✗ | &c✗ | &a✓ | &c✗ | &a✓ |
| <ItemLink id="gregtech:gt.metaitem.03:32240" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:3" showIcon="left" /> | 25 | <ItemLink id="gtnhlanth:particle:3" showIcon="left" /> | 25 | &c✗ | &c✗ | &a✓ | &c✗ | &a✓ |
| <ItemLink id="NotEnoughItems:neiFluidDisplay:183" showIcon="left" /> | ^^ | <ItemLink id="gtnhlanth:particle:4" showIcon="left" /> | 50 | <ItemLink id="gtnhlanth:particle:3" showIcon="left" /> | 5 | &c✗ | &c✗ | &c✗ | &c✗ | &a✓ |
{: widths="200, 30, 90, 40, 90, 40, 32, 32, 32, 32, 32"}

O módulo CMS suporta apenas algumas receitas básicas, como as duas de partículas desconhecidas. O módulo ATLAS suporta quase todas as receitas porque tem um conjunto de partículas muito grande, mas isso também torna difícil obter qualquer uma em particular. O módulo ALICE também é bastante flexível, mas seu conjunto é bem menor para criações mais concentradas. O módulo LHCb suporta as receitas mais avançadas, como o wafer ZPIC e a unidade estável de contenção de bósons, e tem um rendimento maior das duas partículas mais raras.

## Referências

- [Wiki do GTNH : Beam Crafter](https://wiki.gtnewhorizons.com/wiki/Beam_Crafter)