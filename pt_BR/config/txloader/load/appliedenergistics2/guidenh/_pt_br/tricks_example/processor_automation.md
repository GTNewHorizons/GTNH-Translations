---
navigation:
  parent: ../tricks_example_index.md
  title: Automação de Processadores
  icon: appliedenergistics2:item.ItemMultiMaterial:23
---

# Automação da Produção de Processadores

Existem várias maneiras de automatizar [processadores](../items_blocks/processors.md), e esta é uma delas.

Este layout geral pode ser feito com qualquer tipo de cano logístico de itens, conduíte, duto ou como o mod o chamar, desde que você possa filtrá-lo.

![O Diagrama de Fluxo do Processo](../assets/images/processor_flow_diagram.png)

Aqui está detalhado como fazer isso usando apenas o AE2, com ["sub-redes de tubulação"](pipe_subnet.md).

Observe que, como isso usa uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />, o objetivo é integrar na sua configuração de [autocriação](../ae2_mechanics/autocrafting.md). Se você quiser apenas automatizar um processador de forma independente, substitua a Interface ME por outro barril e coloque os ingredientes diretamente no barril superior.

Isso acaba sendo retrocompatível com versões anteriores do AE2, porque mesmo que os <ItemLink id="appliedenergistics2:tile.BlockInscriber" />s sejam direcionais por face, as sub-redes de tubulação ainda inserem e extraem pelas faces corretas.

## Uma Lição Sobre Codificação de Padrões

Frequentemente, o [padrão](../items_blocks/patterns.md) que você precisa codificar **NÃO VAI CORRESPONDER AO QUE VOCÊ VÊ NO NEI**, nem ao que o NEI gera quando você clica no botão +. Neste caso, o NEI vai gerar 2 padrões separados, um para os componentes impressos e outro para a montagem final, e o padrão dos componentes impressos incluirá uma [prensa](../items_blocks/presses.md). Não é isso que queremos, porque não é isso que a configuração vai fazer. Queremos 1 padrão que receba os recursos brutos e entregue o processador pronto, e como a prensa já está no inscrito, não devemos colocá-la no padrão.

---

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/structures/processor_automation.snbt" />

  <BoxAnnotation color="#dddddd" min="5 1 0" max="6 2 1">
  (1) Interface ME: Em sua configuração padrão, com os padrões de processamento relevantes.

  <Row>
    <FloatingImage src="../assets/images/logic_pattern.png" displayWidth="150" title="Padrão de Lógica" />
    <FloatingImage src="../assets/images/calculation_pattern.png" displayWidth="150" title="Padrão de Cálculo" />
    <FloatingImage src="../assets/images/engineering_pattern.png" displayWidth="150" title="Padrão de Engenharia" />
  </Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4.7 2 0" max="5 3 1">
  (2) Barramento de Armazenamento #1: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 0" max="4.3 2 1">
  (3) Barramento de Exportação #1: Filtrado para Silício, possui 2 Cartões de Aceleração
  <Row><ItemImage id="gregtech:gt.metaitem.01:17020" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 4 0" max="4.3 3 1">
  (4) Barramento de Exportação #2: Filtrado para Barra de Ouro, possui 2 Cartões de Aceleração
  <Row><ItemImage id="minecraft:gold_ingot" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 5 0" max="4.3 4 1">
  (5) Barramento de Exportação #3: Filtrado para Cristal de Quartzo Certus, possui 2 Cartões de Aceleração
  <Row><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:10" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 6 0" max="4.3 5 1">
  (6) Barramento de Exportação #4: Filtrado para Diamante, possui 2 Cartões de Aceleração
  <Row><ItemImage id="minecraft:diamond" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 3 0" max="2 2 1">
  (7) Barramento de Exportação #5: Filtrado para Pó de Redstone, possui 2 Cartões de Aceleração
  <Row><ItemImage id="minecraft:redstone" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 0" max="3 2 1">
  (8) Inscrito #1: Em sua configuração padrão. Possui uma Prensa de Silício e 4 Cartões de Aceleração
  <Row><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:19" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 3 0" max="3 4 1">
  (9) Inscrito #2: Em sua configuração padrão. Possui uma Prensa de Lógica e 4 Cartões de Aceleração
  <Row><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:15" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 4 0" max="3 5 1">
  (10) Inscrito #3: Em sua configuração padrão. Possui uma Prensa de Cálculo e 4 Cartões de Aceleração
  <Row><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:13" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 5 0" max="3 6 1">
  (11) Inscrito #4: Em sua configuração padrão. Possui uma Prensa de Engenharia e 4 Cartões de Aceleração
  <Row><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:14" scale="2" /> <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 2 0" max="1 3 1">
  (12) Inscrito #5: Em sua configuração padrão. Possui 4 Cartões de Aceleração
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 2 0" max="3 1 1">
  (13) Barramento de Importação #1: Em sua configuração padrão, possui 2 Cartões de Aceleração
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 4 0" max="3 3 1">
  (14) Barramento de Importação #2: Em sua configuração padrão, possui 2 Cartões de Aceleração
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 5 0" max="3 4 1">
  (15) Barramento de Importação #3: Em sua configuração padrão, possui 2 Cartões de Aceleração
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 6 0" max="3 5 1">
  (16) Barramento de Importação #4: Em sua configuração padrão, possui 2 Cartões de Aceleração
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 3 0" max="1 3.3 1">
  (17) Barramento de Armazenamento #2: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 1.7 0" max="1 2 1">
  (18) Barramento de Armazenamento #3: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 0" max="0.7 3 1">
  (19) Barramento de Importação #5: Em sua configuração padrão, possui 2 Cartões de Aceleração
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="5 0.7 0" max="6 1 1">
  (20) Barramento de Armazenamento #4: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3.3 2.7 0.3" max="3.7 3 0.7">
  A Fibra de Quartzo alimenta todos os 3 inscritos porque os inscritos agem como cabos e, assim, transmitem energia
  </BoxAnnotation>

  <DiamondAnnotation pos="7 1.5 0.5" color="#00ff00">
  Para a Rede Principal
  </DiamondAnnotation>

  <IsometricCamera yaw="185" pitch="5" />
