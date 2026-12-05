---
navigation:
  parent: ../tricks_example_index.md
  title: Automação de Carregador
  icon: appliedenergistics2:tile.BlockCharger
---

# Automação de Carregador

Esta configuração usa uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />, portanto foi projetada para funcionar com um sistema de [autocriação](../ae2_mechanics/autocrafting.md). Para um <ItemLink id="appliedenergistics2:tile.BlockCharger" /> independente, use funis, baús ou outro cano de itens.

A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> envia os ingredientes para o carregador. Uma [sub-rede de tubulação](pipe_subnet.md) ou outro cano de itens retorna o resultado carregado para a interface.

<GameScene>
  <ImportStructure src="../assets/structures/charger_automation.snbt" />
  <BlockAnnotation pos="1 0 0">
  (1) Interface ME: configuração padrão, com o padrão relevante. Ela também fornece energia.

  <FloatingImage src="../assets/images/charger_pattern.png" displayWidth="150" title="Padrão de Carregador" />
  </BlockAnnotation>
  <BoxAnnotation min="0.25 1 0.25" max="0.75 1.3 0.75">
  (2) Barramento de Importação: configuração padrão.
  </BoxAnnotation>
  <BoxAnnotation min="1.15 1 0.15" max="1.85 1.25 0.85">
  (3) Barramento de Armazenamento: configuração padrão.
  </BoxAnnotation>
</GameScene>

## Configuração

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) está em sua configuração padrão e contém o <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" /> relevante. Ela também alimenta o <ItemLink id="appliedenergistics2:tile.BlockCharger" />, como um [cabo](../items_blocks/cables.md).

  <FloatingImage src="../assets/images/charger_pattern.png" displayWidth="150" title="Padrão de Carregador" />

- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> (2) está em sua configuração padrão.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (3) está em sua configuração padrão.

## Como Funciona

1. A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> envia os ingredientes para o <ItemLink id="appliedenergistics2:tile.BlockCharger" />.
2. O carregador carrega o item.
3. O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> na sub-rede verde puxa o resultado e tenta armazená-lo no [armazenamento da rede](../ae2_mechanics/import_export_storage.md).
4. O único armazenamento na sub-rede verde é o <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />, que envia o resultado de volta para a Interface ME e depois para a rede principal.