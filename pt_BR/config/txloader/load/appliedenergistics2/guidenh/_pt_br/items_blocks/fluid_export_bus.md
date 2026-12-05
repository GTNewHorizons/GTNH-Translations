---
navigation:
  parent: /items_blocks_index.md
  title: Barramento de Exportação de Fluidos ME
  icon: ae2fc:part_fluid_export
categories:
- devices
item_ids:
- ae2fc:part_fluid_export
---

# Barramento de Exportação de Fluidos ME

<ItemImage id="ae2fc:part_fluid_export" scale="4" />

*"Poder misterioso do AE2FC"*

Este dispositivo extrai itens e fluidos (e tipos de materiais adicionais quando suportados por um addon) do [armazenamento
da rede](../ae2_mechanics/import_export_storage.md) e os empurra para o contêiner conectado.

Para reduzir a sobrecarga, o barramento entra em um modo de suspensão de baixa frequência quando esteve inativo recentemente. Após uma exportação
bem-sucedida, ele retorna à velocidade máxima, realizando quatro operações por segundo.

Ele é uma [subparte de cabo](../ae2_mechanics/cables_subparts.md).

## Configurações de Filtro

Por padrão, nada é exportado. Adicionar um item a um espaço de filtro cria uma lista branca e permite apenas o item selecionado.
Itens e fluidos podem ser arrastados diretamente do NEI para um espaço de filtro, mesmo quando você não os possui no momento.
Clique com o botão direito com um contêiner de fluido, como um balde ou tanque, para definir um filtro de fluido em vez de filtrar o contêiner em si.

## Suporte a Melhorias

O barramento suporta estes [cartões de melhoria](upgrade_cards.md):

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:27" /> aumenta o número de espaços de filtro.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:30" /> aumenta a quantidade transferida por operação.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:31" /> altera o filtro para uma lista negra.
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" /> solicita [autocriação](../ae2_mechanics/autocrafting.md), com opções para usar itens armazenados primeiro ou sempre criar novos.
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

<RecipeFor id="ae2fc:part_fluid_export" />