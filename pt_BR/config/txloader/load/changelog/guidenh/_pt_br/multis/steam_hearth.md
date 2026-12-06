---
item_ids:
- gregtech:gt.blockmachines:31087
navigation:
  title: Lareira a Vapor
  parent: multis.md
  icon: gregtech:gt.blockmachines:31087
categories:
- New Multiblocks
author: Skorched
date: 2026-05-25
---

# Lareira a Vapor
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31087" />
</GameScene>
A <Color id="GREEN">Lareira a Vapor (Steam Hearth)</Color> é um multiblock de nível a Vapor (Steam tier) para fundir (smelting), assar em alto-forno (blasting) e defumar (smoking) matérias-primas. A <Color id="GREEN">Lareira a Vapor</Color> é uma melhoria direta em relação à fornalha a vapor de bloco único (singleblock steam furnace), pois funciona a 125% de velocidade, usa apenas 62.5% do vapor normalmente exigido e oferece 8 paralelos. Há dois níveis da máquina: básico (T1) e alta pressão (T2). Assim como nos outros multiblocks da era do vapor (steam-age), a versão de alta pressão consome o dobro da quantidade de vapor para funcionar duas vezes mais rápido. Há também três modos para escolher. O modo <Color id="GREEN">Fundição (Smelting)</Color> padrão pode processar qualquer receita sem restrições ou benefícios adicionais. O modo <Color id="RED">Alto-Forno (Blasting)</Color> restringe a máquina a minérios/metais em troca do dobro da velocidade e do consumo de vapor. O modo <Color id="BLUE">Defumação (Smoking)</Color> restringe a máquina a itens alimentícios em troca do dobro da velocidade e do consumo de vapor. A <Color id="GREEN">Lareira a Vapor</Color> é substituída pela <ItemLink id="gregtech:gt.blockmachines:1003"/> <ItemImage id="gregtech:gt.blockmachines:1003"/> em HV. 
<br clear="all"/>

## Construção:
A única diferença estrutural entre a Lareira a Vapor básica e a de alta pressão é o material das carcaças. O vapor só é aceito por meio de uma <ItemLink id="gregtech:gt.blockmachines:31040" /> <ItemImage id="gregtech:gt.blockmachines:31040" /> (NÃO uma escotilha de entrada / input hatch), assim como em outros multiblocks de nível a vapor. Os barramentos de entrada e saída de vapor (steam input and output bus) não enviam nem puxam automaticamente de inventários adjacentes e, portanto, exigem funis (hoppers), conduítes de itens do EnderIO ou módulos de esteira (conveyor modules) para automação. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura, onde a quantidade de projetores segurados em uma única pilha determina o nível da máquina (1=Básico, 2=Alta Pressão).

Assumindo que as chapas (plates) sejam feitas em um <ItemLink id="gregtech:gt.blockmachines:112" /> <ItemImage id="gregtech:gt.blockmachines:112" /> e as hastes (rods) sejam feitas com uma lima (file), uma <Color id="GREEN">Lareira a Vapor</Color> básica (com as escotilhas e barramentos necessários) exige 395 lingotes de bronze e 9 blocos de tijolo para ser construída. Uma <Color id="GREEN">Lareira a Vapor</Color> de alta pressão exige 359 lingotes de aço, 63 lingotes de bronze e 3 blocos de tijolo para ser construída. 
### Requer:
<Row gap="20" alignItems="center">
<Column gap="8" alignItems="center">
__Básico (T1) Requer:__
- 1 <ItemLink id="gregtech:gt.blockmachines:31087" /><ItemImage id="gregtech:gt.blockmachines:31087" />
- 2-6 <ItemLink id="gregtech:gt.blockcasings:10" /><ItemImage id="gregtech:gt.blockcasings:10" />
- 4 <ItemLink id="gregtech:gt.blockcasings2:2" /><ItemImage id="gregtech:gt.blockcasings2:2" />
- 4 <ItemLink id="gregtech:gt.blockcasings2:12" /><ItemImage id="gregtech:gt.blockcasings2:12" />
- 3 <ItemLink id="gregtech:gt.blockcasings3:13" /><ItemImage id="gregtech:gt.blockcasings3:13"/>
- 1+ <ItemLink id="gregtech:gt.blockmachines:31040"/><ItemImage id="gregtech:gt.blockmachines:31040"/>
- 1+ <ItemLink id="gregtech:gt.blockmachines:31046" /><ItemImage id="gregtech:gt.blockmachines:31046"/>
- 1+ <ItemLink id="gregtech:gt.blockmachines:31047" /><ItemImage id="gregtech:gt.blockmachines:31047"/>
</Column>
<Column gap="8" alignItems="center">
__Alta Pressão (T2) Requer:__
- 1 <ItemLink id="gregtech:gt.blockmachines:31087" /><ItemImage id="gregtech:gt.blockmachines:31087" />
- 2-6 <ItemLink id="gregtech:gt.blockcasings2" /><ItemImage id="gregtech:gt.blockcasings2" />
- 4 <ItemLink id="gregtech:gt.blockcasings2:3" /><ItemImage id="gregtech:gt.blockcasings2:3" />
- 4 <ItemLink id="gregtech:gt.blockcasings2:13" /><ItemImage id="gregtech:gt.blockcasings2:13" />
- 3 <ItemLink id="gregtech:gt.blockcasings3:14" /><ItemImage id="gregtech:gt.blockcasings3:14"/>
- 1+ <ItemLink id="gregtech:gt.blockmachines:31040"/><ItemImage id="gregtech:gt.blockmachines:31040"/>
- 1+ <ItemLink id="gregtech:gt.blockmachines:31046" /><ItemImage id="gregtech:gt.blockmachines:31046"/>
- 1+ <ItemLink id="gregtech:gt.blockmachines:31047" /><ItemImage id="gregtech:gt.blockmachines:31047"/>
</Column>
</Row>

