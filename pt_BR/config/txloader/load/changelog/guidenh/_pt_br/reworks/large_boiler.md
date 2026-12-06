---
item_ids:
- gregtech:gt.blockmachines:15529
- gregtech:gt.blockmachines:15530
- gregtech:gt.blockmachines:15531
- gregtech:gt.blockmachines:15532
navigation:
  title: Caldeira Grande
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15529
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Caldeira Grande

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15529"/>
</GameScene>
A <Color id="GREEN">Caldeira Grande</Color> é um multibloco de nível MV para queimar combustíveis inflamáveis a fim de evaporar água em vapor ou vapor superaquecido. Existem quatro níveis da Caldeira Grande para aprimorar ainda mais sua eficiência e vazão à medida que materiais melhores são desbloqueados. Combustíveis de maior densidade não apenas queimam por mais tempo, mas também recebem ticks de bônus proporcionais ao seu tempo total de queima. As caldeiras podem aceitar tanto combustíveis sólidos quanto fluidos, concedendo um aumento de 25% na saída. A <Color id="GREEN">Caldeira Grande</Color> acaba substituindo a Caldeira do Railcraft <ItemImage id="Railcraft:machine.beta:5"/>, mas a versão de bronze possui uma vazão máxima ligeiramente menor. 

[Planejador de Energia do GTNH](https://docs.google.com/spreadsheets/d/1KDitUw4xMIhlRBaEzPe62n_0hlhH37H9E1voBPCXKN4/edit)
<br clear="all"/>

> [!NOTE]
> As alterações em relação às caldeiras anteriores são as seguintes (além da nova estrutura):
> - Saída base aumentada em 20%
> - Removida a redução de 25% no tempo de queima de combustíveis diesel
> - Pode consumir sólido e fluido ao mesmo tempo para um bônus de 25%
> - Adicionados combustíveis diesel de alta densidade aos combustíveis aceitos
> - Alterada a fórmula de bônus para $$\log(\text{Burn Time} \div 16,000) \times 0.025$$
> - As caldeiras agora perdem eficiência a 0,2% por segundo quando desligadas

## Construção
A <Color id="GREEN">Caldeira Grande</Color> está disponível em quatro níveis, mas a única diferença estrutural entre eles é o tipo de carcaças e o próprio controlador. As escotilhas de entrada e saída são limitadas às carcaças de tubo em qualquer lugar da estrutura, enquanto os barramentos/escotilhas restantes são limitados às carcaças comuns em qualquer lugar da estrutura. Não há escotilha de energia porque ela não consome energia. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.

Assumindo que as placas sejam feitas em uma máquina de dobramento e as hastes sejam feitas com uma lima, uma Caldeira Grande de Bronze <ItemImage id="gregtech:gt.blockmachines:15529"/> exige 382 lingotes de bronze e 33 blocos de tijolos para ser construída, mas substituir as duas últimas carcaças de tubo por escotilhas de entrada ULV reduz o total para 342 lingotes de bronze. Uma Caldeira Grande de Aço <ItemImage id="gregtech:gt.blockmachines:15530"/> exige 362 lingotes de aço para ser construída se as hastes forem feitas em uma extrusora e as duas últimas carcaças de tubo forem substituídas por escotilhas de entrada ULV. 

### Requer:
- 1 Caldeira Grande (Controlador por nível) <ItemImage id="gregtech:gt.blockmachines:15529"/>
- 24-36 Carcaça de Máquina (por Nível) <ItemImage id="gregtech:gt.blockcasings:10"/>
- 3-11 Carcaça de Fornalha (por Nível) <ItemImage id="gregtech:gt.blockcasings3:13"/>
- 0-2 Carcaça de Tubo (por Nível) <ItemImage id="gregtech:gt.blockcasings2:12"/>
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 1+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">Caldeiras Grandes</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Isso inclui o barramento/escotilha de entrada para combustível e água, bem como a escotilha de saída para vapor, caso seja grande o suficiente para suportar a saída combinada de todas as máquinas compartilhadas. 

## Uso
A <Color id="GREEN">Caldeira Grande</Color> queima combustíveis inflamáveis para evaporar água em vapor ou vapor superaquecido (SH). Combustíveis de maior densidade naturalmente queimam por mais tempo, mas também recebem ticks de bônus proporcionais ao seu tempo total de queima. Combustíveis sólidos com menos de 400 de tempo de queima não são permitidos na Caldeira Grande de Bronze e combustíveis sólidos com menos de 1.000 de tempo de queima não são permitidos na Caldeira Grande de Aço. Super combustível sólido e super combustível sólido mágico são os únicos combustíveis permitidos na Caldeira Grande de Titânio ou na Caldeira Grande de Aço de Tungstênio.

As <Color id="GREEN">Caldeiras Grandes</Color> perdem eficiência a uma taxa de 0,2% por segundo quando não estão funcionando, portanto, buscar um alto tempo de atividade é ideal. Combustíveis com longo tempo de queima recebem um bônus com base na seguinte fórmula:

<Latex formula="\text{Time Bonus} = \log (\text{Burn Time} \div 16,000) \times 0.025"/>

A taxa em que a água é consumida e a taxa na qual o vapor é produzido são fixas com base no nível da máquina. No entanto, a Caldeira Grande de Bronze <ItemImage id="gregtech:gt.blockmachines:15529"/> e a Caldeira Grande de Aço <ItemImage id="gregtech:gt.blockmachines:15530"/> produzem vapor comum, enquanto a Caldeira Grande de Titânio <ItemImage id="gregtech:gt.blockmachines:15531"/> e a Caldeira Grande de Aço de Tungstênio <ItemImage id="gregtech:gt.blockmachines:15532"/> produzem vapor superaquecido (SH). Água destilada pode ser usada no lugar da água comum ao retornar a saída da [Turbina a Vapor Grande](large_steam_turbine.md)<ItemImage id="gregtech:gt.blockmachines:15524"/> de volta para a Caldeira Grande. Problemas de manutenção reduzem a quantidade de vapor produzido em 10% cada.

Opcionalmente, um circuito programado pode ser colocado dentro do controlador para reduzir a saída total de vapor em 1.000 L/s por valor. Por exemplo, um circuito programado de 3 reduz a saída de vapor em 3.000 L/s. Isso raramente é útil, pois mais vapor sempre produz mais energia na LST, mesmo que esteja acima da taxa de fluxo ideal da turbina. 

| Caldeira Grande | Nível | Água | Vapor |
| --------------- | --------------- | --------------- | --------------- |
| Bronze | MV | 5,00 L/t | 800 L/t |
| Aço | HV | 12,50 L/t | 2.000 L/t |
| Titânio | EV | 16,67 L/t | 2.666 L/t (SH) |
| Aço de Tungstênio | IV | 66,67 L/t | 10.666 L/t (SH) |