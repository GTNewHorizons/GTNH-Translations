---
navigation:
  title: Dicas e Truques
  position: 20
---

# Dicas e Truques

Um monte de pequenas recomendações aleatórias

- Remova o Optifine.
- Você pode girar e dar zoom nas cenas do guia que possuem os botões de zoom e de ocultar/exibir anotações.
- Mantenha sua rede em formato de árvore e evite loops.
- Mantenha [dispositivos](ae2_mechanics/devices.md) de bloco inteiro em grupos de 8 ou menos, a menos que você entenda profundamente como os [canais](ae2_mechanics/channels.md) são roteados por uma rede.
- Escolha uma madeira e use sempre a mesma em todos os seus [padrões](items_blocks/patterns.md). Ativar substituições às vezes funciona, mas usar o mesmo tipo de madeira em tudo reduz bastante a dor de cabeça.
- Adicione uma [célula de energia](items_blocks/energy_cells.md) para que sua rede consiga lidar com picos de energia.
- Você pode usar água no <ItemLink id="appliedenergistics2:tile.BlockCondenser" />.
- A melhor maneira de manter sua rede limpa é não colocar espólios aleatórios de mobs, como espadas e armaduras, dentro dela. Cada combinação única de encantamento e durabilidade conta como um [tipo](ae2_mechanics/bytes_and_types.md) diferente.
- Deve ocorrer um evento de "item entrando no sistema" ao retornar o resultado de um [padrão de processamento](items_blocks/patterns.md), como por meio de um <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" />, uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> ou um espaço de retorno de interface. Você não pode simplesmente canalizar o resultado para um baú com um <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> acoplado a ele.
- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> envia lotes completos de receitas para um inventário adjacente. Isso é útil para garantir que as máquinas não recebam lotes parciais, mas às vezes você quer que os ingredientes vão para vários lugares. Você pode conseguir isso usando múltiplas interfaces ou uma <ItemLink id="appliedenergistics2:tile.BlockInterface" /> como uma [sub-rede de tubulação](tricks_example/pipe_subnet.md).