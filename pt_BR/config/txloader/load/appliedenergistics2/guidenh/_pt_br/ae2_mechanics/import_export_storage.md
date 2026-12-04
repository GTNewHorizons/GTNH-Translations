---
navigation:
  parent: /ae2_mechanics_index.md
  title: Importação, Exportação e Armazenamento
  icon: appliedenergistics2:item.ItemMultiPart:240
item_ids:
- appliedenergistics2:item.ItemMultiPart:260
- ae2fc:part_fluid_export
- thaumicenergistics:part.base:3
- appliedenergistics2:item.ItemMultiPart:240
- ae2fc:part_fluid_import
- thaumicenergistics:part.base
- appliedenergistics2:item.ItemMultiPart:220
- ae2fc:part_fluid_storage_bus
- thaumicenergistics:part.base:2
---

{/* most of the content on this page should be moved to individual item pages (items_blocks directory); should be rewritten in the future*/}

# Importação, Exportação e Armazenamento

> [!NOTE]
> Alguns links estão quebrados devido às suas páginas ainda não terem sido escritas no momento. Ajude a apoiar o desenvolvimento do GTNH contribuindo no [GitHub](https://github.com/GTNewHorizons/GTNH-Guide-Pack)!

## "Importar" e "Exportar", "Ler" e "Escrever"

No AE, todos os usos de **importar** e **exportar** são definidos em relação à própria rede ME. **Importar** significa trazer algo para dentro da rede ME, enquanto **exportar** significa mover algo para fora da rede ME em direção ao mundo externo. Por exemplo, um Barramento de Exportação ME exporta conteúdos da rede ME para um inventário externo.

Os conceitos de "Ler" e "Escrever" também giram em torno da rede ME. Ler significa que a Rede ME lê de outros inventários, e escrever significa que a Rede ME escreve em outros, assim como um computador faria. O mesmo se aplica a "Somente Leitura" e "Somente Escrita". Por exemplo, quando um Barramento de Armazenamento em uma rede é definido como "Somente Leitura", a Rede ME pode apenas ler o alvo daquele Barramento de Armazenamento e não pode colocar conteúdos nele; "Somente Escrita" é exatamente o oposto.

# Barramentos
O AE2 fornece subpartes de [cabos](../items_blocks/cables.md) para lidar com a logística entre a rede ME e o mundo externo.

## Barramentos de Importação e Barramentos de Exportação
<ItemLink id="appliedenergistics2:item.ItemMultiPart:240" showIcon="left" />, <ItemLink id="ae2fc:part_fluid_import" showIcon="left" />, <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" showIcon="left" /> e <ItemLink id="ae2fc:part_fluid_export" showIcon="left" /> podem interagir com itens ou fluidos entre o armazenamento AE e recipientes externos.

Conectá-los a um cabo adjacente a um recipiente permite a troca de itens e fluidos entre a Rede ME e o recipiente externo.

<GameScene zoom="4" width="300" rotateX="-10" rotateY="0">
    <ImportStructure src="../assets/structures/io_system_import_export.snbt" />
</GameScene>

No GTNH, os Barramentos ME podem interagir com os Barramentos e Escotilhas de Entrada/Saída do GregTech sob as seguintes regras:
- Barramentos de Itens ME <Color id="Red">só</Color> podem interagir com itens quando conectados à face frontal de um Barramento do GT.
- Barramentos de Itens ME <Color id="Red">só</Color> podem interagir com itens quando conectados à face frontal de uma Escotilha de Fluido do GT.
- Barramentos de Fluidos ME podem interagir com fluidos quando conectados a qualquer face de uma Escotilha de Fluido do GT.

## Barramentos de Armazenamento
<ItemLink id="appliedenergistics2:item.ItemMultiPart:220" showIcon="left" /> e <ItemLink id="ae2fc:part_fluid_storage_bus" showIcon="left" /> podem ler itens ou fluidos de recipientes conectados para dentro da rede ME, agindo como um "disco rígido externo" para o seu armazenamento AE.

<GameScene zoom="4" width="300" rotateX="-10" rotateY="0">
    <ImportStructure src="../assets/structures/io_system_storage_bus.snbt" />
</GameScene>

Os usos dos Barramentos de Armazenamento vão muito além de simplesmente expor armazenamento externo. Especialmente no GTNH, eles são uma parte central da automação.

## Outros Barramentos
O GTNH adiciona Barramentos de Essência ao AE2 para dar suporte ao Thaumcraft 4. Você pode usar o sistema AE para armazenar e automatizar essência.
Veja <ItemLink id="thaumicenergistics:part.base" showIcon="left" />, <ItemLink id="thaumicenergistics:part.base:3" showIcon="left" /> e <ItemLink id="thaumicenergistics:part.base:2" showIcon="left" /> para mais detalhes.

# Prioridade de Armazenamento
Todos os Barramentos de Armazenamento podem ter sua prioridade ajustada no canto superior direito de sua interface. Em uma rede ME, a prioridade é um número inteiro. Valores mais altos fazem o sistema de logística preferir armazenar itens ou fluidos ali, enquanto valores mais baixos fazem ele preferir retirar itens ou fluidos de lá primeiro.

O exemplo a seguir pode ajudar a esclarecer o conceito. Suponha que existam dois baús na rede, cada um com um Barramento de Armazenamento de prioridade diferente conectado, e cada um contenha uma <ItemLink id="minecraft:stone" showIcon="left" />:
- Quando você importa uma Pedra para a Rede ME, o AE a armazenará no baú com a prioridade mais alta.
- Quando você retira uma Pedra da Rede ME, o AE a extrairá primeiro do baú com a prioridade mais baixa.
- Quando você usa a [fabricação automática](./autocrafting.md) para uma solicitação que exige Pedra como material, o AE usará primeiro a Pedra do baú com a prioridade mais baixa.

Além dos Barramentos de Armazenamento, a prioridade do <ItemLink id="appliedenergistics2:tile.BlockDrive" showIcon="left" /> também pode ser ajustada.

# Cartões de Melhoria
Todos os Barramentos ME podem aceitar [cartões de melhoria](./upgrade_card.md) para obter ajustes funcionais adicionais. Passar o cursor do mouse sobre os espaços de cartões no canto superior direito da interface de um barramento mostrará quais cartões de melhoria aquele barramento suporta, e as descrições dos diferentes cartões de melhoria também listam os tipos de barramentos aos quais se aplicam.