---
item_ids:
- Thaumcraft:blockMetalDevice:0
- Thaumcraft:blockStoneDevice:0
- Thaumcraft:blockMetalDevice:1
navigation:
  title: Alquimia e Essência
  parent: ./index.md
  icon: 'Thaumcraft:blockMetalDevice:0'
  position: 60
---

# Alquimia e Essência

<Column width="600" align="center" gap="8">

<Column width="300" align="center" wrap="top-bottom" gap="0">
  <FloatingImage src="/assets/images/thaumcraft_logo.png" x="50" y="132" width="2078" height="445" displayWidth="300" wrap="inline" title="Thaumcraft" />
</Column>

A **Alquimia** usa os aspectos presentes nos materiais para transformá-los em materiais mágicos, combustíveis e itens necessários para pesquisas.<br>
Conforme a infusão e os dispositivos mágicos ficam disponíveis, esses aspectos também podem ser extraídos como <Color color="#B7A0D6">essência</Color>, formando um sistema de produção que os armazena, distribui e fornece sob demanda.

No GTNH, a alquimia também contribui para o processamento de materiais tecnológicos. Transmutação, duplicação alquímica e pesquisas relacionadas fornecem receitas de conversão de materiais, enquanto dispositivos mágicos e addons expandem os usos da essência.<br>
Consulte o NEI e o Thaumonomicon para ver receitas individuais.

## Cadinhos e Receitas de Alquimia

O <ItemLink id="Thaumcraft:blockMetalDevice:0" showIcon="left" /> é a instalação básica de alquimia, criado ao usar uma varinha em um Caldeirão posicionado.<br>
Ele comporta 1000 mB de água e exige uma fonte contínua de calor abaixo dele. Assim que a água ferve e bolhas aparecem, ele pode dissolver ingredientes e realizar receitas.<br>
A água pode ser fornecida por meio de tubos de fluidos. Fogo, lava ou <ItemLink id="Thaumcraft:ItemResource:1" showIcon="left" /> podem fornecer calor.

Os ingredientes adicionados ao Cadinho contribuem com seus aspectos. Assim que os aspectos necessários estiverem presentes, adicionar o **catalisador** apropriado consome esses aspectos e produz o resultado.<br>
O manuseio do catalisador depende das pesquisas e das condições da receita. Quando uma receita não pode ser executada, um catalisador que contenha aspectos também pode acabar sendo dissolvido.

- <ItemLink id="Thaumcraft:ItemResource:1" showIcon="left" /> fornece luz e pode aquecer Cadinhos e Thaumatoriums.
- <ItemLink id="Thaumcraft:ItemResource:0" showIcon="left" /> é um combustível alquímico que também acelera a destilação de essência em uma Fornalha Alquímica.
- <ItemLink id="Thaumcraft:ItemResource:2" showIcon="left" />, Fragmentos Equilibrados e outros materiais alquímicos são amplamente usados em dispositivos posteriores e itens mágicos.

Cada receita bem-sucedida no Cadinho consome 50 mB de água. Quaisquer aspectos que sobrarem após a fabricação permanecem disponíveis para outras receitas.<br>
Usar os <ItemLink id="Thaumcraft:ItemGoggles" showIcon="left" /> revela seus tipos e quantidades.

O GTNH ativa uma correção para o processamento de um pack inteiro de catalisadores quando a água acaba, interrompendo fabricações adicionais assim que a água se esgota. Ao processar lotes, acompanhe os aspectos restantes e os requisitos de pesquisa para evitar dissolver catalisadores.

## Aspectos Restantes e Fluxo

Os aspectos em um Cadinho degradam-se com o tempo. Cada degradação converte um aspecto composto em um de seus componentes, enquanto aspectos primais desaparecem.<br>

Esse processo pode gerar <Color color="#B7A0D6">Fluxo</Color>.

