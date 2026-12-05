---
navigation:
  parent: /items_blocks_index.md
  title: Bancada de Células
  icon: appliedenergistics2:tile.BlockCellWorkbench
categories:
- machines
item_ids:
- appliedenergistics2:tile.BlockCellWorkbench
---

# Bancada de Células

<ItemImage id="appliedenergistics2:tile.BlockCellWorkbench" scale="4" />

A Bancada de Células pode ser usada para configurar [células de armazenamento](storage_cells.md) e <ItemLink id="appliedenergistics2:item.ItemViewCell" />.

Você pode instalar [cartões de melhoria](upgrade_cards.md) nas células ou configurar "partições" para restringir os tipos de itens que a célula pode armazenar.

Se você não tiver o item ou fluido necessário, pode arrastá-lo do NEI para colocá-lo no slot de filtro.

Usar um contêiner de fluido, como um balde de ferro ou tanque de fluido, enquanto pressiona <Color id="YELLOW"><KeyBind id="key.container_interaction.desc" /></Color> definirá o fluido como filtro em vez do item balde de ferro ou tanque.

## Configurações

A Bancada de Células possui vários botões no canto superior esquerdo e no canto superior direito. Alguns botões são exibidos apenas para células que suportam o recurso correspondente:

- **Limpar**: Limpa todas as configurações de partição na bancada.
- **Particionar Armazenamento**: Preenche automaticamente os slots de partição com base nos itens atualmente armazenados na célula.
- **Modo de Cópia**: Determina se as configurações de partição da bancada são mantidas quando a célula é removida. Elas são limpas por padrão. Quando a retenção está ativada, as mesmas configurações de partição podem ser copiadas para outras células. Se a nova célula já possuir configurações de partição, as próprias configurações da célula têm prioridade.
- **Comparação Difusa**: Disponível quando um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:29" showIcon="left" linksTo="../items_blocks/upgrade_cards.md#Fuzzy Card"/> está instalado. Ajusta como as partições realizam a correspondência difusa.
- **Filtro de Dicionário de Minérios**: Disponível quando um <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:55" showIcon="left" linksTo="../items_blocks/upgrade_cards.md#Ore Dictionary Filter Card"/> está instalado. Permite inserir nomes do dicionário de minérios para filtragem. Quando ativado, os slots de partição normais ficam ocultos e ele tem prioridade sobre o modo difuso.
- **Restrição de Célula**: Clique para abrir a interface de configurações de restrição:
  - **Contagem Máxima de Itens**: Limita o número total de itens armazenados na célula, em vez de limitar cada tipo de item separadamente.
  - **Tipos Máximos de Itens**: Limita o número de tipos de itens diferentes que a célula pode armazenar.

  Inserir `0` desativa a restrição correspondente. Os valores de restrição não podem exceder a própria capacidade da célula ou o número máximo de tipos de itens. Clique no botão de redefinir para limpar ambas as restrições.

## Receita

<RecipeFor id="appliedenergistics2:tile.BlockCellWorkbench" />