### Compartilhamento de Paredes (Wallsharing):
As <Color id="GREEN">Lareiras a Vapor</Color> podem compartilhar cada uma de suas laterais para economizar carcaças e barramentos/escotilhas. Isso é altamente recomendado porque economiza uma quantidade significativa de bronze e aço. O compartilhamento também funciona com outros multiblocks de nível a vapor que usam o mesmo tipo de carcaça. 

## Uso:
A <Color id="GREEN">Lareira a Vapor</Color> é uma melhoria direta em relação à fornalha a vapor de bloco único, pois funciona a <Color id="GREEN">125%</Color> de velocidade, usa apenas <Color id="BLUE">62.5%</Color> do vapor normalmente exigido e oferece <Color id="RED">8</Color> paralelos. Atualizar para alta pressão (T2) dobra tanto a velocidade de processamento quanto o consumo de vapor, como visto na tabela a seguir. Espere usar a <Color id="GREEN">Lareira a Vapor</Color> até HV por conta de seus grandes bônus em relação às máquinas de bloco único.

A <Color id="GREEN">Lareira a Vapor</Color> tem três modos exclusivos, listados abaixo, para aumentar ainda mais a vazão da máquina especializando-se em receitas específicas. Note que esses modos imitam a fornalha padrão (vanilla furnace), o alto-forno (blast furnace) e o defumador (smoker). Alterne os modos na interface (GUI) do controlador ou usando uma chave de fenda (screwdriver) no controlador.

- <Color id="GREEN">Fundição (Smelting)</Color> - Sem restrições ou benefícios adicionais. O modo universal padrão.
- <Color id="RED">Alto-Forno (Blasting)</Color> - Restrito a minérios/metais em troca do dobro da velocidade e do consumo de vapor.
- <Color id="BLUE">Defumação (Smoking)</Color> - Restrito a alimentos crus em troca do dobro da velocidade e do consumo de vapor.

As tabelas a seguir resumem o consumo de vapor e a velocidade para ambos os níveis da <Color id="GREEN">Lareira a Vapor</Color> e os três modos diferentes. Como referência, uma fornalha padrão funde 0.10 itens por segundo e um alto-forno/defumador padrão funde 0.20 itens por segundo. 
### __Básico (T1)__
|  | <Color id="GREEN">Fundição (Smelting)</Color> | <Color id="RED">Alto-Forno (Blasting)</Color> | <Color id="BLUE">Defumação (Smoking)</Color> |
| --------------- | --------------- | --------------- | --------------- |
| Vapor Máx. | 800 L/s | 1,600 L/s | 1,600 L/s |
| Velocidade Máx. | 0.78 Itens/s | 1.54 Itens/s | 1.54 Itens/s |

### __Alta Pressão (T2)__

|  | <Color id="GREEN">Fundição (Smelting)</Color> | <Color id="RED">Alto-Forno (Blasting)</Color> | <Color id="BLUE">Defumação (Smoking)</Color> |
| --------------- | --------------- | --------------- | --------------- |
| Vapor Máx. | 1,600 L/s | 3,200 L/s | 3,200 L/s |
| Velocidade Máx. | 1.54 Itens/s | 3.08 Itens/s | 3.08 Itens/s |