---
item_ids:
- gregtech:gt.blockmachines:15300
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKqw=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKqg=="}
navigation:
  title: Active Transformer
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:15300
  position: -7001
---

# Active Transformer

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15300" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15300" showIcon="left" /> (AT) é um multibloco de Nível ZPM para transformar energia de qualquer nível de tensão para qualquer outro nível de tensão com vazão de amperagem virtualmente ilimitada.

O AT é uma melhoria direta em relação aos transformadores de bloco único e conversores buck porque suporta escotilhas de energia/dínamo multi-amp e a laser, pode alterar a tensão de entrada/saída sem construir uma nova máquina e suporta múltiplas entradas/saídas com diferentes tensões.

A única desvantagem é que há uma perda de energia de 0,004% para todo o EU que passa pela máquina.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | ZPM |
| Tamanho da Estrutura | 3×3×3 |
| Energia | Qualquer Escotilha permitida, inclui Escotilhas Multi-Amp e a Laser |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |


## Fabricação e Construção

### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:15300" handlerId="gt.recipe.assembler"/>

<RecipesFor id="tectech:gt.blockcasingsTT" handlerId="gt.recipe.assembler" />

O AT exige 1 <ItemLink id="gregtech:gt.blockcasings:15" showIcon="left" /> (você pode pressionar <KeyBind id="nei.options.keys.recipe.recipe" /> enquanto passa o cursor sobre o link do item para ver as receitas dele). Você pode fabricá-lo com receitas compatíveis com o seu nível atual de supercondutor.

### Estrutura
O AT pode girar em qualquer direção, incluindo para cima e para baixo.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15300" showIcon="left" /> | 1, Frente central, 2ª camada. |
| <ItemLink id="tectech:gt.blockcasingsTT" showIcon="left" /> | 5-24 |
| <ItemLink id="gregtech:gt.blockcasings:15" showIcon="left" /> | 1, Centro da estrutura |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Pode usar Comum, Multi-Amp, Laser</Tooltip> | 1+, Qualquer revestimento. |
| <ItemImage id="gregtech:gt.blockmachines:31" noTooltip /><Tooltip label="Escotilha de Dínamo">Pode usar Comum, Multi-Amp, Laser</Tooltip> | 0+, Qualquer revestimento. |

### Compartilhamento de Paredes (Wallsharing)

ATs podem compartilhar paredes em cada um de seus lados para economizar revestimentos e até mesmo dividir energia. Na vazão máxima, o EU/t de entrada é dividido igualmente entre os ATs que compartilham a mesma escotilha de energia ou escotilha alvo a laser. Se um estiver cheio ou não consumir mais energia, a diferença é dividida entre os ATs restantes.

## Uso
O AT recebe energia por Escotilhas de Energia e emite energia por Escotilhas de Dínamo, de forma semelhante ao [<ItemLink id="gregtech:gt.blockmachines:13106" showIcon="left" />](./lapotronic_supercapacitor.md). A tensão e a amperagem NÃO importam.

Isso significa que a sua tensão e amperagem de entrada/saída são inteiramente influenciadas apenas pela tensão e amperagem máxima das Escotilhas de Energia/Dínamo, e que nenhum excesso de energia é descartado (voided) nem nova energia é gerada.

Como os ATs podem ter múltiplas entradas e saídas, eles podem integrar várias fontes de energia em uma única unidade ou distribuir energia integrada por várias máquinas por meio de várias Escotilhas de Dínamo ou Escotilhas Fonte a Laser.

Até que o <ItemLink id="gregtech:gt.blockmachines:15466" showIcon="left" /> fique disponível no Nível UHV+, o AT é usado principalmente para redirecionar as linhas de energia a laser.

## Referências
- [Wiki do GTNH: Active Transformer](https://wiki.gtnewhorizons.com/wiki/Active_Transformer)