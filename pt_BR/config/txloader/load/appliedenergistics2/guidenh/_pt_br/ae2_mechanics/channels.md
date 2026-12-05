---
navigation:
  title: Canais
  parent: /ae2_mechanics_index.md
  icon: appliedenergistics2:item.ItemMultiPart:56
---

# Canais

## O que são Canais?

Canais são um recurso consumido por dispositivos em uma [Rede ME](me_network_connections.md) do AE2. Uma rede ME utiliza canais para dar suporte a [dispositivos](devices.md) que fornecem armazenamento em rede e outros serviços de rede. O número de canais disponíveis nos cabos é limitado: cada cabo só pode transportar uma certa quantidade de canais. Quando você conecta um dispositivo que usa canais à rede por meio de um cabo, esse dispositivo ocupa um canal no cabo. Assim que o cabo ficar sem canais disponíveis, novos dispositivos adicionados não conseguirão mais se conectar à rede ME.

<GameScene zoom="4" showBackground={false} width="300" rotateX={20} rotateY={-75}>
  <ImportStructure src="../assets/structures/channels_channel_count.snbt" />
  <LineAnnotation
  points="0.35 0.65 5; 0.35 0.65 4.5;0.35 1.5 4.5"
  color="#00ff00"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.35 0.5 5; 0.35 0.5 3.5;0.35 1.5 3.5"
  color="#00ff00"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.35 0.35 5; 0.35 0.35 2.5;0.35 1.5 2.5"
  color="#00ff00"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.65 0.35 5; 0.65 0.35 4.65;2.5 0.35 4.65"
  color="#00ff00"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.65 0.65 5; 0.65 0.65 4.65;1.5 0.65 4.65"
  color="#00ff00"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.65 0.35 5; 0.65 0.35 4.35;2.5 0.35 4.35"
  color="#00ff00"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.65 0.65 5; 0.65 0.65 4.35;1.5 0.65 4.35"
  color="#00ff00"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.5 0.5 5; 0.5 0.5 4.5;2.5 0.5 4.5"
  color="#00ff00"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.5 0.55 5;0.5 0.55 4.6"
  color="#ff0000"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.5 0.55 4.4;0.5 0.55 4"
  color="#ff0000"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.5 0.55 3.6;0.5 0.55 3.2"
  color="#ff0000"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.5 0.55 2.8;0.5 0.55 2.4"
  color="#ff0000"
  thickness="1"
  alwaysOnTop={true}>
  </LineAnnotation>
  <LineAnnotation
  points="0.5 0.55 2;0.5 0.55 0.5"
  color="#ff0000"
  thickness="1"
  alwaysOnTop={true}>
  Todos os 8 canais no cabo foram usados, então a Unidade ME não recebe nenhum. 
  </LineAnnotation>
  <DiamondAnnotation pos="0.5 0.55 2" color="#ff0000">
    Todos os 8 canais no cabo foram usados, então a Unidade ME não recebe nenhum. 
  </DiamondAnnotation>
</GameScene>

