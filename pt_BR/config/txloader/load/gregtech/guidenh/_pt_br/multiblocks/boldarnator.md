---
item_ids:
- gregtech:gt.blockmachines:15556
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAABhQ=="}
navigation:
  title: Boldarnator
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:15556
  position: -5001
---
# Boldarnator
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15556" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15556" showIcon="left" /> é um multibloco de Nível IV para criar e coletar rochas básicas.

O Boldarnator é uma melhoria direta em relação ao [rock breaker monobloco](/singleblock/rock_breaker.md), pois funciona a 300% de velocidade, usa apenas 75% do EU/t normalmente exigido e oferece 8 paralelos por nível de tensão.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | IV |
| Tamanho da Estrutura (CxLxA) | 5x7x5 |
| Energia | Regular |
| Overclocks | Imperfeitos |
| Manutenção | Exige Manutenção |
| Poluição | Produz 100 gibbl/s de poluição e exige Escotilha de Silenciador |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:15556" handlerBlacklist="codechicken.nei.recipe.ShapelessRecipeHandler" />

<RecipesFor id="miscutils:gtplusplus.blockcasings.2" />

<RecipesFor id="gregtech:gt.blockframes:81" />

### Estrutura

O Boldarnator não possui componentes escalonados por nível. O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

Escotilhas de energia multi-amp e a laser não são suportadas, mas pode haver múltiplas escotilhas de energia regulares para overclocking.

A lava e a água são geradas gratuitamente assim que a estrutura é formada e, portanto, NÃO precisam ser posicionadas manualmente.

O Boldarnator pode ser girado ou espelhado.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15556" showIcon="left" /> | 1, Centro frontal, 3ª camada |
| <ItemLink id="miscutils:gtplusplus.blockcasings.2" showIcon="left" /> | 50-55 |
| <ItemLink id="gregtech:gt.blockframes:81" showIcon="left" /> | 36 |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 12 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Apenas escotilhas regulares permitidas</Tooltip> | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.2" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Escotilha de Manutenção | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.2" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:91" noTooltip />Escotilha de Silenciador | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.2" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.2" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilha de Entrada | 0+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.2" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída | 1+, Pode substituir qualquer <ItemLink id="miscutils:gtplusplus.blockcasings.2" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

Boldarnators podem compartilhar paredes em cada um de seus lados para economizar revestimentos, vidro, caixas de estrutura (frameboxes) e barramentos/escotilhas. Isso inclui os tanques em ambos os lados, mas os fluidos não podem ser trocados sem antes espelhar horizontalmente um dos controladores (agachar + clicar com o botão direito usando uma chave inglesa / wrench).

Nenhuma receita usa mais de 0,5A de energia, então é possível compartilhar uma escotilha de energia entre quatro máquinas.

## Uso

O Boldarnator pode criar <ItemLink id="minecraft:cobblestone" showIcon="left" />, <ItemLink id="minecraft:stone" showIcon="left" />, <ItemLink id="minecraft:netherrack" showIcon="left" />, <ItemLink id="Botania:stone:1" showIcon="left" />, <ItemLink id="etfuturum:cobbled_deepslate" showIcon="left" />, <ItemLink id="minecraft:obsidian" showIcon="left" />, e pode simular os comportamentos de <ItemLink id="thaumicbases:genLeaves:2" showIcon="left" /> e <ItemLink id="thaumicbases:genLeaves:3" showIcon="left" /> (que convertem o bloco abaixo no bloco correspondente, como <ItemLink id="minecraft:soul_sand" showIcon="left" />, <ItemLink id="minecraft:quartz_ore" showIcon="left" /> e <ItemLink id="minecraft:end_stone" showIcon="left" />), ao custo de uma chance de 10% de consumir as folhas.

O Boldarnator oferece 8 paralelos por nível de tensão. A tabela a seguir mostra os paralelos e a taxa de processamento de cada bloco por nível.

|  | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Paralelos | 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 | 104 | 112 | 120 |
| <ItemLink id="minecraft:cobblestone" showIcon="left" />/s | 4 | 20 | 88 | 128 | 400 | 960 | 2,240 | 3,840 | 8,640 | 19,200 | 42,240 | 46,080 | 99,840 | 215,040 | 460,800 |
| <ItemLink id="minecraft:stone" showIcon="left" />/s | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ |
| <ItemLink id="minecraft:netherrack" showIcon="left" />/s | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ |
| <ItemLink id="Botania:stone:1" showIcon="left" />/s | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ |
| <ItemLink id="etfuturum:cobbled_deepslate" showIcon="left" />/s | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ | ^^ |
| <ItemLink id="minecraft:obsidian" showIcon="left" />/s | 0.5 | 2.4 | 10 | 15 | 38 | 96 | 225 | 640 | 1,440 | 3,200 | 5,280 | 5,760 | 12,480 | 26,880 | 57,600 |
{: widths="90"}

Você pode conferir as receitas que o Boldarnator pode processar no NEI. Ele mostra quais itens são necessários para o processamento, incluindo itens consumidos durante o processamento e itens que não são. Atualmente, há 4 receitas que consomem itens:
1. <ItemLink id="minecraft:obsidian" showIcon="left" /> - Consome 1 redstone por operação.
1. <ItemLink id="minecraft:netherrack" showIcon="left" /> - Consome 1 glowstone por operação.
1. <ItemLink id="thaumicbases:genLeaves:2" showIcon="left" /> - 10% de chance de consumir folhas por operação.
1. <ItemLink id="thaumicbases:genLeaves:3" showIcon="left" /> - 10% de chance de consumir folhas por operação.

## Referências

- [Wiki do GTNH : Boldarnator](https://wiki.gtnewhorizons.com/wiki/Boldarnator)