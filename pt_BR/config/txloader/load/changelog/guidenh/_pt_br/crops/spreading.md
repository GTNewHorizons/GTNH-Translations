---
navigation:
  title: Espalhamento de Cultivos
  parent: crops.md
  icon: cropsnh:cropSticks
categories:
- crops
author: Skorched
date: 2026-05-21
---

# Espalhamento de Cultivos
> [!NOTE]
> Esta página pressupõe que você já leu [Noções Básicas de Cultivos](basics.md), ou que já está familiarizado com os conceitos básicos dos cultivos e seus atributos
Digamos que você conseguiu o cultivo que deseja. Apenas um cultivo provavelmente não será suficiente, mas seria tedioso ter que melhorar os atributos dos seus cultivos centenas de vezes para formar uma plantação! Podemos aproveitar o <Color id="GREEN">Espalhamento de Cultivos</Color> para ajudar com isso.

Certo, pessoal, o professor saiu, então vamos soltar o vídeo!
<GameScene width="420" height="280" zoom={2.5} interactive={true}>
  <ImportStructure src="../assets/crops/spreading.snbt" />
  <ImportPonder src="../assets/crops/spreading.json" />
</GameScene>

# Explicações:
Para aqueles que não querem assistir ao vídeo, ou precisam de mais detalhes, aqui está a versão do livro didático:

## Espalhamento
Para espalhar um cultivo, deve haver uma Estaca de Cultivo cruzada (colocada duas vezes no mesmo lugar) adjacente, com um bloco de solo válido para o cultivo alvo embaixo. Se o cultivo tiver um requisito de subsolo, o bloco alvo do novo cultivo também deve ter isso. Você pode encontrar esses requisitos na página "Crops" do NEI:
<RecipeFor id="minecraft:log" input="cropsnh:genericSeed" float="left" wrap="square"/>
Se o cultivo puder crescer nessas estacas de cultivo adjacentes, ele tentará se espalhar, duplicando-se, para o outro conjunto de estacas de cultivo.

Os atributos do novo cultivo estarão na faixa de (-2:+4) se não for fertilizado, ou (+0:+4) se for fertilizado. Assim, se você começar com um único cultivo em um campo gerenciado de terra fertilizada, com tempo suficiente é garantido obter um cultivo com atributos máximos (31/31/31).
<br clear="all" />
## Ervas Daninhas
As ervas daninhas sempre tentarão crescer em <Color id="RED">***QUALQUER***</Color> estaca de cultivo, dupla ou não, se o solo não for tratado com Weed-Ex <ItemImage id="cropsnh:weedEX" /> As ervas daninhas são um problema, pois por sua vez se espalham para devorar sua plantação de cultivos e causam outros problemas, como...

## Doença
Ao contrário da implementação antiga, as ervas daninhas **não destroem** outros cultivos, mas em vez disso os deixam <Color id="RED">doentes</Color>. Cultivos doentes não podem fornecer saídas e devem ser curados usando <Color id="GREEN">Cura para Plantas</Color> <ItemImage id="cropsnh:plantCure" />