Quando o Cadinho contém mais de 100 pontos de aspecto no total, perdas e vazamentos de Fluxo tornam-se mais frequentes.
O GTNH também ativa degradação adicional acima de 200 pontos, com a quantidade aumentando conforme o excesso cresce.<br>
Para grandes lotes do mesmo item, um Thaumatorium torna o consumo mais fácil de controlar.

Escolha ingredientes tendo em mente os requisitos de receitas relacionadas, aproveitando os aspectos restantes para outro produto. Calcule as quantidades de entrada a partir do número de fabricações planejadas para reduzir resíduos deixados no Cadinho por longos períodos.

> [!WARNING]
> Clicar com Shift + botão direito em um Cadinho com uma varinha esvazia sua água e seus aspectos, liberando Fluxo. Tanto a degradação de grandes excedentes quanto o esvaziamento do Cadinho podem poluir os arredores. Deixe espaço para o tratamento de Fluxo na sua área de alquimia.

Um <ItemLink id="Thaumcraft:blockStoneDevice:14" showIcon="left" /> remove Gás de Fluxo e Gosma de Fluxo próximos, requer energia de Aer e pode recuperar um pouco de essência.<br>
A Mácula que já se espalhou exige instalações de purificação adequadas.

## O Thaumatorium

Após concluir a pesquisa **Alquimia Automatizada**, uma estrutura feita de um Cadinho e dois blocos de <ItemLink id="Thaumcraft:blockMetalDevice:9" showIcon="left" /> pode ser ativada com uma varinha para formar um Thaumatorium.<br>
Ele é ideal para a produção repetida de materiais alquímicos, extraindo as quantidades de essência exigidas por cada receita a partir de suprimentos externos.

- **Requisitos de operação:** Ainda precisa de uma fonte de calor abaixo dele, mas não requer água.
- **Seleção de receitas:** Adicionar um catalisador lista as receitas relacionadas na interface, onde você pode selecionar um resultado desbloqueado.
- **Fornecimento de essência:** Conecte tubos ou um Provedor de Essência a uma entrada compatível para fornecer os aspectos solicitados pela receita atual.
- **Saída de produtos:** Os produtos saem pela pequena abertura na parte frontal superior. Um inventário colocado em frente a essa abertura pode recebê-los diretamente.
- **Memória de receitas:** Normalmente retém uma receita ativa. Cada <ItemLink id="Thaumcraft:blockMetalDevice:12" showIcon="left" /> adiciona mais duas.

O Thaumatorium permite que a entrada de catalisadores, o fornecimento de essência e a coleta de produtos se conectem separadamente aos sistemas de logística. Quando vários produtos compartilham um catalisador, verifique quais receitas estão ativas, especialmente ao usar fabricação automática.

## Destilação de Essência

Uma <ItemLink id="Thaumcraft:blockStoneDevice:0" showIcon="left" /> decompõe itens em essência, que o <ItemLink id="Thaumcraft:blockMetalDevice:1" showIcon="left" /> acima dela separa por aspecto. Até cinco alambiques podem ser empilhados em uma única fornalha.

- **Buffer da fornalha:** 50 pontos no total, compartilhados por vários aspectos.
- **Buffer do alambique:** 32 pontos cada, comportando um tipo de essência por vez.
- **Entrada de ingredientes:** Insira os itens a serem decompostos pelas laterais da fornalha.
- **Entrada de combustível:** Forneça combustível sólido por baixo. Alumentum acelera a destilação.

Itens que contêm mais aspectos levam mais tempo para se decompor. Se o conteúdo total de aspectos de um item exceder o espaço restante no buffer da fornalha, ela não poderá continuar processando.<br>
A essência deixada nos alambiques também pode bloquear a saída, portanto a produção contínua exige um sistema de coleta.

Clique com o botão direito em um alambique com um pote de essência para coletar a essência compatível com o conteúdo do pote.<br>
Um <ItemLink id="Thaumcraft:ItemEssence:0" showIcon="left" /> coleta 8 pontos por vez e não pode ser enchido quando o alambique contém menos de 8 pontos.<br>
A coleta automática pode usar tubos, golens de alquimia ou Barramentos de Importação de Essência do Thaumic Energistics.

