---
item_ids:
- Thaumcraft:blockStoneDevice:2
- Thaumcraft:blockStoneDevice:1
navigation:
  title: Fabricação por Infusão
  parent: ./index.md
  icon: 'Thaumcraft:blockStoneDevice:2'
  position: 50
---

# Fabricação por Infusão

<Column width="600" align="center" gap="8">

<Column width="300" align="center" wrap="top-bottom" gap="0">
  <FloatingImage src="/assets/images/thaumcraft_logo.png" x="50" y="132" width="2078" height="445" displayWidth="300" wrap="inline" title="Thaumcraft" />
</Column>

A **Fabricação por Infusão** infunde essência e ingredientes ao redor em um item central para criar componentes de varinha, dispositivos mágicos, equipamentos e materiais para integração entre mods.<br>
Conforme a pesquisa avança, o mesmo altar também pode realizar melhorias de equipamentos e encantamento por infusão.

Usar um Altar de Infusão exige atenção às <Color color="#B7A0D6">receitas, estabilidade e fornecimento de essência</Color>.<br>
No GTNH, Thaumic Energistics, Garras de Infusão, Interceptadores de Infusão e outros dispositivos podem cuidar do fornecimento e da ativação, permitindo que o altar suporte produção contínua.

## O Altar de Infusão

<GameScene interactive={true} wrap="square" align="right" width="240" height="220" showBackground={false} allowLayerSlider={false} gridButtonEnabled={false}>
  <ImportStructure src="/assets/structures/infusion_altar.snbt" />
</GameScene>

A estrutura principal do altar consiste em uma <ItemLink id="Thaumcraft:blockStoneDevice:2" showIcon="left" />, um <ItemLink id="Thaumcraft:blockStoneDevice:1" showIcon="left" /> central e quatro pilares. Os pilares são construídos com <ItemLink id="Thaumcraft:blockCosmeticSolid:6" showIcon="left" /> e <ItemLink id="Thaumcraft:blockCosmeticSolid:7" showIcon="left" />, tornando-se Pilares de Infusão quando ativados com uma varinha.

O pedestal central fica dois blocos diretamente abaixo da matriz e segura o item que está sendo infundido. Pedestais adicionais ao redor dele seguram os ingredientes da receita. A cena mostra um altar ativado e um conjunto de pedestais externos, que podem ser expandidos para se adequar às receitas.

- **Ativação da estrutura:** Conclua a pesquisa de Infusão, construa a estrutura mostrada no Thaumonomicon e clique com o botão direito na matriz com uma varinha. Deixe os espaços vazios dentro da estrutura principal desobstruídos; dispositivos de logística podem ser conectados após a ativação.
- **Alcance dos pedestais externos:** Os pedestais devem ficar abaixo da matriz, dentro de 8 blocos ao longo de cada eixo horizontal, X e Z, e a no máximo 10 blocos abaixo dela.
- **Camadas de pedestais:** Apenas um pedestal externo é reconhecido por coluna vertical. Desloque suas posições horizontais ao usar múltiplas camadas.
- **Alocação de espaço:** Deixe espaço abaixo do pedestal central para uma conexão de essência e abaixo dos pedestais ao redor para logística de itens. Uma Garra de Infusão pode ser instalada acima da matriz.

## Receitas e o Processo de Fabricação

Uma receita de infusão requer um item central, ingredientes externos, a essência especificada e a pesquisa relevante concluída pelo jogador que a ativa. O Thaumonomicon e o NEI mostram os itens da receita atual, as quantidades de essência e a instabilidade.

Um altar padrão primeiro puxa a essência e, em seguida, absorve os ingredientes externos um por um. O item finalizado permanece no pedestal central. As posições dos ingredientes externos podem ser reorganizadas, desde que seus tipos e quantidades correspondam à receita.

> [!WARNING]
> Um altar padrão não verifica se toda a essência necessária está disponível antes de começar. Essência faltando ou ingredientes derrubados dos pedestais paralisam o ritual enquanto as verificações de risco continuam, aumentando a instabilidade ou os requisitos de essência. Prepare a essência e os ingredientes e verifique a estabilidade do altar antes de fabricar.

