---
item_ids:
- gregtech:gt.blockmachines:32026
bindings:
- {type: "betterquesting", id: "n7yjRSr0R7O2agebw73FGA=="}
- {type: "betterquesting", id: "3yz1WCEzQ_KQxW8p7_29-Q=="}
- {type: "betterquesting", id: "smCKxKkMSeyIAUeFInS4hQ=="}
- {type: "betterquesting", id: "hWXZi-whQfmgWO0EII7g2g=="}
navigation:
  title: Component Assembly Line
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:32026
  position: -8001
---
# Component Assembly Line
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib name="main" controller="gregtech:gt.blockmachines:32026">
    <Tier value="1" locked />
    <Channel name="glass" value="6" />
  </ImportStructureLib>
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:32026" showIcon="left" /> (CoAL) é um multibloco de Nível UV para fabricação em lote de peças de componentes, como motores, bombas e até geradores de campo (field generators). 

Apesar do nome, a CoAL não exige que os ingredientes sejam inseridos em nenhuma ordem específica--tudo pode ir para um único barramento/escotilha de entrada (input bus/hatch). Também não são exigidos datasticks nem escotilhas ópticas. 

O motivo para usar a CoAL para peças de componentes em vez da [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md) comum ou da [<ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" />](./advanced_assembly_line.md) é que todos os custos de receita são reduzidos em 25%, incluindo a própria duração da receita.  
A única limitação é que os componentes são fabricados de 64 em 64, o que faz a CoAL usar muito mais recursos do que o planejado, especialmente para geradores de campo, ao entrar em um novo nível.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UV |
| Tamanho da Estrutura (CxLxA) | 33x9x10 |
| Energia | Qualquer escotilha permitida, incluindo Escotilhas Multi-Amp e a Laser |
| Overclocks | Imperfeito |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação

<RecipesFor id="gregtech:gt.blockmachines:32026" handlerId="gt.recipe.fakeAssemblylineProcess" />

<RecipesFor id="gregtech:gt.blockcasings8:7" />

<RecipesFor id="gregtech:gt.blockcasings9" />

<RecipesFor id="gregtech:gt.blockcasings9:1" />

<RecipesFor id="gregtech:gt.blockcasings2:5" />

<RecipesFor id="gregtech:gt.blockcasings2:9" />

<RecipesFor id="gregtech:gt.blockframes:316" handlerBlacklist="gt.recipe.unpackager" />

### Estrutura

A Component Assembly Line tem comprimento fixo e NÃO consiste em "fatias" (slices) como a [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md) comum ou outras variantes de Assembly Line. 

Os revestimentos da component assembly line são um componente escalonado por nível que determina o nível máximo das receitas e o bônus de velocidade para receitas de níveis inferiores, e o vidro precisa ser UV+, mas não afeta o funcionamento da máquina. 

A Component Assembly Line pode ser girada ou espelhada.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com os subcanais "glass" e "component_casing" para especificar o nível desses componentes.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:32026" showIcon="left" /> | 1, Centro frontal, 8ª camada |
| <ItemLink id="gregtech:gt.blockcasings8:7" showIcon="left" /> | 516-646 |
| <ItemLink id="gregtech:gt.blockcasings9" showIcon="left" /> | 126 |
| <ItemLink id="gregtech:gt.blockcasings9:1" showIcon="left" /> | 124 |
| <ItemLink id="gregtech:gt.blockcasings2:5" showIcon="left" /> | 55 |
| <ItemLink id="gregtech:gt.blockcasings2:9" showIcon="left" /> | 30 |
| <ItemLink id="gregtech:gt.blockframes:316" showIcon="left" /> | 2-4 |
| <ItemImage id="bartworks:BW_TieredGlass:5" />Qualquer Vidro Escalonado &cUV+&r | 280 |
| <ItemImage id="GoodGenerator:componentAssemblylineCasing" />&9Component Assembly Line Casing Escalonado&r | 43 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Energy Hatch">Pode usar Regular, Multi-Amp, Laser</Tooltip> | 1+, Qualquer <ItemLink id="gregtech:gt.blockcasings8:7" showIcon="left" /> externo da 9ª camada |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Maintenance Hatch | 1, Revestimentos ao redor do controlador |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Input Bus | 1+ |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Input Hatch | 0+, Qualquer revestimento da borda inferior lateral |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Output Bus | 1+ |

### Compartilhamento de Paredes (Wallsharing)

CoALs podem compartilhar paredes em cada um de seus lados para economizar revestimentos, vidro, frame boxes e barramentos/escotilhas. Sobrepor a camada superior com outra diretamente acima e de cabeça para baixo é muito eficaz porque compartilha um conjunto inteiro de component assembly line casings.

## Uso

O nível das component assembly line casings em uma CoAL determina quais receitas ela pode executar; o nível do revestimento deve ser maior ou igual ao das peças de componentes fabricadas (ex.: peças UV exigem pelo menos component assembly line casings UV).

Para cada nível de revestimento acima do requisito mínimo de uma receita, o tempo da receita é reduzido pela metade. Isso não exige energia adicional; apenas corta pela metade o tempo necessário da receita.
Além disso, a CoAL executa Overclock Imperfeito 2/4 (consome 4x energia para deixar a receita 2x mais rápida) - como escotilhas Multi-Amp e a Laser são suportadas, isso permite que a CoAL monte componentes de forma significativamente mais rápida do que as outras opções.

> [!NOTE]
> Devido ao alto custo desses revestimentos, os jogadores costumam pular alguns níveis para economizar tempo e recursos. Note que o desconto de 25% da CoAL nem sempre "compensa" o custo de fabricar um nível específico de revestimento.

{/* Pulando a listagem de materiais de revestimento da wiki para fazer o usuário consultar o NEI por conta própria em vez de apenas ler */}

## Referências
- [Wiki do GTNH : Component Assembly Line](https://wiki.gtnewhorizons.com/wiki/Component_Assembly_Line)