## Escolhendo Ingredientes para Essência

As páginas de fontes de aspectos do NEI ajudam você a encontrar ingredientes. Considere o rendimento de aspectos, os subprodutos, o custo de aquisição e a capacidade de manter um fornecimento estável.

- **Demanda principal:** Compare a quantidade do aspecto desejado por item e o tempo que a fornalha leva para processá-lo.
- **Outros aspectos:** Providencie armazenamento ou uma saída para as outras essências produzidas pelo mesmo ingrediente. Um armazenamento de subprodutos cheio pode parar toda a linha de produção.
- **Fontes confiáveis:** Fazendas, plantações de árvores, drops de criaturas e subprodutos de linhas de processamento existentes são ideais para destilação contínua.
- **Formas processadas:** Diferentes formas de itens do mesmo material podem conter aspectos diferentes. Escolha ingredientes de acordo com as instalações de processamento disponíveis.

Para essências como <Color color="#B7A0D6">Magia (Praecantatio)</Color>, Metal (Metallum) ou Vida (Victus), encontre ingredientes candidatos por aspecto e depois compare sua produção geral. Assim que o sistema de essência estiver estabelecido, entradas separadas para ingredientes usados com frequência facilitam o reabastecimento de estoques específicos.

## Potes, Rótulos e Frascos

Um <ItemLink id="Thaumcraft:blockJar:0" showIcon="left" /> comporta 64 pontos de um tipo de essência e retém seu conteúdo quando quebrado. Potes são úteis para transporte, preparação de suprimentos para dispositivos e construção de áreas menores de armazenamento organizadas por aspecto.

Um <ItemLink id="Thaumcraft:ItemResource:13" showIcon="left" /> trava um pote em um aspecto específico. Um rótulo já atribuído a um aspecto também pode ser aplicado a um pote vazio. Os rótulos afetam a prioridade de sucção nos sistemas de tubos:

- Um pote comum sem rótulo tem 32 de sucção.
- Um pote comum rotulado tem 64 de sucção até encher e depois para de puxar essência.
- Um <ItemLink id="Thaumcraft:blockJar:3" showIcon="left" /> continua aceitando e destruindo o excesso de essência após encher. Quando rotulado, tem 48 de sucção até encher, caindo depois para 32.

Potes do Vazio fornecem uma saída para subprodutos que permanecem em excesso ao longo do tempo. Em redes de tubos, potes comuns rotulados geralmente enchem primeiro. Em sistemas de armazenamento AE, configure a prioridade do Barramento de Armazenamento e sua opção para usar Potes do Vazio.

Frascos de Vidro e Frascos de Essência comportam 8 pontos por frasco cheio, tornando-os práticos para carregar e transferir pequenas quantidades. Eles também são usados em algumas receitas e para atribuir aspectos a rótulos.

> [!WARNING]
> Clicar com Shift + botão direito em um pote ou alambique com a mão vazia limpa sua essência. Clicar na face rotulada de um pote remove o rótulo; clicar em outra face pode esvaziar o pote. O excesso de essência aceito por um Pote do Vazio também é perdido permanentemente.

## Tubos de Essência e Sucção

Um <ItemLink id="Thaumcraft:blockTube:0" showIcon="left" /> usa <Color color="#B7A0D6">sucção</Color> para determinar o fluxo de essência. A sucção de um dispositivo receptor propaga-se pelos tubos em direção à fonte, perdendo 1 ponto por segmento de tubo comum. A essência move-se em direção a um receptor compatível com maior sucção.

Cada segmento de tubo comum comporta apenas um tipo de essência por vez e responde a um único tipo de sucção.<br>
Quando potes rotulados para diferentes aspectos compartilham uma linha, suas solicitações podem interferir umas nas outras, causando interrupção no fluxo ou vazamentos. Filtros e válvulas podem limitar a propagação das solicitações para que ramificações individuais funcionem conforme o esperado.

