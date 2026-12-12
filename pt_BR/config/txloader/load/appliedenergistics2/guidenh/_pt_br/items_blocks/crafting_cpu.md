---
navigation:
  parent: /items_blocks_index.md
  title: Multibloco de CPU de Fabricação (Armazenamento, Coprocessador, Monitor, Unidade)
  icon: appliedenergistics2:tile.BlockSingularityCraftingStorage
categories:
- devices
item_ids:
- appliedenergistics2:tile.BlockCraftingUnit
- appliedenergistics2:tile.BlockCraftingMonitor
- appliedenergistics2:tile.BlockCraftingUnit:1
- appliedenergistics2:tile.BlockCraftingUnit:2
- appliedenergistics2:tile.BlockCraftingUnit:3
- appliedenergistics2:tile.BlockAdvancedCraftingUnit:0
- appliedenergistics2:tile.BlockAdvancedCraftingUnit:1
- appliedenergistics2:tile.BlockAdvancedCraftingUnit:2
- appliedenergistics2:tile.BlockAdvancedCraftingUnit:3
- appliedenergistics2:tile.BlockCraftingStorage
- appliedenergistics2:tile.BlockCraftingStorage:1
- appliedenergistics2:tile.BlockCraftingStorage:2
- appliedenergistics2:tile.BlockCraftingStorage:3
- appliedenergistics2:tile.BlockAdvancedCraftingStorage
- appliedenergistics2:tile.BlockAdvancedCraftingStorage:1
- appliedenergistics2:tile.BlockAdvancedCraftingStorage:2
- appliedenergistics2:tile.BlockAdvancedCraftingStorage:3
- appliedenergistics2:tile.BlockSingularityCraftingStorage
---

# CPU de Fabricação

<GameScene width="350" height="220" zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/crafting_cpus.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<Row>
  <BlockImage id="appliedenergistics2:tile.BlockCraftingStorage:1" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockCraftingUnit:1" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockCraftingMonitor" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockCraftingUnit:0" scale="4" />
</Row>

As CPUs de Fabricação gerenciam pedidos e tarefas de fabricação. Elas armazenam produtos intermediários enquanto tarefas de fabricação com várias etapas estão em andamento, além de afetarem o tamanho máximo das tarefas e, até certo ponto, a rapidez com que são concluídas. Veja [fabricação automática](../ae2_mechanics/autocrafting.md) para mais detalhes.

Clique com o botão direito em uma CPU de Fabricação para abrir a interface de status de fabricação e verificar o progresso da sua tarefa ativa.

## Configurações

-   Uma CPU de Fabricação pode aceitar pedidos apenas de jogadores, apenas de automação (como um <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> com um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" />) ou de ambos.

## Construção

As CPUs de Fabricação são multiblocos e devem ser prismas retangulares sólidos, sem lacunas. Elas são feitas de vários componentes.

Cada CPU deve conter pelo menos um bloco de Armazenamento de Fabricação; a menor CPU válida é um único bloco de Armazenamento de Fabricação de 1k.

# Unidade de Fabricação

<BlockImage id="appliedenergistics2:tile.BlockCraftingUnit" scale="4" />

(Opcional) As Unidades de Fabricação preenchem espaço em uma CPU para que ela permaneça um prisma retangular sólido quando não há outros componentes suficientes. Elas também servem como ingrediente nos outros componentes.

<RecipeFor id="appliedenergistics2:tile.BlockCraftingUnit" />

# Armazenamento de Fabricação

<Row>
  <BlockImage id="appliedenergistics2:tile.BlockCraftingStorage:0" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockCraftingStorage:1" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockCraftingStorage:2" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockCraftingStorage:3" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockAdvancedCraftingStorage:0" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockAdvancedCraftingStorage:1" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockAdvancedCraftingStorage:2" scale="4" />

  <BlockImage id="appliedenergistics2:tile.BlockAdvancedCraftingStorage:3" scale="4" />
</Row>

(Obrigatório) O Armazenamento de Fabricação está disponível em todos os tamanhos de célula padrão: 1k, 4k, 16k, 64k e 256k. Ele armazena os ingredientes e produtos intermediários de uma tarefa de fabricação, portanto tarefas com mais ingredientes exigem blocos de armazenamento maiores ou em maior quantidade.

<Column>
  <Row>
    <RecipeFor id="appliedenergistics2:tile.BlockCraftingStorage:0" />

    <RecipeFor id="appliedenergistics2:tile.BlockCraftingStorage:1" />

    <RecipeFor id="appliedenergistics2:tile.BlockCraftingStorage:2" />

    <RecipeFor id="appliedenergistics2:tile.BlockCraftingStorage:3" />
  </Row>

  <Row>
    <RecipeFor id="appliedenergistics2:tile.BlockAdvancedCraftingStorage" />

    <RecipeFor id="appliedenergistics2:tile.BlockAdvancedCraftingStorage:1" />

    <RecipeFor id="appliedenergistics2:tile.BlockAdvancedCraftingStorage:2" />

    <RecipeFor id="appliedenergistics2:tile.BlockAdvancedCraftingStorage:3" />
  </Row>
</Column>

# Unidade de Coprocessamento de Fabricação

<BlockImage id="appliedenergistics2:tile.BlockCraftingUnit:1" scale="4" />

(Opcional) As Unidades de Coprocessamento de Fabricação aumentam a taxa de operação da CPU, permitindo que o sistema envie lotes de ingredientes de uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> com mais frequência e acompanhe máquinas rápidas. Por exemplo, quando uma interface cercada por <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" />s consegue enviar lotes mais rápido do que um único montador pode processá-los, ela distribui os lotes entre os montadores.

Algumas receitas complexas possuem várias etapas que podem ser executadas em paralelo, como fazer tábuas e livros ao mesmo tempo para estantes. Na interface de status de fabricação, aberta ao clicar com o botão direito em uma CPU ou usando o ícone de martelo em um [terminal](terminals.md), essas etapas aparecem como “agendadas” (“scheduled”). Cada Unidade de Coprocessamento permite que uma etapa adicional desse tipo seja executada em paralelo, passando a aparecer como “fabricando” (“crafting”). Na prática, as Unidades de Coprocessamento geralmente são adicionadas pela velocidade de inserção de lotes, e não pelo número de etapas de receita em paralelo.

<RecipeFor id="appliedenergistics2:tile.BlockCraftingUnit:1" />

# Monitor de Fabricação

<BlockImage id="appliedenergistics2:tile.BlockCraftingMonitor" scale="4" />

(Opcional) Um Monitor de Fabricação exibe a tarefa que está sendo executada atualmente pela sua CPU. Sua tela pode ser tingida com um <ItemLink id="appliedenergistics2:item.ToolColorApplicator" />.

<RecipeFor id="appliedenergistics2:tile.BlockCraftingMonitor" />