---
item_ids:
- gregtech:gt.blockmachines:15557
navigation:
  title: Caldeira Térmica
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15557
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Caldeira Térmica

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15557"/>
</GameScene>
A <Color id="GREEN">Caldeira Térmica</Color> é um multibloco de nível IV que evapora água em vapor usando o calor de lava, lava pahoehoe, refrigerante quente ou sal solar quente. Ela também coleta alguns subprodutos da lava ou lava pahoehoe, mas apenas se houver um filtro de lava dentro do controlador. A <Color id="GREEN">Caldeira Térmica</Color> não consome energia nem combustível, mas ainda corre o risco de explodir se não for abastecida com água suficiente. Todas as quatro receitas de fluido quente são fixas, portanto não há flexibilidade nas taxas de entrada/saída. 100% do fluido quente é reciclado de volta para seu equivalente mais frio o tempo todo, e 100% do vapor é reciclado de volta em água destilada pelas [Turbinas a Vapor Grandes](./large_steam_turbine.md) na eficiência máxima — formando um sistema de ciclo fechado sustentável. Como alternativa, use uma escotilha de reservatório de água como entrada e anule qualquer excesso de água destilada. A <Color id="GREEN">Caldeira Térmica</Color> é substituída pelo Trocador de Calor Extremo <ItemImage id="gregtech:gt.blockmachines:32017"/> e pelo Whakawhiti Wera XL <ItemImage id="gregtech:gt.blockmachines:31079"/> em LuV, mas apenas em termos de vazão de vapor.

A <Color id="GREEN">Caldeira Térmica</Color> é muito semelhante ao Trocador de Calor Grande (LHE) <ItemImage id="gregtech:gt.blockmachines:1154"/> A diferença é que o LHE tem uma vazão maior, não gera subprodutos, usa apenas água destilada e não aceita lava pahoehoe. Em outras palavras, use a <Color id="GREEN">Caldeira Térmica</Color> para recursos como tântalo, tungstato ou ouro e o LHE para energia.

[Planejador de Energia do GTNH](https://docs.google.com/spreadsheets/d/1KDitUw4xMIhlRBaEzPe62n_0hlhH37H9E1voBPCXKN4/edit)
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura deste multibloco mudou; as mecânicas permanecem as mesmas

## Construção
A <Color id="GREEN">Caldeira Térmica</Color> não possui componentes divididos por nível. A escotilha de manutenção e a escotilha de silenciador podem substituir qualquer carcaça de contenção térmica em qualquer lugar da estrutura. As escotilhas de entrada e saída podem substituir qualquer carcaça de processamento térmico ou carcaça de máquina de aço de tungstênio robusta em qualquer lugar da estrutura — elas não precisam ser divididas igualmente entre elas nem organizadas de nenhuma maneira específica. É altamente recomendável usar uma escotilha de reservatório para sempre fornecer água suficiente, mas caso contrário, o fluido quente e a água podem entrar pela mesma escotilha de entrada, assim como o fluido frio e o vapor podem sair da máquina pela mesma escotilha de saída. Não há escotilha de energia porque a máquina não consome energia. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15557"/><ItemImage id="gregtech:gt.blockmachines:15557"/>
- 20-25 <ItemLink id="miscutils:gtplusplus.blockcasings.2:11"/><ItemImage id="miscutils:gtplusplus.blockcasings.2:11"/>
- 10-17 <ItemLink id="gregtech:gt.blockcasings4"/><ItemImage id="gregtech:gt.blockcasings4"/>
- 10-17 <ItemLink id="miscutils:gtplusplus.blockcasings.2"/><ItemImage id="miscutils:gtplusplus.blockcasings.2"/>
- 16 <ItemLink id="miscutils:blockFrameGtMaragingSteel350"/><ItemImage id="miscutils:blockFrameGtMaragingSteel350"/>
- 6 <ItemLink id="gregtech:gt.blockcasings2:15"/><ItemImage id="gregtech:gt.blockcasings2:15"/>
- 6 <ItemLink id="gregtech:gt.blockcasings2:12"/><ItemImage id="gregtech:gt.blockcasings2:12"/>
- 1 Escotilha de Manutenção (qualquer carcaça de contenção térmica) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça de contenção térmica) <ItemImage id="gregtech:gt.blockmachines:91" />
- 1+ Escotilha de Entrada (qualquer carcaça de processamento térmico ou de máquina de aço de tungstênio) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça de processamento térmico ou de máquina de aço de tungstênio) <ItemImage id="gregtech:gt.blockmachines:80" />
- 1+ Escotilha de Saída (qualquer carcaça de processamento térmico ou de máquina de aço de tungstênio) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">Caldeiras Térmicas</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. As taxas de entrada/saída são todas fixas, então não há problema em compartilhar escotilhas de entrada ou saída. Certifique-se de que todas as <Color id="GREEN">Caldeiras Térmicas</Color> ainda recebam água suficiente e que a escotilha de saída seja grande o suficiente para suportar a saída combinada de vapor (LV+ para 10.000 L/t de Vapor SH). 

