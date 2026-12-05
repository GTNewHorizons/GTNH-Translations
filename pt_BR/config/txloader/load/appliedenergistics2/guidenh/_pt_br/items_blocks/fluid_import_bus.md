---
navigation:
  parent: /items_blocks_index.md
  title: Barramento de Importação de Fluidos ME
  icon: ae2fc:part_fluid_import
categories:
- devices
item_ids:
- ae2fc:part_fluid_import
---

# Barramento de Importação de Fluidos ME

<ItemImage id="ae2fc:part_fluid_import" scale="4" />

*"Poder misterioso do AE2FC"*

O barramento de importação extrai itens e fluidos de um contêiner adjacente (e tipos de materiais adicionais quando suportados por um
addon) e os armazena no [armazenamento da rede](../ae2_mechanics/import_export_storage.md).

Para reduzir a latência, o barramento entra em um modo de suspensão de baixa frequência quando não importa nada recentemente. Importar um item
o desperta e o retorna à velocidade máxima, realizando quatro operações por segundo.

Ele é uma [subparte de cabo](../ae2_mechanics/cables_subparts.md).

## Configurações de Filtro

Por padrão, todos os itens acessíveis são importados. Adicionar um item a um espaço de filtro ativa o modo de lista branca e permite apenas aquele
item. Itens podem ser arrastados do NEI para um espaço de filtro mesmo quando você não os possui. Clique com o botão direito com um contêiner de fluido, como
um balde ou tanque, para definir um filtro de fluido em vez de filtrar o item do contêiner.

## Suporte a Melhorias

O barramento suporta estes [cartões de melhoria](upgrade_cards.md):

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:27" /> aumenta o número de espaços de filtro.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:29" /> aumenta a quantidade transferida por operação.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:31" /> altera o filtro para uma lista negra.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:26" /> adiciona controle por redstone (ativação por sinal alto, baixo ou pulso).

## Taxa de Transferência

| Cartões de velocidade | Quantidade por operação |
| :--- | :--- |
| 0 | 1 |
| 1 | 8 |
| 2 | 32 |
| 3 | 64 |
| 4 | 96 |

## Receita

<RecipeFor id="ae2fc:part_fluid_import" />