Cabos normais podem transportar 8 canais, enquanto cabos densos podem transportar 32 canais. Uma maneira fácil de observar o uso de canais é utilizar [Cabos Inteligentes](../items_blocks/cables.md#Smart Cable), que mostram o uso de canais por meio de suas texturas e iluminação.


# Roteamento de Canais

Em uma rede ME com um <ItemLink id="appliedenergistics2:tile.BlockController" showIcon="left" />, os canais são roteados em três etapas:

1. O canal segue o caminho mais curto do dispositivo adjacente até o cabo normal mais próximo, seja ele um Cabo de Vidro, Cabo Coberto ou Cabo Inteligente.
2. Em seguida, ele continua ao longo desse cabo normal até o cabo denso mais próximo.
3. Por fim, ele percorre esse cabo denso até o Controlador ME.

Se o caminho mais curto já estiver cheio, alguns dispositivos podem não receber os canais de que precisam.

Você pode usar a coloração de cabos, <ItemLink id="appliedenergistics2:item.ItemMultiPart:140" showIcon="left"/> e <ItemImage id="appliedenergistics2:item.ItemMultiPart:120" yOffset="2" /><ItemLink id="appliedenergistics2:item.ItemMultiPart:120"/> para forçar os canais a seguirem pelo caminho desejado. A cor não afeta a prioridade dos canais. Ela apenas impede que cabos de cores diferentes se conectem entre si, o que ajuda a controlar o roteamento dos canais.

> [!NOTE]
> Cabos sem cor (Fluix) podem se conectar a cabos de qualquer cor.

Por exemplo, na configuração a seguir, os cabos formam um loop. Como os canais sempre tentam usar o caminho mais curto, algumas Unidades ME acabam perdendo canais e ficando offline.

<GameScene zoom="2" showBackground={false} width="200" rotateX={90} rotateY={-90}>
    <ImportStructure src="../assets/structures/channels_channel_loop1.snbt" />
</GameScene>

Isso pode ser corrigido restringindo cuidadosamente os caminhos dos canais com cores de cabos, Fibra de Quartzo e Âncoras de Cabo. As estruturas de rede devem ter formato de árvore, com o mínimo possível de loops e caminhos em malha ambíguos.

<GameScene zoom="2" showBackground={false} width="200" rotateX={90} rotateY={-90}>
    <ImportStructure src="../assets/structures/channels_channel_loop2.snbt" />
</GameScene>


# Design de Rede

Conforme descrito acima, as redes ME devem ser projetadas como árvores ramificadas. Use cabos densos como o tronco principal transportando canais a partir do controlador e, em seguida, ramifique cabos normais a partir da linha densa para alimentar os dispositivos. Cada grupo de cabos normais deve atender no máximo 8 dispositivos. Se precisar de mais, ramifique outro ramo de cabo normal a partir do cabo denso.

A seguir está um exemplo de uma rede <Color id="RED">mal estruturada</Color>. Ela está cheia de loops: os cabos formam loops e a transmissão direta de canais entre dispositivos também cria loops. O resultado é uma rede difícil de ler, difícil de analisar e com grande probabilidade de deixar alguns componentes offline por não receberem canais.

<GameScene zoom="4" showBackground={false} width="400" rotateX={30} rotateY={100}>
    <ImportStructure src="../assets/structures/channels_bad_design.snbt" />
</GameScene>

Aqui está um exemplo de uma rede <Color id="GREEN">bem estruturada</Color>:
<GameScene zoom="2" showBackground={false} width="400" rotateY={-115} rotateX={30}>
    <ImportStructure src="../assets/structures/channels_good_design.snbt" />
    <BoxAnnotation min="11 0 8" max="13 1 5" color="#00ff1a" thickness="1">
      Use cores de cabos diferentes para separar as seções, tornando-as mais fáceis de identificar e menos propensas a se conectarem acidentalmente.
    </BoxAnnotation>
    <BoxAnnotation min="5 0 4" max="3 4 6" color="#00ff1a" thickness="1">
      Este cabo normal transporta exatamente 8 canais para 8 Interfaces. Não há falta de canais nem desperdício aqui, pois os Montadores Moleculares em si não usam canais.
    </BoxAnnotation>
</GameScene>

# Redes Ad-Hoc

Uma rede sem um <ItemLink id="appliedenergistics2:tile.BlockController" showIcon="left" /> é uma rede ad-hoc. Ela pode suportar no máximo 8 dispositivos que usam canais. Se você ultrapassar 8 dispositivos, toda a rede falhará em vez de apenas os dispositivos extras ficarem offline. Nesse ponto, você deve remover alguns dispositivos ou adicionar um Controlador ME.

Diferente de uma rede normal baseada em controlador, os Cabos Inteligentes em uma rede ad-hoc mostram o número total de canais em uso em toda a rede, e não o número que passa por aquele cabo específico.

Na prática, cada dispositivo em uma rede ad-hoc ocupa um canal em cada cabo de toda a rede. Isso é completamente diferente de como um Controlador ME aloca canais pelo caminho mais curto. Em outras palavras, todos os canais usados são distribuídos uniformemente por toda a rede ad-hoc, e não há uma noção real de um caminho de canal roteado.

<FloatingImage src="../assets/images/channels_normal_network.png"  wrap="top-bottom" align="left"  displayWidth="300" title="Rede Normal" >
  <ImageAnnotation>
  Rede Normal
  </ImageAnnotation>
</FloatingImage>
<FloatingImage src="../assets/images/channels_ad_hoc_network.png"  wrap="top-bottom" align="left"  displayWidth="300" title="Rede Ad-Hoc" >
  <ImageAnnotation>
  Rede Ad-Hoc
  </ImageAnnotation>
</FloatingImage>