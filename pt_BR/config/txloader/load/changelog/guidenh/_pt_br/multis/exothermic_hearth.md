---
item_ids:
- gregtech:gt.blockmachines:15517
navigation:
  title: Lareira Exotérmica
  parent: multis.md
  icon: gregtech:gt.blockmachines:15517
categories:
- New Multiblocks
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Lareira Exotérmica
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15517" />
</GameScene>
A <Color id="GREEN">Lareira Exotérmica (Exothermic Hearth - ExH)</Color> é um multiblock de nível ZPM para fundição em massa de pós em lingotes, fabricação de lingotes cilíndricos de silício (silicon boules) e aquecimento de vários materiais. Ela substitui o antigo Mega Alto-Forno Elétrico (Mega Electric Blast Furnace). A <Color id="GREEN">ExH</Color> é uma melhoria direta em relação ao Alto-Forno Elétrico (Electric Blast Furnace) <ItemImage id="gregtech:gt.blockmachines:1000"/>, pois oferece até <Color id="RED">512</Color> paralelos, suporta <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> para overclocks intensos e tem <Color id="BLUE">pulos de nível (tier skips) ilimitados</Color>. Isso significa que ela pode executar qualquer receita independentemente do nível de tensão (voltage tier), contanto que haja energia e calor suficientes. O número de paralelos disponíveis aumenta lentamente até 512 durante a atividade e diminui de volta para 256 quando ociosa. Opcionalmente, ative o aquecimento por pirotéum (pyrotheum heating) na interface (GUI) do controlador para multiplicar por 6 a taxa de ganho de paralelos ao custo de 250-500 L/s de pirotéum incandescente (blazing pyrotheum). A <Color id="GREEN">ExH</Color> ganha um desconto de energia de 5% para cada 900K acima do requisito da receita e um overclock perfeito para cada 1,800K acima do requisito da receita. A ExH só supera o Volcanus <ItemImage id="gregtech:gt.blockmachines:963"/> se puder aproveitar totalmente seus 512 paralelos (4+ overclocks).
<br clear="all"/>

## Construção:
A <Color id="GREEN">ExH</Color> possui dois componentes por nível (tiered). As bobinas de aquecimento (heating coils) determinam o nível máximo das receitas, o desconto de energia e a quantidade de overclocks perfeitos. O vidro determina o nível máximo da escotilha de energia. Vidro de nível UMV remove todas as restrições. Barramentos/escotilhas podem substituir qualquer carcaça de lareira (hearth casing) em qualquer parte da estrutura, exceto a escotilha de silenciador (muffler hatch), que é limitada à carcaça central na camada superior da estrutura. Escotilhas de energia multi-ampere e a laser são suportadas, mas esta última exige vidro de nível UV no mínimo. Use o Projetor de Holograma de Estrutura Multiblock (Multiblock Structure Hologram Projector) para visualizar/construir a estrutura com os subcanais "coil" e "glass" para especificar o nível desses componentes. 
### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15517"/><ItemImage id="gregtech:gt.blockmachines:15517"/>
- 1,800-1,918 <ItemLink id="gregtech:gt.blockcasings14:3"/><ItemImage id="gregtech:gt.blockcasings14:3"/>
- 925 <ItemLink id="gregtech:gt.blockcasings:11"/><ItemImage id="gregtech:gt.blockcasings:11"/>
- 860 Bobina de Aquecimento (por nível) <ItemImage id="gregtech:gt.blockcasings5:11"/>
- 780 <ItemLink id="miscutils:gtplusplus.blockcasings.2:11"/><ItemImage id="miscutils:gtplusplus.blockcasings.2:11"/>
- 426 <ItemLink id="gregtech:gt.blockcasings8:10"/><ItemImage id="gregtech:gt.blockcasings8:10"/>
- 332 Vidro por Nível <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 308 <ItemLink id="gregtech:gt.blockcasings11:7"/><ItemImage id="gregtech:gt.blockcasings11:7"/>
- 280 <ItemLink id="miscutils:miscutils.blockcasings:14"/><ItemImage id="miscutils:miscutils.blockcasings:14"/>
- 131 <ItemLink id="gregtech:gt.blockcasings2:15"/><ItemImage id="gregtech:gt.blockcasings2:15"/>
- 56 <ItemLink id="gregtech:gt.blockframes:163"/><ItemImage id="gregtech:gt.blockframes:163"/>
- 1+ Escotilha de Energia (qualquer carcaça de lareira)<ItemImage id="gregtech:gt.blockmachines:40"/>
- 1 <ItemLink id="gregtech:gt.blockmachines:90"/> (qualquer carcaça de lareira)<ItemImage id="gregtech:gt.blockmachines:90"/>
- 1 Escotilha de Silenciador (qualquer carcaça de lareira)<ItemImage id="gregtech:gt.blockmachines:91"/>
- 0+ Barramento de Entrada (qualquer carcaça de lareira)<ItemImage id="gregtech:gt.blockmachines:70"/>
- 0+ Escotilha de Entrada (qualquer carcaça de lareira)<ItemImage id="gregtech:gt.blockmachines:70"/>
- 0+ Barramento de Saída (qualquer carcaça de lareira)<ItemImage id="gregtech:gt.blockmachines:80"/>
- 0+ Escotilha de Saída (qualquer carcaça de lareira)<ItemImage id="gregtech:gt.blockmachines:60"/>