Componentes comuns para roteamento e controle incluem:

- <ItemLink id="Thaumcraft:blockTube:3" showIcon="left" />: Uma vez rotulado, permite apenas a passagem da essência selecionada.
- <ItemLink id="Thaumcraft:blockTube:1" showIcon="left" />: Abre e fecha manualmente ou por meio de redstone, isolando ramificações temporariamente sem uso.
- <ItemLink id="Thaumcraft:blockTube:6" showIcon="left" />: Restringe a direção da transferência, ajudando a evitar refluxo pelas ramificações.
- <ItemLink id="Thaumcraft:blockTube:5" showIcon="left" />: Reduz pela metade a sucção propagada para ajustar a competição entre ramificações.
- <ItemLink id="Thaumcraft:blockTube:4" showIcon="left" />: Armazena temporariamente 8 pontos no total entre vários tipos de essência. Sua sucção padrão é baixa; acoplar Foles Arcanos a aumenta.

Um <ItemLink id="Thaumcraft:ItemResonator" showIcon="left" /> lê o tipo, a quantidade e a sucção de essência em dispositivos ou tubos.<br>
Quando o fluxo parar, inspecione a fonte, os tubos e o receptor para descobrir onde a sucção está interrompida ou onde solicitações de aspectos estão em conflito.

Linhas dedicadas para aspectos individuais são mais fáceis de manter estáveis. Para sistemas que lidam com vários aspectos, use buffers e ramificações controladas, ou deixe o Thaumic Energistics gerenciar o armazenamento e a distribuição principais.

## Centrifugação e Outras Opções de Transporte

Uma <ItemLink id="Thaumcraft:blockTube:2" showIcon="left" /> recebe essência composta por baixo e libera um de seus aspectos componentes por cima.<br>
Cada ponto de essência composta consumido produz 1 ponto de um componente escolhido aleatoriamente, que por si só ainda pode ser um aspecto composto.

Isso permite que a essência composta existente reabasteça aspectos mais básicos. Conecte um Buffer de Essência acima da centrífuga e, em seguida, direcione as duas saídas possíveis para ramificações separadas. Decomposições adicionais exigem múltiplos estágios e o manuseio adequado das saídas.

- **Golens de alquimia:** Transportam essência entre fontes e potes, atendendo áreas de armazenamento espalhadas por vários locais. Confira a pesquisa de golens para alcance, atribuições e melhorias.
- <ItemLink id="Thaumcraft:blockMirror:6" showIcon="left" />: Pares vinculados fornecem essência à distância para Matrizes Rúnicas e outros dispositivos que puxam de fontes próximas.
- <ItemLink id="Thaumcraft:blockTube:7" showIcon="left" />: Condensa essência em Essências Etéreas para armazenamento e transporte como itens.

## Thaumic Energistics e Fabricação Automática de Essência

O Thaumic Energistics armazena essência em uma rede ME, usando **Células de Armazenamento de Essência** e um **Terminal de Essência** para gerenciar estoques. Suas interfaces comuns incluem:

- **Barramento de Importação de Essência:** Importa essência de alambiques, potes e outros dispositivos para a rede.
- **Barramento de Exportação de Essência:** Fornece tipos de essência configurados para dispositivos ou recipientes externos.
- **Barramento de Armazenamento de Essência:** Torna recipientes externos de essência parte do inventário da rede, colocando o armazenamento de potes existente sob gerenciamento unificado.
- <ItemLink id="thaumicenergistics:thaumicenergistics.block.essentia.provider" showIcon="left" />: Funciona com conexões de tubos de essência, permitindo que Thaumatoriums e dispositivos semelhantes obtenham essência da rede. Também pode coletar essência de fontes adjacentes e possui 8 de sucção.
- <ItemLink id="thaumicenergistics:thaumicenergistics.block.infusion.provider" showIcon="left" />: Fornece essência da rede para Matrizes Rúnicas e outros dispositivos que puxam de fontes próximas.