Cada entrada de ingrediente externo ocupa um pedestal separado. Quando uma receita exige o mesmo ingrediente várias vezes, são necessários múltiplos pedestais para o reconhecimento. Recipientes devolvidos ou ingredientes reutilizáveis podem permanecer em seus pedestais; organize a coleta deles para produção em lote.

## Disposição dos Pedestais e Estabilidade

O altar verifica a <Color color="#B7A0D6">simetria central</Color>: duas posições na mesma altura correspondem quando rotacionadas em 180° ao redor do eixo vertical da matriz. Por exemplo, um pedestal três blocos a leste e um bloco ao norte da matriz faz par com um três blocos a oeste e um bloco ao sul.

- **Emparelhe os pedestais:** Cada pedestal externo deve ter um pedestal correspondente no lado oposto. Pedestais vazios também contam para a simetria.
- **Emparelhe posições ocupadas:** Dois pedestais opostos permanecem equilibrados quando ambos contêm ingredientes, que podem ser itens diferentes. Estabilizadores adicionais podem compensar o desequilíbrio de ocupação causado por um número ímpar de ingredientes.
- **Remova ingredientes não utilizados:** Itens em outros pedestais dentro do alcance participam da verificação da receita. Deixar ingredientes de outra fabricação pode impedir que a receita seja reconhecida.
- **Verifique após ajustes:** Use um Ábaco Arcano após adicionar ou remover pedestais, mover estabilizadores ou conectar dispositivos de addons.

A instabilidade da receita e o modificador ambiental do altar determinam juntos o risco inicial do ritual. Os estabilizadores devem compensar o risco da receita desejada e deixar uma margem para faltas e dispositivos de ativação automática.

Um <ItemLink id="WitchingGadgets:item.WG_Material:7" showIcon="left" /> lê a estabilidade da matriz, identifica estabilizadores sem par e mostra informações de risco e custo de essência para a receita atual ou disponível.<br>
Organize os pedestais e estabilizadores primeiro e, em seguida, coloque os ingredientes da receita desejada para verificar o resultado.

## Posicionando Estabilizadores

Os estabilizadores incluem velas, crânios, cristais e blocos adequados de addons. Blocos com uma dica indicando que podem estabilizar um Altar de Infusão podem ser encontrados no NEI e usados ao redor do altar.

Um <ItemLink id="thaumicbases:quicksilverBlock" showIcon="left" /> é uma escolha comum no GTNH e combina bem com uma fundação com múltiplas camadas de estabilizadores. Velas, crânios e outros estabilizadores válidos também podem ser usados de acordo com os materiais disponíveis.

- **Alcance efetivo:** Até 12 blocos ao longo de cada um dos eixos X e Z, 5 blocos acima e 10 blocos abaixo da matriz.
- **Emparelhamento:** Posicione estabilizadores válidos na mesma altura em posições centralmente simétricas em relação à matriz. Estabilizadores sem par aumentam a instabilidade.
- **Múltiplas camadas:** Cada camada precisa de sua própria simetria. Estabilizadores podem ser colocados abaixo do altar para deixar espaço no nível do chão para acesso e logística.
- **Coluna central:** A coluna vertical diretamente acima e abaixo da matriz é excluída das verificações comuns de simetria de estabilizadores.

Cada 10 estabilizadores comuns colocados em pares fornecem 1 ponto de estabilidade no total. Para fundações maiores, mantenha o contorno de cada camada completo e use um Ábaco Arcano para localizar blocos faltantes.

Outros blocos válidos dentro do alcance dos estabilizadores também contam. Decorações próximas, estabilizadores de outro altar e blocos adicionados posteriormente podem afetar a estabilidade do altar existente.

## Fornecimento de Essência

Um altar padrão puxa os aspectos necessários de fontes de essência próximas à matriz. Cada <ItemLink id="Thaumcraft:blockJar:0" showIcon="left" /> comporta 64 pontos; prepare vários potes do mesmo tipo quando o requisito de um aspecto exceder um pote.

- **Fornecimento por potes:** Adequado para um pequeno conjunto de receitas ou infusões ocasionais. Prepare cada aspecto necessário separadamente.
- <ItemLink id="Thaumcraft:blockMirror:6" showIcon="left" />: Pares vinculados fornecem essência ao altar a partir de uma área de armazenamento distante.
- <ItemLink id="thaumicenergistics:thaumicenergistics.block.infusion.provider" showIcon="left" />: Uma vez conectado a uma rede ME, permite que o altar puxe essência dos estoques da rede. Coloque-o dentro do alcance de extração do altar para reduzir o transporte de potes.

