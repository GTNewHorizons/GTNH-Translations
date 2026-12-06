---
item_ids:
- gregtech:gt.blockmachines:15545
navigation:
  title: Fazenda de Algas
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15545
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Fazenda de Algas

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15545"/>
</GameScene>
A <Color id="GREEN">Fazenda de Algas</Color> é um multibloco de nível MV para cultivar diferentes tipos de algas. A <Color id="GREEN">Fazenda de Algas</Color> não exige outras entradas além de energia para funcionar e não produz poluição. A duração de cada iteração e o tipo/quantidade de algas produzidas dependem do nível da escotilha de energia. Muitas saídas não são garantidas e têm 90% de chance de serem produzidas. Opcionalmente, forneça composto através de um barramento de entrada para aumentar o nível da máquina em um. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Vidro por Nível: Agora é um requisito da estrutura — o vidro UMV desbloqueia todos os níveis acima
> - Energia: A estrutura agora __EXIGE ENERGIA__
> - Velocidade: A velocidade e as quantidades de saída por iteração agora dependem da energia em vez das carcaças de máquina na estrutura

## Construção
A <Color id="GREEN">Fazenda de Algas</Color> tem um componente por nível. O vidro determina o nível máximo da escotilha de energia. O vidro de nível UMV remove todas as restrições. Barramentos/escotilhas podem substituir qualquer carcaça de algas em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Amp e a Laser</Color> não são suportadas e só pode haver UMA escotilha de energia comum. A água é um custo único para preparar a máquina e é inserida na estrutura através de uma escotilha de reservatório ou escotilha de entrada. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/> <ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro. 

### Compartilhamento de Paredes
As <Color id="GREEN">Fazendas de Algas</Color> podem compartilhar cada um de seus lados para economizar carcaças, vidro e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
A <Color id="GREEN">Fazenda de Algas</Color> não exige outras entradas além de energia para funcionar e não produz poluição. A duração de cada iteração e o tipo/quantidade de algas produzidas dependem do nível da escotilha de energia. Muitas saídas não são garantidas e têm 90% de chance de serem produzidas. Por exemplo, uma Fazenda de Algas HV sempre produz 1 alga marrom e, em 90% das vezes, produz mais 4, totalizando 5 por iteração e uma média de 0,066 por segundo.

Observe o escalonamento aprimorado para LuV e acima. A duração da receita é reduzida pela metade a cada nível em vez de ser reduzida em 10 segundos, o que aumenta drasticamente a média de algas produzidas. O último nível é atualmente inobtenível porque não existem escotilhas de energia fabricáveis acima de UXV. 

Opcionalmente, o composto do GT++ pode ser fornecido através de um barramento de entrada para aumentar artificialmente o nível da máquina em um. Uma Fazenda de Algas MV, por exemplo, poderia produzir algas marrons e ter a duração de sua receita reduzida de 80s para 70s. A quantidade de composto necessária por operação dobra a cada nível, até o máximo de 128.

As próprias algas são usadas principalmente na Planta Química da ExxonMobil <ItemImage id="gregtech:gt.blockmachines:998"/> como uma alternativa renovável para metano, ácido sulfúrico, etileno e amônia. As algas marrons também são usadas para fazer cloreto de lítio para fundir lingotes de MAR-Ce-M200 e as algas vermelhas são usadas para fazer fragmentos de prismarinho.