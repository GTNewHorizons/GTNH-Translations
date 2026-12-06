---
item_ids:
- gregtech:gt.blockmachines:15541
navigation:
  title: Simulador de Crescimento de Árvores
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15541
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Simulador de Crescimento de Árvores

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15541"/>
</GameScene>
O <Color id="GREEN">Simulador de Crescimento de Árvores (SCA)</Color> é um multibloco de nível IV para cultivar e colher árvores automaticamente de forma digital. O <Color id="GREEN">SCA</Color> é uma melhoria direta da Estação Agrícola do EnderIO <ItemImage id="EnderIO:blockFarmStation"/> ou do Gerenciador de Plantações <ItemImage id="gregtech:gt.blockmachines:28001"/> porque é significativamente mais rápido e eficiente. As árvores também não são colocadas fisicamente no mundo para evitar lag. O <Color id="GREEN">SCA</Color> exige apenas uma muda no controlador, uma Ferramenta GregTech específica no barramento de entrada para definir o que colher e energia. Serras produzem troncos, cortadores de galhos produzem mudas, tesouras produzem folhas e facas produzem frutas. Algumas árvores produzem naturalmente mais recursos do que outras. A duração da receita é fixa em 5 segundos, mas mais energia e ferramentas melhores podem multiplicar significativamente a quantidade de saídas por iteração. 
<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Novas Vantagens Estruturais: Madeira e folhas serão colocadas automaticamente, então você não precisa se preocupar; a terra se converterá em grama

## Construção
O <Color id="GREEN">SCA</Color> não possui componentes divididos por nível. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. Barramentos de entrada de estoque e barramentos de entrada de criação não são suportados. Escotilhas de energia multi-ampere e a laser também não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Os troncos de carvalho e folhas são gerados gratuitamente assim que a estrutura é formada e, portanto, NÃO precisam ser colocados manualmente. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15541"/><ItemImage id="gregtech:gt.blockmachines:15541"/>
- 60 <ItemLink id="gregtech:gt.blockframes:305"/><ItemImage id="gregtech:gt.blockframes:305"/>
- 57 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 45-55 <ItemLink id="miscutils:gtplusplus.blockcasings.2:15"/><ItemImage id="miscutils:gtplusplus.blockcasings.2:15"/>
- 25 Terra <ItemImage id="minecraft:dirt"/> / Grama <ItemImage id="minecraft:grass"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
Os <Color id="GREEN">SCAs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura, vidro e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">SCA</Color> é uma melhoria direta da Estação Agrícola do EnderIO ou do Gerenciador de Plantações porque é significativamente mais rápido e eficiente no cultivo e na colheita de árvores. A duração da receita é fixa em 5 segundos, mas há um multiplicador de saída baseado no nível da escotilha de energia para escalar a produção. As saídas base variam de acordo com o tipo de árvore cultivada, embora geralmente sejam 5 troncos, 5 mudas, 2 folhas e 2 frutas.

### Multiplicador:
| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| -------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 5 | 9 | 17 | 29 | 45 | 65 | 89 | 117 | 149 | 185 | 225 | 269 | 317 | 369 | 425 |


A ferramenta no barramento de entrada determina a saída específica que o <Color id="GREEN">SCA</Color> produz. Pode haver várias ferramentas e até tipos diferentes no mesmo barramento de entrada para coletar múltiplas saídas simultaneamente. Algumas ferramentas são melhores que outras e aplicam um segundo multiplicador na saída. A lista de ferramentas suportadas e seus multiplicadores está listada abaixo. Ferramentas elétricas que ficam sem energia são enviadas para o barramento de saída para retirada.

- Troncos - Serra (x1), Serra Circular (x2), Motosserra (x4)
- Mudas - Cortador de Galhos (x1), Enxertador (x4)
- Folhas - Tesoura de Poda (x1), Cortador de Fios (x2), Tesoura Automática (x4)
- Frutas - Faca (x1)

## Automação
O desafio de usar o <Color id="GREEN">SCA</Color> de forma eficaz é separar quaisquer ferramentas elétricas do restante dos produtos, recarregá-las e inseri-las de volta na máquina. Os métodos do GregTech para carregar ferramentas (buffers de bateria, turbo carregadores etc.) não deixam seus conteúdos disponíveis para extração e, portanto, não podem ser usados para automação.

Como alternativa, use várias ferramentas não elétricas com durabilidade muito alta. Elas podem produzir menos recursos, mas quase nunca precisam ser substituídas. Oriharukon, oricalco e dracônio são boas opções. Mesmo várias ferramentas elétricas não precisam ser recarregadas com muita frequência. 

Os métodos de automação são um pouco complexos para serem exibidos facilmente aqui, então sinta-se à vontade para acessar [A Wiki](https://wiki.gtnewhorizons.com/wiki/Tree_Growth_Simulator) para obter mais informações