Quando um aspecto necessário está fora de estoque, um Provedor de Infusão pode solicitar a fabricação automática de essência em lotes de 32 pontos.<br>
Isso requer um padrão disponível e uma CPU de fabricação. Manter aspectos comuns em estoque reduz a espera durante infusões contínuas.

Uma matriz padrão ainda puxa essência em etapas sucessivas. Mais tipos de aspectos e quantidades maiores fazem essa etapa demorar mais. Receitas com alta demanda de essência podem usar um Interceptador de Infusão ou Provedor de Infusão Avançado.

Consulte o capítulo "Alquimia e Essência" para produção, armazenamento e transporte. Quando vários altares compartilham estoques, leve em conta a demanda combinada deles durante a operação simultânea.

## Acidentes e Perdas na Infusão

Infusões instáveis podem derrubar ingredientes dos pedestais, destruir ingredientes, liberar Fluxo ou ferir entidades próximas.<br>
Ingredientes faltando atrasam a fabricação, aumentando a chance de mais acidentes.

- **Ingredientes destruídos:** Substitua os itens perdidos. Para receitas valiosas, prepare ingredientes externos sobressalentes sempre que possível.
- **A essência para de fluir:** Verifique quais aspectos a matriz ainda precisa, o conteúdo dos potes, os estoques do provedor e os caminhos de fornecimento.
- **A demanda de essência aumenta:** Reabasteça as quantidades atualmente exigidas pelo ritual e resolva a escassez. Esperar mais pode causar perdas adicionais.
- **Vazamentos de Fluxo:** Coloque dispositivos de limpeza de Fluxo perto do altar e deixe acesso para reabastecer ingredientes e coletar itens.

> [!WARNING]
> A essência e os ingredientes já absorvidos não são devolvidos automaticamente quando uma infusão é interrompida. Remover ou substituir o item central pode encerrar o ritual. A coleta automática de produtos também deve aguardar até que a fabricação seja concluída para evitar extrair o insumo antes da hora.

Se os acidentes persistirem, melhore a estabilidade do altar e resolva os problemas de fornecimento antes de consumir mais materiais. Para receitas de alto risco, reduza o tempo gasto esperando por essência ou ingredientes faltantes.

## Encantamento por Infusão

Após concluir a pesquisa **Encantamento por Infusão**, o altar pode aplicar encantamentos compatíveis a ferramentas, armas e armaduras. Essas receitas exigem experiência além de itens e essência, extraindo-a de jogadores próximos ao altar.

- **Níveis maiores de encantamento:** Repita o mesmo encantamento até seu nível máximo permitido. Níveis maiores exigem mais essência e experiência.
- **Encantamentos existentes:** Outros encantamentos no item aumentam os custos de recursos e a instabilidade. Verifique os requisitos básicos no livro em comparação com o estado atual do item alvo.
- **Aplicabilidade e compatibilidade:** As regras de encantamento ainda determinam se um encantamento se aplica a um item e se pode coexistir com seus encantamentos existentes.

Ao preparar um conjunto de equipamentos, planeje a ordem de processamento em torno dos encantamentos finais desejados e use um Ábaco Arcano para verificar os custos do item atual. Equipamentos com vários encantamentos se beneficiam de um altar com uma margem de estabilidade maior.

Os addons do NH também fornecem dispositivos como o Encantador Osmótico e a Mesa de Sobre-encantamento. Suas receitas, custos de recursos e regras de nível são descritos em suas próprias entradas de pesquisa.

## Ativação Automática e Logística de Itens

Uma <ItemLink id="gadomancy:BlockInfusionClaw" showIcon="left" /> é instalada acima da Matriz Rúnica. Com uma varinha ou cajado dentro, ela pode acionar a infusão por meio de um sinal de redstone vindo de um lado. O dispositivo é vinculado ao seu dono e usa a pesquisa desse jogador para o reconhecimento de receitas.

A Garra de Infusão precisa de reabastecimento de Vis para sua varinha e pode receber energia de uma rede de Centi-Vis.<br>
Ela adiciona instabilidade aos rituais que ativa. Uma varinha com maior capacidade ou um cajado adequado reduz esse efeito.