### Compartilhamento de Paredes (Wallsharing):
As <Color id="GREEN">ExHs</Color> podem compartilhar cada uma de suas laterais para economizar carcaças e barramentos/escotilhas. Isso NÃO inclui nenhuma das bobinas de aquecimento nem o vidro. 
## Uso:
A <Color id="GREEN">ExH</Color> é uma melhoria direta em relação ao Alto-Forno Elétrico, pois oferece até 512 paralelos, suporta escotilhas de energia multi-ampere e a laser para overclocks intensos e tem pulos de nível ilimitados. Isso significa que ela pode executar qualquer receita independentemente do nível de tensão, contanto que haja energia e calor suficientes. Por exemplo, uma escotilha de energia a laser ZPM de 256A pode executar receitas UIV se a capacidade térmica for alta o suficiente. O nível do vidro limita apenas o nível de tensão da escotilha de energia, e NÃO o nível de tensão das receitas.

O número de paralelos disponíveis aumenta lentamente até 512 durante a atividade e diminui de volta para 256 quando ociosa, conforme visto abaixo. Leva 30 minutos de atividade contínua para atingir o máximo de 512 paralelos, mas apenas 4 minutos e 16 segundos para perder tudo. Opcionalmente, ative o aquecimento por pirotéum na interface do controlador para multiplicar por 6 a taxa de ganho de paralelos ao custo de 250-500 L/s de pirotéum incandescente. A taxa de consumo escala linearmente com o número de paralelos adicionais, mas permite que a ExH atinja o máximo de 512 paralelos em apenas 5 minutos. Ficar sem pirotéum incandescente enquanto o aquecimento por pirotéum está ativado faz com que a máquina desligue imediatamente e apague (void) a receita atual.

- +0.711 paralelos a cada 5 segundos enquanto ativa (aquecimento por pirotéum desativado), 30 minutos até o máximo
- +4.267 paralelos a cada 5 segundos enquanto ativa (aquecimento por pirotéum ativado), 5 minutos até o máximo
- -1 paralelo por segundo enquanto ociosa, 4.26 minutos até o mínimo

## Capacidade Térmica
Por fim, a <Color id="GREEN">ExH</Color> ganha um desconto de energia de 5% para cada 900K acima do requisito da receita e um overclock perfeito para cada 1,800K acima do requisito da receita. Há também um bônus de calor de +100K para cada nível de tensão acima de MV.