---
navigation:
  parent: ../tricks_example_index.md
  title: Fabricação Recursiva
  icon: witchery:ingredient:130
---

# Configuração de Fabricação Recursiva

Como mencionado em [Fabricação Automática](../ae2_mechanics/autocrafting.md), o planejador de fabricação automática não consegue lidar com uma receita cuja saída principal também seja uma entrada. Por exemplo, ele não consegue lidar com a receita que duplica <ItemLink id="witchery:ingredient:130" />.

Uma solução é usar um <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> como um [padrão](../items_blocks/patterns.md).

O emissor de nível padrão pode então ser usado para iniciar uma pequena configuração que fabrica continuamente. Esta seção usa uma configuração que duplica <ItemImage id="witchery:ingredient:130" /><ItemLink id="witchery:ingredient:130" /> como exemplo.

<RecipeFor id="witchery:ingredient:130" />

***

<GameScene zoom="6" width="350" interactive={true}>
  <ImportStructure src="../assets/structures/recursive_recipe_setup.snbt" />
  <IsometricCamera yaw="15" pitch="30" />
  <DiamondAnnotation pos="3.5 0.5 1.5" color="#00ff00">
    Para a rede principal
  </DiamondAnnotation>
  <BlockAnnotation pos="2 0 1">
    (1) Interface: configure-a para armazenar os materiais extras necessários: creme de magma, pó de blaze e uma Pequena Pilha de Pó de Estrela do Nether.
    <Row>
      <ItemImage id="minecraft:magma_cream" scale="2" />
      <ItemImage id="minecraft:blaze_powder" scale="2" />
      <ItemImage id="gregtech:gt.metaitem.01:506" scale="2" />
    </Row>
  </BlockAnnotation>
  <BlockAnnotation pos="0 0 0">
    (5) Montador Molecular: contém o padrão para duplicar <ItemLink id="witchery:ingredient:130" />.
    <Row><RecipeFor id="witchery:ingredient:130" /></Row>
    Um ingrediente deve ser colocado nele manualmente ao configurá-lo.
  </BlockAnnotation>
  <BoxAnnotation min="1.3 1 1.3" max="1.7 1.3 1.7">
    (2) Emissor de nível padrão: configure-o para “<ItemLink id="witchery:ingredient:130" />” e defina-o como “emitir um sinal de redstone para fabricar o item”.
    <Row>
      <ItemImage id="witchery:ingredient:130" scale="2" />
      <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:53" scale="2" />
    </Row>
  </BoxAnnotation>
  <BoxAnnotation min="1.7 0 1" max="2 1 2">
    (3) Barramento de importação nº 1: filtre-o para os itens armazenados na interface. Instale um cartão de redstone. Defina o modo de redstone para “ativo com sinal de redstone”.
    <Row>
      <ItemImage id="minecraft:magma_cream" scale="2" />
      <ItemImage id="minecraft:blaze_powder" scale="2" />
      <ItemImage id="gregtech:gt.metaitem.01:506" scale="2" />
      <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:26" scale="2" />
    </Row>
  </BoxAnnotation>
  <BoxAnnotation min="1 0 0" max="1.3 1 1">
    (6) Barramento de importação nº 2: configuração padrão.
  </BoxAnnotation>
  <BoxAnnotation min="0 1 0" max="1 1.3 1">
    (4) Barramento de armazenamento nº 1: prioridade maior do que a do outro barramento de armazenamento. Isso é muito importante.
  </BoxAnnotation>
  <BoxAnnotation min="2 0 0.7" max="3 1 1">
    (7) Barramento de armazenamento nº 2: filtre “<ItemLink id="witchery:ingredient:130" />”. Sua prioridade é menor do que a do outro barramento de armazenamento.
    <Row>
      <ItemImage id="witchery:ingredient:130" scale="2" />
    </Row>
  </BoxAnnotation>
</GameScene>

## Configuração

- <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) Configure-a para armazenar os materiais extras necessários: creme de magma, pó de blaze e uma Pequena Pilha de Pó de Estrela do Nether.
- <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> (2) Configure-o para “<ItemLink id="witchery:ingredient:130" />” e defina-o como “emitir um sinal de redstone para fabricar o item”.
- O primeiro <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> (3) é configurado para filtrar os itens armazenados na interface. Instale um cartão de redstone e defina o modo de redstone para “ativo com sinal de redstone”.
- A prioridade do primeiro <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (4) deve ser *maior* do que a do segundo barramento de armazenamento. Veja [Prioridade](../ae2_mechanics/import_export_storage.md#storage-priority).
- O <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" /> (5) contém o padrão para duplicar <ItemLink id="witchery:ingredient:130" /> e um <ItemLink id="witchery:ingredient:130" /> inserido manualmente.

  *Padrão*
  <RecipeFor id="witchery:ingredient:130" />

- O segundo <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> (6) usa a configuração padrão.
- O segundo <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (7) é filtrado para “<ItemLink id="witchery:ingredient:130" />”. Sua [prioridade](../ae2_mechanics/import_export_storage.md#storage-priority) é *menor* do que a do primeiro barramento de armazenamento.

## Como Funciona

1. Por conter um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" /> e estar configurado para “emitir um sinal de redstone para fabricar o item”, o <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" /> age como um [padrão](../items_blocks/patterns.md). “<ItemLink id="witchery:ingredient:130" />” aparece no [terminal](../items_blocks/terminals.md) como um item que pode ser [fabricado automaticamente](../ae2_mechanics/autocrafting.md).
2. Quando uma solicitação de fabricação é recebida de um jogador ou do sistema, o emissor de nível padrão é ligado.
3. O primeiro <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> é ativado pelo emissor de nível padrão e extrai os materiais da <ItemLink id="appliedenergistics2:tile.BlockInterface" />.
4. O único <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> na rede que pode armazenar esses materiais é o que está no montador.
5. O <ItemLink id="appliedenergistics2:tile.BlockMolecularAssembler" /> recebe os materiais (com um <ItemLink id="witchery:ingredient:130" /> já lá dentro), inicia a fabricação e produz dois <ItemLink id="witchery:ingredient:130" />.
6. O segundo <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> extrai um <ItemLink id="witchery:ingredient:130" />.
7. O primeiro barramento de armazenamento tem a prioridade mais alta, então <ItemLink id="witchery:ingredient:130" /> retorna ao montador.
8. O segundo <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> extrai um <ItemLink id="witchery:ingredient:130" />.
9. O montador não pode mais aceitar <ItemLink id="witchery:ingredient:130" />, então o segundo <ItemLink id="witchery:ingredient:130" /> entra no barramento de armazenamento de menor prioridade e é enviado para a interface.
10. A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (que não está configurada para armazenar <ItemLink id="witchery:ingredient:130" />) o envia de volta para a rede.