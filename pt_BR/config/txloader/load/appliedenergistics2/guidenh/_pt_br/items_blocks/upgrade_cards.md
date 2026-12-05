---
navigation:
  parent: /items_blocks_index.md
  title: Cartões de Melhoria
  icon: appliedenergistics2:item.ItemMultiMaterial:25
  position: 410
categories:
- tools
item_ids:
- appliedenergistics2:item.ItemMultiMaterial:25
- appliedenergistics2:item.ItemMultiMaterial:28
- appliedenergistics2:item.ItemMultiMaterial:26
- appliedenergistics2:item.ItemMultiMaterial:27
- appliedenergistics2:item.ItemMultiMaterial:68
- appliedenergistics2:item.ItemMultiMaterial:29
- appliedenergistics2:item.ItemMultiMaterial:30
- appliedenergistics2:item.ItemMultiMaterial:31
- appliedenergistics2:item.ItemMultiMaterial:53
- appliedenergistics2:item.ItemMultiMaterial:69
- appliedenergistics2:item.ItemMultiMaterial:64
- appliedenergistics2:item.ItemMultiMaterial:54
- appliedenergistics2:item.ItemMultiMaterial:55
- appliedenergistics2:item.ItemMultiMaterial:56
- appliedenergistics2:item.ItemMultiMaterial:63
- appliedenergistics2:item.ItemMultiMaterial:65
- appliedenergistics2:item.ItemMultiMaterial:66
- appliedenergistics2:item.ItemMultiMaterial:67
---

# Cartões de Melhoria
<Column>
  <Row>
    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:26" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:27" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:68" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:29" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:56" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:67" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:31" scale="2" />
  </Row>

  <Row>
    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:53" scale="2" />   
   
    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:69" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:54" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:55" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:64" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:63" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:65" scale="2" />

    <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:66" scale="2" />
  </Row>
</Column>
Cartões de melhoria alteram o comportamento de dispositivos e máquinas do AE2, aumentando sua velocidade, melhorando sua capacidade de filtro, ativando controle por redstone, etc.

## Componentes de Cartão

<Row>
  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:25" scale="2" />

  <ItemImage id="appliedenergistics2:item.ItemMultiMaterial:28" scale="2" />
</Row>

Cartões de melhoria são criados usando um Cartão Básico ou um Cartão Avançado como base.

<Row>
  <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:25" />

  <RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:28" />
</Row>

## Cartão de Redstone

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:26" scale="2" />

Cartões de Redstone adicionam controle por redstone a um dispositivo, incluindo uma chave na interface gráfica para alternar entre modos de redstone.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:26" />

## Cartão de Capacidade

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:27" scale="2" />

Cartões de Capacidade aumentam o número de slots de filtro em Barramentos de Importação, Barramentos de Exportação, Barramentos de Armazenamento e Planos de Formação.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:27" />

## Cartão de Anulação por Excesso

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:68" scale="2" />

Cartões de Anulação por Excesso podem ser aplicados a [Células de Armazenamento](storage_cells.md) em uma <ItemLink id="appliedenergistics2:tile.BlockCellWorkbench" />.
Eles deletam os itens que chegam quando a célula está cheia. Certifique-se de [particionar](cell_workbench.md) suas células primeiro.
Quando combinados com um Cartão de Distribuição Igualitária, um item é anulado assim que sua própria partição estiver cheia, mesmo que outras partições ainda tenham espaço.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:68" />

## Cartão Difuso

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:29" scale="2" />

Cartões Difusos permitem que dispositivos e ferramentas filtrados façam correspondência por durabilidade e/ou ignorem o NBT do item. Isso permite exportar
todos os machados de ferro independentemente da durabilidade ou encantamentos, ou exportar apenas espadas de diamante danificadas em vez das totalmente reparadas.

Abaixo está um exemplo de como os modos de comparação difusa de durabilidade funcionam. O lado esquerdo mostra a configuração do barramento e a linha superior mostra o item comparado.

| 25%                    | Picareta 10% Danificada | Picareta 30% Danificada | Picareta 80% Danificada | Picareta Totalmente Reparada |
| :--------------------: | :---------------------: | :---------------------: | :---------------------: | :--------------------------: |
| Picareta Quase Quebrada | ✔                       | \*\*\*\*                | \*\*\*\*                | \*\*\*\*                     |
| Picareta Totalmente Reparada | \*\*\*\*             | ✔                       | ✔                       | ✔                            |

---

| 50%                    | Picareta 10% Danificada | Picareta 30% Danificada | Picareta 80% Danificada | Picareta Totalmente Reparada |
| :--------------------: | :---------------------: | :---------------------: | :---------------------: | :--------------------------: |
| Picareta Quase Quebrada | ✔                       | ✔                       | \*\*\*\*                | \*\*\*\*                     |
| Picareta Totalmente Reparada | \*\*\*\*             | \*\*\*\*                | ✔                       | ✔                            |

---

