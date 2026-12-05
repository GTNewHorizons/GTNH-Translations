---
navigation:
  parent: /items_blocks_index.md
  title: Multibloco CPU de Criação (Armazenamento, Coprocessador, Monitor, Unidade)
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

# CPU de Criação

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

As CPUs de Criação gerenciam solicitações e trabalhos de criação. Elas armazenam produtos intermediários enquanto trabalhos de criação em várias etapas estão em andamento e afetam o tamanho máximo dos trabalhos e, até certo ponto, a rapidez com que eles são concluídos. Veja [autocriação](../ae2_mechanics/autocrafting.md) para mais detalhes.

Clique com o botão direito em uma CPU de Criação para abrir a interface de status de criação e verificar o progresso do trabalho ativo.

## Configurações

-   Uma CPU de Criação pode aceitar solicitações apenas de jogadores, apenas de automação (como um <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> com um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" />), ou de ambos.

## Construção

As CPUs de Criação são multiblocos e devem ser prismas retangulares sólidos sem espaços vazios. Elas são feitas a partir de vários componentes.

Cada CPU deve conter pelo menos um bloco de Armazenamento de Criação; a menor CPU válida é um único bloco de Armazenamento de Criação de 1k.

# Unidade de Criação

<BlockImage id="appliedenergistics2:tile.BlockCraftingUnit" scale="4" />

(Opcional) Unidades de Criação preenchem espaço em uma CPU para que ela continue sendo um prisma retangular sólido quando não há componentes suficientes de outros tipos. Elas também são um ingrediente nos outros componentes.

<RecipeFor id="appliedenergistics2:tile.BlockCraftingUnit" />

# Armazenamento de Criação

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

(Obrigatório) O Armazenamento de Criação está disponível em todos os tamanhos padrão de célula: 1k, 4k, 16k, 64k e 256k. Ele armazena os ingredientes e produtos intermediários de um trabalho de criação, portanto trabalhos com mais ingredientes exigem blocos de armazenamento maiores ou adicionais.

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

# Unidade de Coprocessamento de Criação

<BlockImage id="appliedenergistics2:tile.BlockCraftingUnit:1" scale="4" />

(Opcional) Unidades de Coprocessamento de Criação aumentam a taxa de operação da CPU, permitindo que o sistema envie lotes de ingredientes a partir de uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> com mais frequência e acompanhe máquinas rápidas. Por exemplo, quando uma interface cercada por <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" />s consegue enviar lotes mais rápido do que um único montador consegue processá-los, ela distribui os lotes entre os montadores.

Algumas receitas complexas têm múltiplas etapas que podem rodar em paralelo, como fazer tábuas e livros ao mesmo tempo para estantes. Na interface de status de criação, aberta clicando com o botão direito em uma CPU ou usando o ícone de martelo em um [terminal](terminals.md), essas etapas aparecem como “agendadas”. Cada Unidade de Coprocessamento permite que uma etapa adicional desse tipo rode em paralelo, onde aparece como “criando”. Na prática, Unidades de Coprocessamento costumam ser adicionadas pela velocidade de inserção de lotes em vez do número de etapas paralelas da receita.

<RecipeFor id="appliedenergistics2:tile.BlockCraftingUnit:1" />

# Monitor de Criação

<BlockImage id="appliedenergistics2:tile.BlockCraftingMonitor" scale="4" />

(Opcional) Um Monitor de Criação exibe o trabalho atualmente tratado por sua CPU. A tela dele pode ser tingida com um <ItemLink id="appliedenergistics2:item.ToolColorApplicator" />.

<RecipeFor id="appliedenergistics2:tile.BlockCraftingMonitor" />