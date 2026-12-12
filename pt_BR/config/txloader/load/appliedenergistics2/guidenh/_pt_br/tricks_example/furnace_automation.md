---
navigation:
  parent: ../tricks_example_index.md
  title: Automação de Fornalha
  icon: minecraft:furnace
---

# Automação de Fornalha

Observe que, como isso usa uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />, foi feito para se integrar à sua configuração de [fabricação automática](../ae2_mechanics/autocrafting.md). Se você só quiser automatizar uma fornalha de forma independente, use funis, baús e coisas do tipo.

A automação de uma <ItemLink id="minecraft:furnace" /> é um pouco mais complexa do que a automação de máquinas mais simples, como um [carregador](charger_automation.md).
Uma fornalha requer entrada por dois lados separados e extração por um terceiro. O item a ser fundido deve ser inserido pela face superior,
o combustível deve ser inserido por uma face lateral e o resultado deve ser puxado pela parte inferior.

Isso poderia ser feito através de uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />
no topo, um <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" /> na lateral para inserir combustível constantemente e um <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> na
parte inferior para importar os resultados para a rede. No entanto, isso usa 3 [canais](../ae2_mechanics/channels.md).

Veja como você pode fazer isso com apenas 1 canal:

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/furnace_automation.snbt" />

  <BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
  (1) Interface ME: A variante direcional, obtida usando uma chave inglesa de quartzo certus, com os padrões de processamento relevantes.

  <FloatingImage src="../assets/images/furnace_pattern.png" displayWidth="150" title="Padrão de Ferro" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
  (2) Interface: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 1 0" max="1.3 2 1">
  (3) Barramento de Armazenamento nº 1: Filtrado para carvão.
  <ItemImage id="minecraft:coal" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 2 0" max="1 2.3 1">
  (4) Barramento de Armazenamento nº 2: Filtrado para bloquear carvão (lista negra), usando um cartão inversor.
  <Row><ItemImage id="minecraft:coal" scale="2" /><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:31" scale="2" /></Row>
  </BoxAnnotation>

  <DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
  Para a Rede Principal
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Configurações

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) está em sua configuração padrão, com os <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" />s relevantes.
    Ela se torna direcional ao usar uma chave inglesa de quartzo nela.

  ![Padrão de Ferro](../assets/images/furnace_pattern.png)

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (2) está em sua configuração padrão.
- O primeiro <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (3) é filtrado para carvão, ou qualquer combustível que você queira usar.
- O segundo <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (4) é filtrado para bloquear o combustível que você está usando (lista negra), usando um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:31" />.

## Como Funciona

1. A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> empurra os ingredientes para a interface.
   (Na verdade, como uma otimização, ela empurra diretamente através dos barramentos de armazenamento como se fossem extensões das faces do provedor. Os itens nunca entram de fato na interface.)
2. A interface está configurada para não armazenar nada, então ela tenta empurrar os ingredientes para o [armazenamento da rede](../ae2_mechanics/import_export_storage.md).
3. O único armazenamento na sub-rede verde são os <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />s. O barramento filtrado para carvão coloca o carvão no espaço de combustível da fornalha pela face lateral.
    O barramento filtrado para NÃO aceitar carvão coloca os itens a serem fundidos no espaço superior, pela face de cima.
4. A fornalha faz o seu trabalho de fornalha.
5. O funil puxa os resultados pela parte inferior da fornalha e os coloca nos espaços de retorno do provedor, retornando-os à rede principal.