## Uso
A <Color id="GREEN">Caldeira Térmica</Color> evapora água em vapor com o calor de lava, lava pahoehoe, refrigerante quente ou sal solar quente. Água destilada também funciona, se necessário. A <Color id="GREEN">Caldeira Térmica</Color> não consome energia, mas explode se funcionar por mais de 10 segundos sem água. É perfeitamente seguro adicionar água ou quebrar o controlador enquanto ela estiver funcionando ativamente. Vapor NÃO é produzido sem água.

A <Color id="GREEN">Caldeira Térmica</Color> possui seu próprio valor de eficiência que é diretamente proporcional à taxa de saída de vapor e, portanto, à quantidade de água destilada reciclada de volta para a máquina em um sistema de ciclo fechado. A eficiência da <Color id="GREEN">Caldeira Térmica</Color> aumenta linearmente enquanto a máquina está ativa e retorna quase imediatamente a 0% enquanto está ociosa. Leva aproximadamente 42 segundos para atingir a eficiência máxima, portanto é muito importante manter um fornecimento constante de fluido quente. Problemas de manutenção reduzem a eficiência máxima em 10% cada.

## Troca de Calor
A <Color id="GREEN">Caldeira Térmica</Color> converte fluido quente em sua versão mais fria e água em vapor uma vez por segundo. O tipo de vapor produzido depende estritamente do tipo de fluido quente e não muda com base na taxa de entrada, pois todos são valores fixos. A entrada excedente NÃO é consumida.

## Subprodutos
A <Color id="GREEN">Caldeira Térmica</Color> é usada principalmente para gerar subprodutos a partir de lava ou lava pahoehoe. Além da obsidiana, os subprodutos exigem um filtro de lava dentro do controlador para sequer terem chance de serem produzidos. Os filtros de lava começam com 100 pontos de durabilidade e têm uma chance de 1/30 de perder um ponto a cada operação. Isso significa que a vida útil média de um filtro de lava é de 3.000 operações ou 50 minutos. Refrigerante quente e sal solar quente não produzem nenhum subproduto e, portanto, não têm utilidade para um filtro de lava. O vapor ainda é produzido independentemente de haver um filtro de lava presente ou não. 

Fontes de lava incluem Urnas de Chama Eterna <ItemImage id="ThaumicExploration:everburnUrn"/>, Plataformas de Perfuração de Fluidos em Ross128b <ItemImage id="gtneioreplugin:blockDimensionDisplay_Rb"/> ou fósforo de favos ferventes <ItemImage id="Forestry:beeCombs:2"/>. Dessas três opções, a Urna de Chama Eterna é a melhor porque não requer energia e pode ser colocada junto à <Color id="GREEN">Caldeira Térmica</Color>.

## Energia
Embora não seja seu propósito principal, o vapor produzido pela <Color id="GREEN">Caldeira Térmica</Color> é usado para gerar energia com uma série de [Turbinas a Vapor Grandes](./large_steam_turbine.md) na ordem listada abaixo. Ambos os tipos de vapor têm a mesma proporção de conversão, de modo que a saída de uma pode alimentar diretamente a entrada da próxima. Na eficiência máxima, 100% do vapor é reciclado de volta em água destilada — formando um sistema de ciclo fechado sustentável. Mais tarde, as variantes Turbo XL de cada uma podem ser usadas em seu lugar. O vapor SH gera 2x mais EU do que o vapor comum na mesma taxa de fluxo ideal.

- A Turbina a Vapor de Alta Pressão Grande gera energia a partir de vapor SH e o converte em vapor comum na proporção de 1:1.
- A Turbina a Vapor Grande gera energia a partir de vapor comum e o converte em água destilada na proporção de 160:1.

Se a vazão de vapor for muito alta para válvulas de vapor ou tubos de fluido, use túneis P2P de fluido em vez disso. Eles não têm limite de transferência e distribuem uniformemente todos os fluidos entre todas as conexões de saída.