</GameScene>

## Configurações

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) está em sua configuração padrão, com os <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" />s relevantes.
  Observe que os padrões vão direto dos recursos brutos até o processador concluído, e **NÃO** incluem a [prensa](../items_blocks/presses.md).

  ![Padrão de Lógica](../assets/images/logic_pattern.png)
  ![Padrão de Cálculo](../assets/images/calculation_pattern.png)
  ![Padrão de Engenharia](../assets/images/engineering_pattern.png)

- Os <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" />s (2, 17, 18, 20) estão em suas configurações padrão.
- Os <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" />s (3-7) são filtrados para o ingrediente correspondente. Eles possuem 2 <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:30" />s.
<Row>
  <ItemImage id="gregtech:gt.metaitem.01:17020" scale="2" />
  <ItemImage id="minecraft:gold_ingot" scale="2" />
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:10" scale="2" />
  <ItemImage id="minecraft:diamond" scale="2" />
  <ItemImage id="minecraft:redstone" scale="2" />
</Row>
- Os <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" />s (13-16, 19) estão em suas configurações padrão. Eles possuem 2 <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:30" />s.
- Os <ItemLink id="appliedenergistics2:tile.BlockInscriber" />s estão em suas configurações padrão. Eles possuem a [prensa](../items_blocks/presses.md) correspondente e 4 <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:30" />s.
<Row>
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:19" scale="2" />
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:15" scale="2" />
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:13" scale="2" />
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:14" scale="2" />
</Row>

## Como Funciona

1. A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> empurra os ingredientes para o barril.
2. A primeira [sub-rede de tubulação](pipe_subnet.md) (laranja) puxa o silício, o pó de redstone e o ingrediente do processador correspondente (Barra de Ouro, Cristal de Quartzo Certus ou Diamante) para fora do barril e os coloca no <ItemLink id="appliedenergistics2:tile.BlockInscriber" /> correspondente.
3. Os quatro primeiros <ItemLink id="appliedenergistics2:tile.BlockInscriber" />s fabricam o <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:20" /> e o <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:22" />, <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:23" /> ou <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:24" />.
4. A segunda e a terceira [sub-redes de tubulação](pipe_subnet.md) (verde) pegam os circuitos impressos dos quatro primeiros <ItemLink id="appliedenergistics2:tile.BlockInscriber" />s e os colocam no quinto <ItemLink id="appliedenergistics2:tile.BlockInscriber" /> de montagem final.
5. O quinto <ItemLink id="appliedenergistics2:tile.BlockInscriber" /> monta o [processador](../items_blocks/processors.md).
6. A quarta [sub-rede de tubulação](pipe_subnet.md) (roxa) coloca o processador na Interface ME, devolvendo-o para a rede principal.