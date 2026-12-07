---
item_ids:
- gregtech:gt.blockmachines:1155
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAB8Q=="}
navigation:
  title: Charcoal Pile Igniter
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:1155
  position: -501
---
# Charcoal Pile Igniter
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructure src="/assets/structures/cpi_structure.snbt" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:1155" showIcon="left" /> (CPI) é um multibloco de Nível Steam para produção em massa de carvão vegetal (charcoal) a partir de troncos (logs). 

O CPI é significativamente mais rápido que o [<ItemLink id="gregtech:gt.blockmachines:236" showIcon="left" />](./coke_oven.md), mas não pode ser automatizado, não produz óleo de creosoto (creosote oil) e gera poluição.

O tempo necessário para converter troncos em blocos de carvão vegetal quebradiço (brittle charcoal blocks) escala com a raiz quadrada do número de troncos, o que significa que lotes maiores são mais eficientes. Um CPI de tamanho máximo leva 603 segundos para produzir aproximadamente 896 carvões vegetais a partir de 605 troncos. Isso é quase duas ordens de grandeza mais rápido que o Coke Oven, que leva 60 segundos para produzir 1 carvão vegetal a partir de 1 tronco.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | Steam |
| Tamanho da Estrutura (CxLxA) | 3-13x3-13x3-7 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Produz 100 gibbl/s de poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:1155" />

### Estrutura
As dimensões do CPI são incrivelmente flexíveis.

Pisos de tijolos (bricks) de 1x1 até 11x11 são aceitáveis; eles não precisam ser quadrados.

Os troncos podem ser empilhados entre 1 e 5 camadas, sem espaços vazios de ar. A máquina não se formará se houver troncos faltando dentro da estrutura.  
O tipo de tronco pode ser misturado e eles podem ter qualquer rotação.

Depois de colocar os troncos, cerque-os com terra (dirt) ou grama (grass).

Por fim, coloque o controlador do CPI na camada superior, de modo que haja um tronco logo abaixo da máquina.

O controlador sempre fica voltado para cima - você não pode girá-lo para apontar em nenhuma outra direção.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:1155" showIcon="left" /> | 1, Camada superior, tocando um tronco abaixo |
| <ItemImage id="minecraft:log" />Qualquer Tronco (Log) | 1-605, Preenche o cubo formado pela terra e pelos tijolos |
| <ItemImage id="minecraft:dirt" />Terra (Dirt) ou Grama (Grass) | 4-340, Cobrindo os troncos |
| <ItemLink id="minecraft:brick_block" showIcon="left" /> | 1-121, Abaixo dos troncos |

### Compartilhamento de Paredes (Wallshare)

O CPI não pode compartilhar paredes e não funcionará quando houver 2 ou mais controladores na mesma pilha.

## Uso
<FunctionGraph
  title="Duração do CPI por Quantidade de Troncos"
  width="260" wrap="square" align="right" xLabel="Troncos" xRange="0..605"
>
  <Plot expr="10*sqrt(6*x)" label="duração" />

</FunctionGraph>

Assim que a estrutura é construída corretamente, o controlador do CPI acende, começa a girar e emite fumaça para indicar que iniciou a conversão dos troncos em blocos de carvão vegetal quebradiço. 

Use a equação a seguir para determinar a duração da "receita" (em segundos) a partir do número total de troncos. Note que lotes maiores são mais eficientes porque produzem mais carvão vegetal por segundo, em média.

<Latex formula="\text{Duration (s)}=10\sqrt{6 \times \text{Logs}}" />

A poluição do CPI escala de forma semelhante com a duração da receita e, portanto, com o número de troncos, conforme visto na equação a seguir. Isso sempre resulta em uma média de 100 gibbl/s, mas a poluição é **liberada toda de uma vez bem no início** da receita em vez de durante o processamento. Isso significa que nenhuma poluição adicional é gerada enquanto a máquina está funcionando, apesar de os efeitos de partículas fazerem parecer o contrário.

<Latex formula="\text{Pollution (gibbl)} = 100 \times \text{Duration}" />

Após a conclusão, os blocos de <ItemLink id="gregtech:gt.blockreinforced:4" showIcon="left" /> dentro da estrutura devem ser quebrados manualmente com um machado. Cada bloco dropa de 1 a 2 carvões vegetais, o que é ligeiramente mais eficiente que o [<ItemLink id="gregtech:gt.blockmachines:236" showIcon="left" />](./coke_oven.md) para compensar o esforço extra. Aplicar sorte/fortuna (luck/fortune) em um machado **NÃO** aumenta a taxa de drop de carvão vegetal, mas você pode usar o Lumber Axe do Tinkers' Construct para limpá-los muito mais rápido.


## Referências
- [Wiki do GTNH : Charcoal Pile Igniter](https://wiki.gtnewhorizons.com/wiki/Charcoal_Pile_Igniter)