| 75%                    | Picareta 10% Danificada | Picareta 30% Danificada | Picareta 80% Danificada | Picareta Totalmente Reparada |
| :--------------------: | :---------------------: | :---------------------: | :---------------------: | :--------------------------: |
| Picareta Quase Quebrada | ✔                       | ✔                       | \*\*\*\*                | \*\*\*\*                     |
| Picareta Totalmente Reparada | \*\*\*\*             |                         | ✔                       | ✔                            |

---

| 99%                    | Picareta 10% Danificada | Picareta 30% Danificada | Picareta 80% Danificada | Picareta Totalmente Reparada |
| :--------------------: | :---------------------: | :---------------------: | :---------------------: | :--------------------------: |
| Picareta Quase Quebrada | ✔                       | ✔                       | ✔                       | \*\*\*\*                     |
| Picareta Totalmente Reparada | \*\*\*\*             | \*\*\*\*                | \*\*\*\*                | ✔                            |

---

| Ignorar                | Picareta 10% Danificada | Picareta 30% Danificada | Picareta 80% Danificada | Picareta Totalmente Reparada |
| :--------------------: | :---------------------: | :---------------------: | :---------------------: | :--------------------------: |
| Picareta Quase Quebrada | ✔                       | ✔                       | ✔                       | **✔**                        |
| Picareta Totalmente Reparada | **✔**                  | **✔**                   | **✔**                   | ✔                            |

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:29" />

## Cartão de Aceleração

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:30" scale="2" />

Cartões de Aceleração agilizam os processos. Eles permitem que Barramentos de Importação e Exportação movam mais itens por operação e fazem com que Inscritores
e Montadores Moleculares trabalhem mais rápido.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:30" />

## Cartão de Hiperaceleração

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:56" scale="2" />

Cartões de Hiperaceleração são uma versão mais rápida dos Cartões de Aceleração normais, mas só podem ser usados na Porta ME-IO,
Barramentos de Importação/Exportação ME e Barramentos de Importação/Exportação de Fluidos ME.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:56" />

## Cartão de Aceleração Superluminal

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:67" scale="2" />

O Cartão de Aceleração Superluminal é o cartão AE mais rápido para mover itens ou fluidos, mas só pode ser usado na
Porta ME-IO e em Barramentos de Importação/Exportação ME.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:67" />

## Cartão Inversor

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:31" scale="2" />

Cartões Inversores alternam o filtro de um dispositivo ou ferramenta do modo de lista branca para o modo de lista negra.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:31" />

## Cartão de Criação

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:53" scale="2" />

Cartões de Criação permitem que o dispositivo envie solicitações ao seu sistema de [autocriação](../ae2_mechanics/autocrafting.md)
para os itens de que precisa.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:53" />

## Cartão de Distribuição Igualitária

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:69" scale="2" />

Cartões de Distribuição Igualitária podem ser aplicados a [Células de Armazenamento](storage_cells.md) em uma <ItemLink id="appliedenergistics2:tile.BlockCellWorkbench" />.
Eles dividem a célula em partições iguais com base em como o cartão é [particionado](cell_workbench.md), o que impede que um único tipo de item preencha a célula inteira.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:69" />

## Cartão de Capacidade de Padrão

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:54" scale="2" />

Cada Cartão de Capacidade de Padrão fornece 9 slots de padrão adicionais à interface, até o máximo de 3 cartões por interface.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:54" />

## Cartão de Filtro de Dicionário de Minérios

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:55" scale="2" />

Permite filtrar por entrada do Dicionário de Minérios e suporta correspondência por expressão regular.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:55" />

## Cartão Adesivo

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:64" scale="2" />

Quaisquer itens, fluidos ou essência particionados nesta célula só poderão ser armazenados em células ou Barramentos de Armazenamento que também possuam Cartões Adesivos, e em nenhum outro lugar na rede.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:64" />

## Cartão de Bloqueio Avançado

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:63" scale="2" />

Cartões de Bloqueio Avançado estendem o bloqueio para toda a rede ME conectada em vez de apenas inventários adjacentes. Quando ativada, a interface impede que ingredientes de receita sejam inseridos se a rede de destino já contiver os itens ou fluidos relevantes.

No modo Padrão, o bloqueio é disparado apenas quando itens ou fluidos relevantes para a receita estão presentes na rede (excluindo catalisadores como lentes, circuitos ou moldes).

No modo Livre, o bloqueio é disparado pela presença de qualquer item ou fluido na rede.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:63" />

## Cartão de Bloqueio

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:65" scale="2" />

Este cartão possui 4 modos:

-   Modo 1: Nunca bloqueia a criação
-   Modo 2: Bloqueia a criação até que um pulso de redstone seja recebido
-   Modo 3: Bloqueia a criação quando um sinal de redstone está presente
-   Modo 4: Bloqueia a criação quando não há sinal de redstone presente

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:65" />

## Cartão de Criação Falsa

<ItemImage id="appliedenergistics2:item.ItemMultiMaterial:66" scale="2" />

Se uma Interface estiver equipada com este cartão, ela conclui imediatamente a **tarefa de criação** após enviá-la, sem aguardar o retorno do resultado. Isso só funciona se a saída final da tarefa enviada for o produto pretendido.

<RecipeFor id="appliedenergistics2:item.ItemMultiMaterial:66" />