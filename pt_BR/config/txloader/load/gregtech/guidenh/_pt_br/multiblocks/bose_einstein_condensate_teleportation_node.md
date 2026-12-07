---
item_ids:
- gregtech:gt.blockmachines:15757
bindings:
- {type: "betterquesting", id: "52NvoXdXSuCp2hCvV_otBA=="}
navigation:
  title: Bose-Einstein Condensate Teleportation Node
  parent: ./bose_einstein_condensate_line.md
  icon: gregtech:gt.blockmachines:15757
  position: -11001
---
# Bose-Einstein Condensate Teleportation Node

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15757" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15757" showIcon="left">Bose-Einstein Condensate Teleportation Node (IO Node)</ItemLink> é um multibloco de Nível UIV para inserir e extrair itens na [Linha BEC](./bose_einstein_condensate_line.md)--semelhante a um barramento de entrada/saída (input/output bus). No entanto, na prática os itens nunca saem de fato do IO Node e as receitas são processadas localmente em vez de no [<ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left">Observation Array</ItemLink>](./bose_einstein_condensate_observation_array.md); o IO Node é tecnicamente o montador (assembler) e o Observation Array é, na verdade, apenas um grande roteador de energia, condensado e nanites. 

Até 16 IO Nodes podem se conectar ao mesmo Observation Array por meio de escotilhas conectoras em linha de visão, mas não é recomendado executar receitas diferentes ao mesmo tempo, pois isso pode introduzir penalidades e potencialmente descartar (void) as saídas. 

Opcionalmente, use uma <ItemLink id="gregtech:gt.blockmachines:15758" showIcon="left" /> para ler o nível do nanite exigido no momento ou uma <ItemLink id="gregtech:gt.blockmachines:15759" showIcon="left" /> para pausar a máquina.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UIV |
| Tamanho da Estrutura (CxLxA) | 13x7x23 |
| Energia | Nenhuma |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

> [!NOTE]
> Os IO Nodes trabalham em conjunto com o Observation Array, portanto a maior parte da explicação das mecânicas está escrita lá.
> 
> Este guia informa apenas sobre a estrutura do IO Node, construção, escotilhas para automação e integração com OpenComputers.
>
> Consulte o guia do [<ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left">Observation Array</ItemLink>](./bose_einstein_condensate_observation_array.md) e da [Linha BEC](./bose_einstein_condensate_line.md) para as mecânicas gerais e receitas detalhadas.

## Fabricação e Construção
### Fabricação

<RecipesFor id="gregtech:gt.blockmachines:15757" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:3" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockglass1:9" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:1" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:2" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:5" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:4" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:6" handlerBlacklist="gt.recipe.researchStation" />

### Estrutura

O IO Node não possui componentes escalonados por nível e pode ser girado ou espelhado.

A <ItemLink id="gregtech:gt.blockmachines:15481" showIcon="left" /> deve ficar voltada diretamente para uma no [<ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left">Observation Array</ItemLink>](./bose_einstein_condensate_observation_array.md) para que eles se conectem, mas não há cabeamento entre eles e eles podem ficar a até 128 blocos de distância, se necessário. Apenas certifique-se de que não haja blocos opacos no caminho.

Não há escotilha de manutenção nem mesmo escotilha de energia, pois o IO Node recebe toda a sua energia do Observation Array. 

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15757" showIcon="left" /> | 1, Centro frontal, 12ª camada |
| <ItemLink id="gregtech:gt.blockcasings.bec" showIcon="left" /> | 94 |
| <ItemLink id="gregtech:gt.blockcasings.bec:3" showIcon="left" /> | 88 |
| <ItemLink id="gregtech:gt.blockglass1:9" showIcon="left" /> | 56 |
| <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> | 18-48 |
| <ItemLink id="gregtech:gt.blockcasings.bec:2" showIcon="left" /> | 44 |
| <ItemLink id="gregtech:gt.blockcasings.bec:5" showIcon="left" /> | 44 |
| <ItemLink id="gregtech:gt.blockcasings.bec:4" showIcon="left" /> | 32 |
| <ItemLink id="gregtech:gt.blockcasings.bec:6" showIcon="left" /> | 20 |
| <ItemLink id="gregtech:gt.blockmachines:15481" showIcon="left" /> | 1, Revestimento central traseiro |
| <ItemLink id="gregtech:gt.blockmachines:15758" showIcon="left" /> | 0+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |
| <ItemLink id="gregtech:gt.blockmachines:15759" showIcon="left" /> | 0+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Input Bus | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Output Bus | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

O Bose-Einstein Condensate Teleportation Node pode compartilhar paredes, embora isso seja inútil, já que as posições de múltiplos IO Nodes normalmente ficam espaçadas pelo [<ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left">Observation Array</ItemLink>](./bose_einstein_condensate_observation_array.md) e pela posição de suas escotilhas.

## Uso

O IO Node possui 2 escotilhas especializadas que podem ajudar na automação: <ItemLink id="gregtech:gt.blockmachines:15758" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:15759" showIcon="left" />.

<!-- Este conteúdo vem do guia da linha BEC - deve atualizar ambos se houver alterações -->
- <ItemLink id="gregtech:gt.blockmachines:15758" showIcon="left" /> : emite um sinal de redstone se a condição definida dentro de sua interface (GUI) for verdadeira.  
  Há um operador de comparação e um valor limite para o nível do nanite solicitado no momento.
- <ItemLink id="gregtech:gt.blockmachines:15759" showIcon="left" /> : pode pausar a máquina imediatamente ou ao transitar para uma nova etapa de entrada/nanite quando recebe um sinal de redstone.  
  Pausar a máquina interrompe todo o progresso da receita e impede que o condensado seja inserido, mas o IO Node ainda consegue ler o(s) nanite(s) no Observation Array, continua atualizando quaisquer escotilhas detectoras de nanites e continua consumindo energia.

### Integração com OpenComputers
O IO Node é automatizável com OpenComputers e possui algumas funções/métodos adicionais em comparação aos multiblocos padrão do GregTech, conforme visto abaixo. Eles podem ser usados para alterar dinamicamente o divisor de velocidade e coletar informações sobre os nanites, condensados e a receita atual.
```lua
-- Lista todos os métodos disponíveis para o IO Node
local component = require('component')
local bec_io_node = component.bec_io_node

for k,v in pairs(bec_io_node) do print(k,v) end

-- Retorna o nível de nanite solicitado como uma tabela {name, tier}
bec_io_node.getRequiredTier()

-- Retorna o nível de nanite fornecido como uma tabela {name, tier}
bec_io_node.getProvidedTier()

-- Retorna a quantidade de nanites fornecida como um número
bec_io_node.getAvailableNanites()

-- Retorna os tipos e quantidades atuais de condensado exigidos como uma tabela
bec_io_node.getRequiredCondensate()

-- Retorna os tipos e quantidades atuais de condensado consumidos como uma tabela
bec_io_node.getConsumedCondensate()

-- Retorna todas as etapas da receita como uma tabela. Cada etapa tem um nanite (tabela), tick inicial (número), tick final (número) e índice (número)
bec_io_node.getRecipeSteps()

-- Retorna a quantidade de desacelerações aplicadas atualmente como um número
bec_io_node.getSlowdowns()

-- Retorna o divisor de velocidade do IO Node como um número
bec_io_node.getManualSlowdown()

-- Define o divisor de velocidade do IO Node a partir de um número
bec_io_node.setSpeedDivisor(divisor)
```

## Referências
- [Wiki do GTNH: Bose-Einstein Condensate Teleportation Node](https://wiki.gtnewhorizons.com/wiki/Bose-Einstein_Condensate_Teleportation_Node)