A automação de itens lida principalmente com as seguintes tarefas:

- **Alocação do item central:** Envie o item central e os ingredientes externos para seus pedestais designados. Mantenha regras de alocação corretas quando várias receitas compartilham um altar.
- **Entradas externas individuais:** Cada entrada de ingrediente precisa de um pedestal, incluindo ocorrências repetidas do mesmo ingrediente.
- **Controle de ativação:** Acione a Garra de Infusão após os ingredientes estarem no lugar. Para produção contínua, aguarde a conclusão da fabricação anterior.
- **Coleta de produtos:** Identifique e extraia o item finalizado do pedestal central. Lide também com recipientes ou ingredientes reutilizáveis deixados nos pedestais externos.

Uma rede ME pode gerenciar entradas e produtos, enquanto dispositivos de redstone, OC ou outros controles coordenam a ativação e a coleta.<br>
Lide com recipientes devolvidos ou ingredientes restantes antes do início da próxima fabricação para evitar que a produção contínua trave.

Para fontes e conexões de Centi-Vis, veja [Varinhas, Vis e Nodos](./wands_vis_nodes.md).

## Aumentando a Velocidade de Infusão

Um <ItemLink id="thaumicinsurgence:infusionIntercepter" showIcon="left" /> é instalado diretamente abaixo do pedestal central e recebe essência pela sua face inferior.<br>
Conecte tubos de essência ou um Provedor de Essência do Thaumic Energistics abaixo dele para enviar a essência necessária diretamente para a Matriz Rúnica correspondente.

Com um Provedor de Essência ME e estoques suficientes na entrada, ele pode fornecer grandes quantidades de essência muito rapidamente. Com tubos, a velocidade real de fornecimento limita seu desempenho. Ele atende apenas o altar diretamente acima dele; ative a estrutura principal do altar antes de instalá-lo.

Um <ItemLink id="thaumicenergistics:thaumicenergistics.block.advanced.infusion.provider" showIcon="left" /> fornece toda a essência necessária para uma infusão ativa de uma só vez e solicita a fabricação automática das quantidades faltantes.<br>
Ele pode se vincular a múltiplas matrizes dentro de 12 blocos ao longo de cada um dos eixos X e Z e 5 blocos verticalmente.

- **Interceptadores de Infusão** fornecem abastecimento rápido de essência para altares individuais.
- **Provedores de Infusão Avançados** permitem que múltiplos altares compartilhem estoques da rede e fabricação automática de essência.
- **Aceleradores de Mundo** podem acelerar ainda mais a operação da matriz, mas primeiro garanta estabilidade e fornecimento adequados. A aceleração durante escassez também acelera as verificações de risco enquanto o ritual está paralisado.

Assim que o fornecimento de essência levar menos tempo, a absorção individual dos ingredientes externos ainda contribui para o tempo de fabricação. Para expandir a produção, organize múltiplos altares de acordo com o número de receitas e ingredientes, com controle completo de entrada e coleta para cada um.

## Solução de Problemas

- **Clicar com o botão direito com uma varinha não inicia a infusão:** Verifique a ativação da estrutura, a conclusão da pesquisa, o item central e os ingredientes externos, além de quaisquer ingredientes não relacionados deixados dentro do alcance.
- **Alguns ingredientes externos não são reconhecidos:** Verifique se seus pedestais estão abaixo da matriz, dentro do alcance e se compartilham uma coluna vertical com outro pedestal.
- **O risco permanece alto após colocar estabilizadores:** Use um Ábaco Arcano para verificar posições assimétricas, alcance dos estabilizadores e pedestais externos ocupados. Inclua a instabilidade extra de uma Garra de Infusão ao usar uma.
- **Uma Garra de Infusão não inicia a receita:** Verifique a pesquisa do dono, a varinha inserida, o fornecimento de energia e o gatilho de redstone e, em seguida, confira os ingredientes da receita no altar.
- **Um Interceptador não fornece essência:** Verifique se ele está diretamente abaixo do pedestal central, se sua face inferior conecta-se a uma fonte de essência válida e se a fonte contém os aspectos necessários.
- **A automação conclui apenas a primeira fabricação:** Verifique a coleta do produto central e das sobras externas, a alocação do próximo conjunto de ingredientes e se o sinal de ativação dispara novamente.

</Column>