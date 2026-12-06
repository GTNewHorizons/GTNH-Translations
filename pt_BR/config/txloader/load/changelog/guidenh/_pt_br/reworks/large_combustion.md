---
item_ids:
- gregtech:gt.blockmachines:15533
navigation:
  title: Motor de Combustão Grande
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15533
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Motor de Combustão Grande
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15533"/>
</GameScene>
O <Color id="GREEN">Motor de Combustão Grande (LCE)</Color> é um multibloco de nível EV para gerar energia a partir de combustíveis inflamáveis. O <Color id="GREEN">LCE</Color> é uma melhoria direta dos geradores a combustão de bloco único porque possui eficiência de combustível muito maior e pode gerar mais de 1A de energia. No entanto, o <Color id="GREEN">LCE</Color> deve ser abastecido com 1.000 L/h de lubrificante para funcionar e, opcionalmente, 40 L/s de oxigênio para impulsionar a máquina. O impulsionamento é altamente recomendado porque triplica a saída máxima de energia e aumenta a eficiência de combustível de 100% para 150%. A energia é extraída de uma escotilha dínamo de 4A na parte traseira da máquina. Não quebre a escotilha dínamo enquanto a máquina estiver funcionando, caso contrário ela explodirá. Economize combustível alternando automaticamente o <Color id="GREEN">LCE</Color> com um latch RS conectado a um Supercapacitor Lapotrônico <ItemImage id="gregtech:gt.blockmachines:13106"/>. O <Color id="GREEN">LCE</Color> é substituído pelo Motor de Combustão Extrema <ItemImage id="gregtech:gt.blockmachines:15534"/> e pelo Motor de Combustível Químico Universal <ItemImage id="gregtech:gt.blockmachines:15535"/> em IV. 

[Planejador de Energia do GTNH](https://docs.google.com/spreadsheets/d/1KDitUw4xMIhlRBaEzPe62n_0hlhH37H9E1voBPCXKN4/edit?gid=589078529#gid=589078529)
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura em si mudou; a funcionalidade principal do multibloco continua igual à anterior

## Construção
O <Color id="GREEN">LCE</Color> não possui componentes divididos por nível. A escotilha de manutenção e a escotilha de silenciador podem substituir qualquer carcaça de máquina de titânio estável que NÃO esteja tocando uma carcaça de caixa de engrenagens. A(s) escotilha(s) de entrada podem substituir qualquer carcaça de máquina de titânio estável que ESTEJA tocando uma carcaça de caixa de engrenagens. Uma escotilha de entrada quádrupla pode ser útil para inserir todos os fluidos necessários. A escotilha dínamo é limitada à carcaça central no lado direito da estrutura, oposta ao controlador, e não pode ser maior que 4A. Também há ar obrigatório na frente das carcaças de admissão de motor. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15533"/><ItemImage id="gregtech:gt.blockmachines:15533"/>
- 21 <ItemLink id="gregtech:gt.blockframes:473"/><ItemImage id="gregtech:gt.blockframes:473"/>
- 19 <ItemLink id="gregtech:gt.blockcasings8"/><ItemImage id="gregtech:gt.blockcasings8"/>
- 10-15 <ItemLink id="gregtech:gt.blockcasings4:2"/><ItemImage id="gregtech:gt.blockcasings4:2"/>
- 8 <ItemLink id="gregtech:gt.blockcasings4:13"/><ItemImage id="gregtech:gt.blockcasings4:13"/>
- 4 <ItemLink id="gregtech:gt.blockcasings2:4"/><ItemImage id="gregtech:gt.blockcasings2:4"/>
- 1 Escotilha Dínamo (carcaça central direita) <ItemImage id="gregtech:gt.blockmachines:30"/>
- 1 Escotilha de Manutenção (qualquer carcaça de titânio não adjacente à caixa de engrenagens) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça de titânio não adjacente à caixa de engrenagens) <ItemImage id="gregtech:gt.blockmachines:91" />
- 1+ Escotilha de Entrada (qualquer carcaça de titânio não adjacente à caixa de engrenagens) <ItemImage id="gregtech:gt.blockmachines:50" />

### Compartilhamento de Paredes
Os <Color id="GREEN">LCEs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Isso NÃO inclui a escotilha de entrada devido à restrição em sua localização. 

## Uso
O <Color id="GREEN">LCE</Color> gera energia a partir de combustíveis diesel inflamáveis. As opções mais populares são combustível leve, diesel e diesel impulsionado com cetano. Combustível de Jato A e gasolina de alta octanagem também são bastante comuns, mas são normalmente usados no Motor de Combustível Químico Universal ou no Motor de Combustão Extrema em vez disso. Os dois últimos combustíveis têm valores energéticos tão altos que não podem ser usados no modo padrão. 

O <Color id="GREEN">LCE</Color> possui dois modos de operação, listados abaixo. A máquina alterna automaticamente entre eles com base nas entradas disponíveis. O impulsionamento é altamente recomendado porque triplica o EU/t máximo e aumenta a eficiência de combustível de 100% para 150%. O oxigênio não é difícil de sustentar — basta construir uma fazenda de beterraba-sacarina ou sweed e eletrolisar o açúcar.

_Padrão_
- Entradas: Combustível + 1.000 L/h de lubrificante
- Saída: Máximo de 2.048 EU/t com 100% de eficiência de combustível.

_Impulsionado_
- Entradas: Combustível + 1.000 L/h de lubrificante + 40 L/s de oxigênio
- Saída: Máximo de 6.144 EU/t com 150% de eficiência de combustível.

O <Color id="GREEN">LCE</Color> também possui seu próprio valor de eficiência que é diretamente proporcional à saída de energia da máquina. A eficiência do <Color id="GREEN">LCE</Color> aumenta linearmente enquanto a máquina está ativa e retorna quase imediatamente a 0% enquanto a máquina está ociosa. Leva 33s (padrão) ou 100s (impulsionado) para atingir a eficiência máxima. Veja a eficiência atual usando um Scanner Portátil no controlador, ou observando o valor de eficiência no WAILA.

O <Color id="GREEN">LCE</Color> deve funcionar pelo maior tempo possível, mas não para sempre, porque o EU adicional é anulado assim que a escotilha dínamo estiver cheia. A solução é alternar automaticamente o <Color id="GREEN">LCE</Color> com um latch RS conectado a um Supercapacitor Lapotrônico ou buffer de bateria.