O <ItemLink id="thaumicenergistics:thaumicenergistics.block.distillation.encoder" showIcon="left" /> codifica a destilação de itens em padrões de fabricação automática de essência.<br>
Use um item real e suas informações de aspectos ao codificar, selecione as saídas de essência desejadas e forneça o padrão ao sistema de fabricação automática ME.<br>
A linha de destilação recebe os ingredientes e devolve a essência extraída para a rede.

Isso permite a produção sob demanda de essência faltante. Outros aspectos do mesmo ingrediente ainda precisam ser coletados. Ao reabastecer regularmente um aspecto muito usado, providencie armazenamento ou uma saída para os subprodutos que se acumulam ao longo do tempo.

Ao conectar um Pote do Vazio por meio de um Barramento de Armazenamento de Essência, ative a opção correspondente na interface do barramento e defina uma prioridade menor para que o armazenamento normal receba a essência primeiro.

## Aumentando a Produção de Essência

Conforme a demanda cresce, você pode melhorar os dispositivos de extração mantendo o sistema de armazenamento e distribuição existente:

- <ItemLink id="thaumicbases:advAlchFurnace" showIcon="left" />: Uma melhoria da Fornalha Alquímica comum com processamento mais rápido. Ainda libera essência através de Alambiques Arcanos acima dela e pode usar foles.
- <ItemLink id="Thaumcraft:blockAlchemyFurnace" showIcon="left" />: Requer pesquisa envolvendo uma Pérola Primordial, possui um buffer de essência de 500 pontos e usa Centi-Vis de Ignis, Perditio e Aqua.<br>
Os itens entram pela abertura no topo, e as portas inferiores liberam essência. Uma Grade de Itens facilita a alimentação de ingredientes usando logística de itens.
- **Grande Fundição de Essência:** A máquina de extração em larga escala do GT, que requer eletricidade e Centi-Vis. Escotilhas de Saída de Essência ou Escotilhas de Saída de Essência ME a conectam aos sistemas seguintes. Sua estrutura e suas Células de Difusão afetam o desempenho do processamento.

Ao aumentar a velocidade de extração, verifique também a vazão dos alambiques e das interfaces de essência. Se a essência permanecer no buffer de um dispositivo de extração por longos períodos, resolva primeiro a saída e o armazenamento.

A Fornalha Alquímica Avançada usa Ignis para manter sua temperatura, consumindo-o mesmo enquanto ociosa. Perditio e Aqua são usados durante o processamento.<br>
Para fontes, conexões e saída de Centi-Vis, veja [Varinhas, Vis e Nodos](./wands_vis_nodes.md).

## Problemas Comuns

- **Nenhuma saída após adicionar ingredientes a um Cadinho:** Verifique se a água está fervendo, se a pesquisa está concluída, se o catalisador corresponde e se os aspectos necessários não se degradaram.
- **Catalisadores se dissolvem:** Verifique os aspectos restantes e os requisitos de pesquisa. Para lotes, acompanhe a água e o número de fabricações bem-sucedidas.
- **Uma Fornalha Alquímica para de processar:** Verifique o combustível, o espaço restante no buffer e se os alambiques foram esvaziados. O conteúdo total de aspectos de um ingrediente também pode exceder o espaço restante no buffer.
- **Um tipo de essência nunca flui:** Use um Ressonador de Essência para inspecionar a sucção e os tipos de aspectos e, em seguida, verifique rótulos, filtros, válvulas e ramificações concorrentes.
- **Um Thaumatorium tem catalisadores, mas não funciona:** Verifique a fonte de calor, as receitas ativas e o caminho de fornecimento para cada aspecto necessário.
- **Uma linha de essência para periodicamente:** Verifique se há armazenamento de subprodutos cheio, espaço de armazenamento disponível na rede e vazão das interfaces.
- **O AE contém essência, mas um dispositivo ainda não a recebe:** Verifique se a interface é adequada para o dispositivo alvo, além da energia da rede, canais e configuração.

</Column>