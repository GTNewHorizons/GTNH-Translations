---
navigation:
  parent: ../tricks_example_index.md
  title: Automação de Jogar na Água
  icon: appliedenergistics2:item.ItemMultiMaterial:7
---

# Automação de Jogar na Água

Esta configuração usa uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />, portanto foi feita para funcionar com um sistema de [fabricação automática](../ae2_mechanics/autocrafting.md).

Algumas receitas exigem que um item seja jogado na água. O mesmo design pode lidar com outras receitas que exigem soltar um item em um local. Ele usa um <ItemLink id="appliedenergistics2:item.ItemMultiPart:320" />, um <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" /> e duas [sub-redes de tubulação](pipe_subnet.md) modificadas.

Esta configuração pode ser combinada com a [automação de carregador](charger_automation.md) para produzir <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:1" />.

<GameScene offsetX="-85" offsetY="-70">
  <ImportStructure src="../assets/structures/throw_in_water.snbt" />
  <IsometricCamera yaw="180" pitch="0" />
  <BlockAnnotation pos="1 0 0">
  (1) Interface ME: configuração padrão, com os padrões de processamento relevantes.
  <Row>
    <FloatingImage src="../assets/images/fluix_pattern.png" displayWidth="150" title="Padrão de Fluix" />
  </Row>
  </BlockAnnotation>
  <BoxAnnotation min="0.7 0 0" max="1 1 1">
  (2) Interface: configuração padrão.
  </BoxAnnotation>
  <BoxAnnotation min="0 0.7 0" max="1 1 1">
  (3) Plano de Formação: configurado para soltar itens.
  </BoxAnnotation>
  <BoxAnnotation min="0.027999878 2 -0.0032958984" max="1 2.3 1">
  (4) Plano de Aniquilação: sem interface gráfica (GUI) configurável.
  </BoxAnnotation>
  <BoxAnnotation min="1 1 0" max="2 1.3 1">
  (5) Barramento de Armazenamento: filtrado para as saídas do padrão.
  </BoxAnnotation>
  <DiamondAnnotation pos="2.5 0.5 0.5">
  Para a rede principal ou automação de carregador
  </DiamondAnnotation>
</GameScene>

## Configuração e Padrões

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) está em sua configuração padrão e contém o <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" /> relevante.
  - Para <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:7" />, a receita padrão do NEI é suficiente.
- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (2) está em sua configuração padrão.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:320" /> (3) está configurado para soltar itens.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" /> (4) não possui interface gráfica (GUI) e não pode ser configurado.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (5) é filtrado para as saídas do padrão.

## Como Funciona

1. A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> envia os ingredientes para a <ItemLink id="appliedenergistics2:tile.BlockInterface" /> adjacente na sub-rede verde.
2. A interface, configurada por padrão para não manter nada em estoque, empurra seu conteúdo para o [armazenamento da rede](../ae2_mechanics/import_export_storage.md).
3. O único armazenamento na sub-rede verde é o <ItemLink id="appliedenergistics2:item.ItemMultiPart:320" />, que solta os itens recebidos na água.
4. O <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" /> na sub-rede laranja tenta coletar os itens soltos, mas o <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> está filtrado para aceitar apenas os resultados da fabricação.
5. Os itens se transformam no mundo.
6. O plano de aniquilação agora consegue coletar os itens transformados porque o barramento de armazenamento os aceita.
7. O barramento de armazenamento guarda os resultados na interface ME e os retorna para a rede principal.