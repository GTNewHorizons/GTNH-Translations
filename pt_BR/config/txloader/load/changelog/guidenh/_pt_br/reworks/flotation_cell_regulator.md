---
item_ids:
- gregtech:gt.blockmachines:15560
navigation:
  title: Regulador de Célula de Flotação
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15560
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Regulador de Célula de Flotação

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15560"/>
</GameScene>
O <Color id="GREEN">Regulador de Célula de Flotação (FCR)</Color> é um multibloco de nível LuV para produzir espumas metálicas a partir de minério moído, óleo de pinho e pó de xantato de etila. As espumas metálicas são então enviadas para um forno a vácuo ou Utupu-Tanuri <ItemImage id="gregtech:gt.blockmachines:995"/> para obter seus compostos de metais raros. O <Color id="GREEN">FCR</Color> só pode processar um tipo de material, pois a máquina se bloqueia permanentemente na primeira receita que executa, mas escala bem com seus overclocks perfeitos. 
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura deste multibloco mudou; as mecânicas permanecem as mesmas

## Construção
O <Color id="GREEN">FCR</Color> não possui componentes divididos por nível. Barramentos/escotilhas podem substituir qualquer carcaça reforçada com inconel na camada inferior da estrutura. Escotilhas de energia multi-ampere e a laser não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. A água é gerada gratuitamente assim que a estrutura é formada e, portanto, NÃO precisa ser colocada manualmente. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15560"/><ItemImage id="gregtech:gt.blockmachines:15560"/>
- 90-121 <ItemLink id="miscutils:gtplusplus.blockcasings.3:1"/><ItemImage id="miscutils:gtplusplus.blockcasings.3:1"/>
- 31 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.1:9"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.1:9"/>
- 20 <ItemLink id="miscutils:blockFrameGtStaballoy"/><ItemImage id="miscutils:blockFrameGtStaballoy"/>
- 8 <ItemLink id="miscutils:blockFrameGtInconel690"/><ItemImage id="miscutils:blockFrameGtInconel690"/>
- 1+ Escotilha de Energia (qualquer carcaça inferior) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça inferior) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0+ Barramento de Entrada (qualquer carcaça inferior) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça inferior) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Escotilha de Saída (qualquer carcaça inferior) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
Os <Color id="GREEN">FCRs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">FCR</Color> é usado exclusivamente para produzir espumas metálicas a partir de minério moído, óleo de pinho e pó de xantato de etila. As espumas metálicas são então enviadas para um forno a vácuo ou Utupu-Tanuri para obter seus compostos de metais raros. Óleo de pinho e pó de xantato de etila são ambos produzidos na Planta Química ExxonMobil <ItemImage id="gregtech:gt.blockmachines:998"/>. As receitas deles não entram em conflito, portanto podem ser feitas na mesma máquina. A espuma de esfalerita é altamente valiosa para pó de índio, a espuma de monazita é altamente valiosa para pó de lantânio/lutécio e a espuma de netherrack é obrigatória na Linha da Netherita.

O <Color id="GREEN">FCR</Color> só pode processar um tipo de material, pois a máquina se bloqueia permanentemente na primeira receita que executa. Nem mesmo quebrar o controlador a reinicia. Esse comportamento é semelhante ao da Linha de Montagem de Circuitos <ItemImage id="gregtech:gt.blockmachines:12735"/>, exceto que não exige nenhum molde (imprint).