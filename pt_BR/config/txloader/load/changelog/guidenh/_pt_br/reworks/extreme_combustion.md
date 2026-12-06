---
item_ids:
- gregtech:gt.blockmachines:15534
navigation:
  title: Motor de Combustão Extrema
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15534
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Motor de Combustão Extrema

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15534"/>
</GameScene>
O <Color id="GREEN">Motor de Combustão Extrema (ECE)</Color> é um multibloco de nível IV para gerar energia a partir de combustíveis inflamáveis. O <Color id="GREEN">ECE</Color> é uma melhoria direta do <Color id="GREEN">Motor de Combustão Grande</Color> porque pode gerar mais de 5x a energia. No entanto, o <Color id="GREEN">ECE</Color> deve ser abastecido com 8.000 L/h de lubrificante para funcionar e, opcionalmente, 40 L/s de oxigênio líquido para impulsionar a máquina. O impulsionamento é altamente recomendado porque triplica a saída máxima de energia e aumenta a eficiência de combustível de 100% para 150%. A energia é extraída de uma escotilha dínamo de 4A na parte traseira da máquina. Não quebre a escotilha dínamo enquanto a máquina estiver funcionando, caso contrário ela explodirá. Economize combustível alternando automaticamente o <Color id="GREEN">ECE</Color> com um latch RS conectado a um Supercapacitor Lapotrônico <ItemImage id="gregtech:gt.blockmachines:13106"/>. O <Color id="GREEN">ECE</Color> é substituído pelo Motor de Combustível Químico Universal <ItemImage id="gregtech:gt.blockmachines:15535"/>, que não possui limite na quantidade de energia que pode produzir.

[Planejador de Energia do GTNH](https://docs.google.com/spreadsheets/d/1KDitUw4xMIhlRBaEzPe62n_0hlhH37H9E1voBPCXKN4/edit?gid=589078529#gid=589078529)
<br clear="all"/>

> [!NOTE]
> As únicas alterações neste multibloco são na estrutura; a funcionalidade principal continua igual à anterior

## Construção
O <Color id="GREEN">ECE</Color> não possui componentes divididos por nível. A escotilha de manutenção e a escotilha de silenciador podem substituir qualquer carcaça de máquina de aço de tungstênio robusta que NÃO esteja tocando uma carcaça de caixa de engrenagens. A(s) escotilha(s) de entrada podem substituir qualquer carcaça de turbina de aço de tungstênio que ESTEJA tocando uma carcaça de caixa de engrenagens. Uma escotilha de entrada quádrupla pode ser útil para inserir todos os fluidos necessários. A escotilha dínamo é limitada à carcaça central no lado direito da estrutura, oposta ao controlador, e não pode ser maior que 4A. Também há ar obrigatório acima das carcaças de admissão de motor extremo. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15534"/><ItemImage id="gregtech:gt.blockmachines:15534"/>
- 30-33 <ItemLink id="gregtech:gt.blockcasings4"/><ItemImage id="gregtech:gt.blockcasings4"/>
- 32 <ItemLink id="gregtech:gt.blockframes:473"/><ItemImage id="gregtech:gt.blockframes:473"/>
- 30 <ItemLink id="gregtech:gt.blockcasings8"/><ItemImage id="gregtech:gt.blockcasings8"/>
- 20 <ItemLink id="gregtech:gt.blockcasings8:1"/><ItemImage id="gregtech:gt.blockcasings8:1"/>
- 12 <ItemLink id="gregtech:gt.blockcasings3:15"/><ItemImage id="gregtech:gt.blockcasings3:15"/>
- 12 <ItemLink id="gregtech:gt.blockcasings8:4"/><ItemImage id="gregtech:gt.blockcasings8:4"/>
- 4-7 <ItemLink id="gregtech:gt.blockcasings4:12"/><ItemImage id="gregtech:gt.blockcasings4:12"/>
- 6 <ItemLink id="gregtech:gt.blockcasings2:3"/><ItemImage id="gregtech:gt.blockcasings2:3"/>
- 1 Escotilha Dínamo (carcaça central direita) <ItemImage id="gregtech:gt.blockmachines:30"/>
- 1 Escotilha de Manutenção (qualquer carcaça de titânio não adjacente à caixa de engrenagens) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça de titânio não adjacente à caixa de engrenagens) <ItemImage id="gregtech:gt.blockmachines:91" />
- 1+ Escotilha de Entrada (qualquer carcaça de titânio não adjacente à caixa de engrenagens) <ItemImage id="gregtech:gt.blockmachines:50" />

### Compartilhamento de Paredes
Os <Color id="GREEN">ECEs</Color> podem compartilhar cada um de seus lados para economizar carcaças. Isso NÃO inclui a escotilha de entrada devido à restrição em sua localização. 

## Uso
O <Color id="GREEN">ECE</Color> gera energia a partir de um número limitado de combustíveis diesel inflamáveis. A tabela a seguir lista as opções disponíveis e suas densidades (EU/L). As opções mais populares são Combustível de Jato A e gasolina de alta octanagem. Ambos também são normalmente usados no Motor de Combustível Químico Universal.
| Combustível Diesel | EU/L | Taxa Padrão | Taxa Impulsionada |
| --------------- | --------------- | --------------- | --------------- |
| Combustível de Jato Nº 3 | 1.824 | 5,98 L/t | 12,0 L/t |
| Combustível de Jato A | 1.248 | 4,85 L/t | 9,70 L/t |
| Gasolina de Alta Octanagem | 2.500 | 4,36 L/t | 8,72 L/5 |


O <Color id="GREEN">ECE</Color> possui dois modos de operação, listados abaixo. A máquina alterna automaticamente entre eles com base nas entradas disponíveis. O impulsionamento é altamente recomendado porque triplica o EU/t máximo e aumenta a eficiência de combustível de 100% para 150%. O oxigênio líquido não é difícil de sustentar — basta construir um Freezer a Vácuo dedicado <ItemImage id="gregtech:gt.blockmachines:1002"/> ou um [Sifão de Gás Planetário](./siphon.md) <ItemImage id="gregtech:gt.blockmachines:15559"/>.

_Padrão_
- Entradas: Combustível + 8.000 L/h de lubrificante.
- Saída: Máximo de 10.900 EU/t com 100% de eficiência de combustível.

_Impulsionado_
- Entradas: Combustível + 8.000 L/h de lubrificante + 40 L/s de oxigênio líquido.
- Saída: Máximo de 32.700 EU/t com 150% de eficiência de combustível.

O <Color id="GREEN">ECE</Color> também possui seu próprio valor de eficiência que é diretamente proporcional à saída de energia da máquina. A eficiência do <Color id="GREEN">ECE</Color> aumenta linearmente enquanto a máquina está ativa e retorna quase imediatamente a 0% enquanto a máquina está ociosa. Leva 25s (padrão) ou 75s (impulsionado) para atingir a eficiência máxima. Veja a eficiência atual usando um Scanner Portátil <ItemImage id="gregtech:gt.metaitem.01:32762"/> no controlador, ou observando o valor de eficiência no WAILA.

O <Color id="GREEN">ECE</Color> deve funcionar pelo maior tempo possível, mas não para sempre, porque o EU adicional é anulado assim que a escotilha dínamo estiver cheia. A solução é alternar automaticamente o <Color id="GREEN">ECE</Color> com um latch RS conectado a um Supercapacitor Lapotrônico ou buffer de bateria.