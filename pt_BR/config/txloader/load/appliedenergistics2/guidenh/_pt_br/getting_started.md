---
navigation:
  title: Começando
  position: 10
  parent: /index.md
---

# Início Rápido

# Rede de Armazenamento Simples
Para que você comece a usar o AE2 com facilidade, vamos primeiro montar uma rede de armazenamento simples, a fim de realizar a função básica do AE2: o armazenamento.

## Pré-requisitos
Applied Energistics 2 é, na prática, tecnologia alienígena. Você pode encontrar [Meteoritos](./ae2_mechanics/meteorites.md) espalhados pelo mundo. Em seu centro, pode haver um <ItemLink id="appliedenergistics2:tile.BlockSkyChest" showIcon="true"/>. Dentro desses baús, você tem a chance de encontrar itens essenciais do AE2: <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:13" showIcon="true"/>, <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:14" showIcon="true"/>, <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:15" showIcon="true"/>, e <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:19" showIcon="true"/>. Você precisa desses itens para fabricar componentes e blocos do AE2. No GTNH, o AE2 também está integrado ao GregTech; portanto, é necessário atingir o nível EV e obter titânio antes de conseguir construir um sistema AE.

## Materiais
Assim que você atingir o nível tecnológico necessário para construir um sistema AE, também precisará dos seguintes materiais:
- <ItemImage id="gregtech:gt.blockores2:516" label="right"/>
  - Precisamos obter <ItemImage id="gregtech:gt.metaitem.01:2516"  label="right"/> e <ItemImage id="gregtech:gt.metaitem.01:8516" label="right"/> a partir disso, que são matérias-primas importantes para a criação de itens e blocos do AE2.
- <ItemImage id="gregtech:gt.blockores2:28" label="right"/>
  - Muitos blocos AE2 requer <ItemImage id="gregtech:gt.metaitem.01:17028" label="right" /> criar.
- Outros materiais básicos, como <ItemImage id="minecraft:redstone" label="right" />, <ItemImage id="minecraft:diamond" label="right"/>, e <ItemImage id="dreamcraft:CircuitHV"  label="right"/>. Você certamente já se deparou com esses materiais ao longo da sua trajetória até o nível EV; por isso, não entraremos em detalhes sobre eles aqui.

## Construção
Assim que tudo estiver pronto, vamos montar a rede de armazenamento simples apresentada abaixo. Você precisa configurar o seguinte cenário.

<GameScene zoom="5" interactive={true} width="400" height="300">
  <ImportStructure src="../assets/structures/getting_started.snbt" />
  <IsometricCamera yaw="200" pitch="30" />
  <BlockAnnotation pos="5 0 0" color="#e5e90c" alwaysOnTop={true}>
  <Color color="#e5e90c">This is a Debug Generator placed for demonstration purposes and cannot be obtained in Survival mode. For normal use, please connect to your power grid.</Color>
  </BlockAnnotation>
</GameScene>

O sistema AE2 na cena depende da rede elétrica GT, à esquerda, para obter energia. Esse sistema AE2 implementa uma funcionalidade básica de armazenamento de itens:
- O <ItemLink id="appliedenergistics2:tile.BlockController" showIcon="true"/> fornece [Canais](./ae2_mechanics/channels.md) para toda a rede.
- <ItemLink id="appliedenergistics2:item.ItemMultiPart:36" showIcon="true"/> conecta todos os componentes na rede.
- Um <ItemLink id="appliedenergistics2:item.ItemBasicStorageCell.1k" showIcon="true"/> é colocado dentro do <ItemLink id="appliedenergistics2:tile.BlockDrive" showIcon="true"/> para oferecer espaço de armazenamento.
- Um <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" showIcon="true"/> é posicionado junto a um baú para integrar o espaço de armazenamento do baú à rede AE2.
- Um <ItemLink id="appliedenergistics2:item.ItemMultiPart:380" showIcon="true"/> oferece um canal para que os jogadores interajam com o espaço interno da rede AE2.

Agora, você pode clicar com o botão direito no terminal para abrir a rede de armazenamento AE2, inserindo ou extraindo itens do terminal da mesma forma que faria com um baú comum. Itens colocados manualmente no baú também aparecerão no terminal AE2. Com isso, você construiu com sucesso uma rede de armazenamento AE2, mas isso é apenas a ponta do iceberg no que diz respeito às redes AE2. Continue explorando este guia para conferir mais conteúdo.

[Itens e blocos](items_blocks_index.md)

[Mecânicas do AE2](ae2_mechanics_index.md)

[Dicas e exemplos práticos](tricks_example_index.md)