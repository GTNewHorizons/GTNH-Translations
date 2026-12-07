---
item_ids:
- gregtech:gt.blockmachines:15513
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAH9w=="}
navigation:
  title: Amazon Warehousing Depot
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:15513
  position: -5001
---

# Amazon Warehousing Depot
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15513" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15513" showIcon="left" /> (AWD) é um multibloco de Nível IV para embalar e desembalar diversos itens.

O AWD é uma melhoria direta em relação ao embalador e ao desembalador de bloco único, pois consegue processar ambos os tipos de receitas, roda a até 900% de velocidade, usa apenas 75% do EU/t normalmente exigido e oferece 16 paralelos por nível de tensão.

A separação de entrada deve ser ativada no AWD para usar diferentes esquemas (schematics) dentro da mesma máquina.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | IV |
| Tamanho da Estrutura (CxLxA) | 3x5x3 |
| Energia | Regular |
| Overclocks | Imperfeitos |
| Manutenção | Exige Manutenção |
| Poluição | Produz 40 gibbl/s de poluição e exige Escotilha de Silenciador |

## Fabricação e Construção

### Fabricação

<RecipesFor id="gregtech:gt.blockmachines:15513" handlerBlacklist="codechicken.nei.recipe.ShapelessRecipeHandler" />

<RecipesFor id="miscutils:gtplusplus.blockcasings.3:9" />

<RecipesFor id="gregtech:gt.blockframes:32" 
handlerBlacklist="neicustomdiagram.diagramgroup.gregtech.materialtools, neicustomdiagram.diagramgroup.gregtech.materialparts" />

### Estrutura

O AWD possui um componente escalonado por nível: os revestimentos de tubo de item (Item Pipe Casings), que determinam o bônus de velocidade da máquina.

O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

O AWD pode ser girado ou espelhado.

Escotilhas de energia multi-amp e a laser não são suportadas, mas pode haver múltiplas escotilhas de energia regulares para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com os subcanais "item_pipe" e "glass" para especificar o nível desses componentes.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15513" showIcon="left" /> | 1, Frente direita, 2ª camada |
| <ItemLink id="miscutils:gtplusplus.blockcasings.3:9" showIcon="left" /> | 4-15 |
| <ItemImage id="gregtech:gt.blockcasings11" /><Color id="blue">Revestimento de Tubo de Item Escalonado</Color> | 3 |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer Vidro Escalonado | 3 |
| <ItemLink id="gregtech:gt.blockframes:32" showIcon="left" /> | 2 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Apenas Escotilhas Regulares permitidas</Tooltip> | 1+, Pode substituir <ItemLink id="miscutils:gtplusplus.blockcasings.3:9" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Escotilha de Manutenção | 1+, Pode substituir <ItemLink id="miscutils:gtplusplus.blockcasings.3:9" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:91" noTooltip />Escotilha de Silenciador | 1+, Pode substituir <ItemLink id="miscutils:gtplusplus.blockcasings.3:9" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 1+, Pode substituir <ItemLink id="miscutils:gtplusplus.blockcasings.3:9" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída | 1+, Pode substituir <ItemLink id="miscutils:gtplusplus.blockcasings.3:9" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

AWDs podem compartilhar paredes em cada um de seus lados, exceto no lado direito (onde o controlador fica no caminho), para economizar revestimentos, caixas de estrutura e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar uma escotilha de energia entre duas máquinas.

## Uso

O AWD tem dois modos de operação, listados abaixo. Alterne entre os modos na interface do controlador ou clicando com o botão direito no controlador com uma chave de fenda. O modo de embalador (Packager) é útil para as pilhas minúsculas e pequenas de pó do [<ItemLink id="gregtech:gt.blockmachines:15563" showIcon="left" />](./electric_implosion_compressor.md) e para criar caixas de sucata. O modo de desembalador (Unpackager) é um bom recurso extra para reciclar certos itens, como capacitores antigos do [<ItemLink id="gregtech:gt.blockmachines:13106" showIcon="left" />](./lapotronic_supercapacitor.md).

- Embalador (Packager) - Executa APENAS receitas de embalador.
- Desembalador (Unpackager) - Executa APENAS receitas de desembalador.

A separação de entrada<FloatingImage src="gregtech:textures/gui/overlay_button/input_separation_on.png" wrap="inline" x={0} y={0} w={16} h={16} scaleX={3.0} scaleY={3.0} /> deve ser ativada no AWD para impedir que ingredientes SÓLIDOS em diferentes barramentos de entrada sejam usados na mesma receita, incluindo quaisquer esquemas. Isso significa que um único AWD com vários barramentos de entrada pode suportar vários esquemas diferentes simultaneamente. Só não se esqueça de manter o número mínimo de revestimentos do depósito de suprimentos.

### Melhorias de Velocidade pelo Revestimento de Tubo de Item

O AWD pode ser aprimorado usando Revestimentos de Tubo de Item de nível mais alto. O bônus de velocidade para cada Revestimento de Tubo de Item está listado abaixo.

| Revestimento de Tubo de Item | Velocidade |
| --- | --- |
| <ItemLink id="gregtech:gt.blockcasings11" showIcon="left" /> | 200% |
| <ItemLink id="gregtech:gt.blockcasings11:1" showIcon="left" /> | 300% |
| <ItemLink id="gregtech:gt.blockcasings11:2" showIcon="left" /> | 400% |
| <ItemLink id="gregtech:gt.blockcasings11:3" showIcon="left" /> | 500% |
| <ItemLink id="gregtech:gt.blockcasings11:4" showIcon="left" /> | 600% |
| <ItemLink id="gregtech:gt.blockcasings11:5" showIcon="left" /> | 700% |
| <ItemLink id="gregtech:gt.blockcasings11:6" showIcon="left" /> | 800% |
| <ItemLink id="gregtech:gt.blockcasings11:7" showIcon="left" /> | 900% |

## Referências

- [Wiki do GTNH: Amazon Warehousing Depot](https://wiki.gtnewhorizons.com/wiki/Amazon_Warehousing_Depot)