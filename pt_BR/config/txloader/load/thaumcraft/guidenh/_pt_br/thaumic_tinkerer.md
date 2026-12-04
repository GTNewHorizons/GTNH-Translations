---
item_ids:
- ThaumicTinkerer:enchanter
- ThaumicTinkerer:repairer
- ThaumicTinkerer:spellCloth
- ThaumicTinkerer:kamiResource:0
- ThaumicTinkerer:ichorPickGem
- ThaumicTinkerer:ichorclothChestGem
navigation:
  title: Thaumic Tinkerer
  parent: ./index.md
  icon: 'ThaumicTinkerer:enchanter'
  position: 20
---

# Thaumic Tinkerer

<Column width="600" align="center" gap="8">

<Column width="300" align="center" wrap="top-bottom" gap="0">
  <FloatingImage src="/assets/images/thaumcraft_logo.png" x="50" y="132" width="2078" height="445" displayWidth="300" wrap="inline" title="Thaumcraft" />
</Column>

**Thaumic Tinkerer (TT)** adiciona encantamento personalizável, reparo de durabilidade, transporte de blocos, plantações infundidas e uma ampla gama de dispositivos funcionais ao Thaumcraft.<br>
Mais tarde, as pesquisas de <Color color="#B7A0D6">KAMI</Color> se baseiam em Ichor para fornecer armadura de Ichorcloth, ferramentas de Ichorium, dispositivos de teletransporte e muito mais.

Seu conteúdo auxilia na melhoria de equipamentos, produção de materiais e construção de bases. O Encantador Osmótico e o Restaurador Taumúrgico integram-se aos sistemas existentes de equipamentos e essência;<br>
plantações infundidas são cruzadas por meio de combinações de aspectos, enquanto KAMI faz maior uso de materiais do vazio, Osmiridium e maior capacidade de Vis das varinhas.

O NH reescreve muitos pré-requisitos de pesquisa e receitas, portanto verifique os materiais atuais no NEI. Esta página foca nas mecânicas dos dispositivos, usos e mudanças específicas do NH.

## Encantador Osmótico

<GameScene interactive={true} wrap="square" align="right" width="240" height="220" showBackground={false} allowLayerSlider={false} gridButtonEnabled={false}>
  <ImportStructure src="/assets/structures/osmotic_enchanter.snbt" />
  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

O <ItemLink id="ThaumicTinkerer:enchanter" showIcon="left" /> é uma poderosa mesa de encantamentos adicionada pelo TT.<br>
Ele permite escolher os encantamentos e níveis a serem aplicados aos equipamentos, usando Vis de uma varinha.<br>
Encantamentos diferentes exigem aspectos primais diferentes, e os custos sobem rapidamente em níveis mais altos.

**Pilares ao redor**

O encantador exige **6 pilares próximos**. Suas bases devem estar na mesma altura que o encantador e dentro de **4 blocos** ao longo dos eixos X e Z.<br>
Cada pilar consiste em **2–12 <ItemLink id="Thaumcraft:blockCosmeticSolid:0" showIcon="left" />** empilhados verticalmente, encimados por <ItemLink id="Thaumcraft:ItemResource:1" showIcon="left" />.

A cena mostra uma disposição com dois totens por pilar.<br>
Outras posições que atendam aos requisitos de alcance e altura também funcionam; os pilares não exigem um layout hexagonal fixo.

**Itens e fornecimento de energia**

- O item deve estar **sem encantamentos** e possuir o tipo de item e a encantabilidade exigidos pelo encantamento escolhido.
- A interface oferece apenas encantamentos registrados que se aplicam ao item e cujos requisitos de pesquisa foram concluídos. Restrições como a incompatibilidade entre Toque Suave e Fortuna ainda se aplicam.
- As ponteiras da varinha devem ter um modificador base de consumo de Vis de **100% ou menos**. Ponteiras de ferro e cobre não se qualificam; cajados também não são aceitos.
- O Vis é absorvido gradualmente durante o processamento, portanto o requisito total pode exceder as reservas atuais da varinha. Se faltar, remova a varinha, recarregue-a e devolva-a para continuar fornecendo Vis.
- O item fica travado enquanto o encantador está trabalhando, impedindo sua remoção ou alterações nos encantamentos selecionados. Pilares inválidos interrompem o processo.

O Encantador Osmótico é feito por infusão, tendo uma Mesa de Encantamentos comum como ingrediente central e Totens de Obsidiana, Placas de Taumio e Pano de Encantamento ao redor.<br>
A receita tem instabilidade de **12**, e a pesquisa adiciona **3 de Distorção**.

**Pano de Encantamento**

Combinar <ItemLink id="ThaumicTinkerer:spellCloth" showIcon="left" /> com um item em uma receita de fabricação remove seus encantamentos, permitindo reformular a combinação.

> [!WARNING]
> O Pano de Encantamento remove os encantamentos existentes do item. Antes de usá-lo em equipamentos com encantamentos raros ou efeitos difíceis de obter novamente, verifique quais você pretende manter.

## Encantamentos Úteis

As pesquisas de encantamentos do Thaumic Tinkerer aparecem em sua aba de pesquisa. Conclua a pesquisa correspondente para selecionar esses encantamentos no Encantador Osmótico.<br>
Eles afetam mineração, combate ou movimentação, portanto escolha-os de acordo com o uso pretendido do equipamento.

**Mineração e colheita**

- **Túnel (Tunnel)**: Aumenta a velocidade de mineração ao cavar repetidamente em linha reta, sendo útil para túneis.
- **Estilhaçar (Shatter)**: Aumenta a velocidade de mineração contra blocos com alta dureza.
- **Desintegrar (Disintegrate)**: Fornece velocidade de mineração muito alta contra blocos comuns adequados à ferramenta, como pedra, terra e netherrack. Reduz a eficácia contra outros alvos e dobra o consumo de durabilidade.
- **Toque Flamejante (Flaming Touch)**: Especializa-se na mineração rápida de blocos de madeira, reduzindo a eficácia contra outros alvos e também dobrando o consumo de durabilidade.

**Combate e movimentação**

- **Vampirismo (Vampirism)**: Converte parte do dano causado por um ataque em cura para o portador.
- **Saque Rápido (Quick Draw)**: Acelera o tensionamento de um arco.
- **Impulso de Ascensão (Ascent Boost)**: Aplicado a calças para aumentar a altura do salto.
- **Queda Lenta (Slow Fall)**: Aplicado a botas para reduzir a velocidade de queda e o dano de queda; agachar-se desativa o efeito temporariamente.

Outros encantamentos de combate incluem Golpes Dispersos, Golpes Focados, Golpe Final, Valentia, Bote e Onda de Choque. Suas entradas de pesquisa descrevem seus efeitos e equipamentos aplicáveis.<br>
Encantamentos de mineração com alto consumo de durabilidade combinam bem com instalações de reparo ou ferramentas inquebráveis de Ichorium.

## Reparo de Durabilidade e Proteção contra Efeitos

**Restaurador Taumúrgico**

O <ItemLink id="ThaumicTinkerer:repairer" showIcon="left" /> repara itens inseridos usando <Color color="#B7A0D6">essência de Instrumentum</Color>. Cada ponto de Instrumentum restaura **8 de durabilidade**.

Forneça essência pela face de conexão do restaurador, usando tubos conectados ao seu estoque de Instrumentum. Óculos Reveladores mostram o dano restante, e o restaurador emite um sinal de redstone enquanto repara.

A automação pode inserir itens danificados e extraí-los assim que os reparos forem concluídos, mantendo um ciclo de coleta, reparo e reabastecimento de equipamentos.<br>
Ele aceita itens de acordo com sua reparabilidade; **ferramentas do Tinkers' Construct não podem ser reparadas**.

Veja [Alquimia e Essência](./alchemy_essentia.md) para armazenamento e distribuição de essência.

**Talismã de Remedium**

Quando equipado e ativado, o <ItemLink id="ThaumicTinkerer:cleansingTalisman" showIcon="left" /> absorve vários efeitos negativos de status, consumindo sua durabilidade para removê-los. Ele também pode lidar com alguns efeitos relacionados à Distorção, a um alto custo de durabilidade.

**Foco de Varinha: Remendo**

O <ItemLink id="ThaumicTinkerer:focusHeal" showIcon="left" /> consome Vis da varinha durante o uso contínuo para curar lentamente o conjurador. É útil para se recuperar entre combates e requer reservas do Vis relevante.

## Transporte, Coleta e Interfaces de Dispositivos

**Foco de Varinha: Deslocamento**

O <ItemLink id="ThaumicTinkerer:focusDislocation" showIcon="left" /> recolhe um bloco, armazena-o e o coloca em outro lugar. Recipientes, fornalhas e alguns geradores de monstros também podem ser movidos. O Vis é cobrado ao recolher o bloco; colocá-lo de volta não custa Vis adicional.

Blocos com tile entities custam **5 vezes** mais Vis do que blocos comuns, enquanto geradores de monstros custam **20 vezes** mais.<br>
O foco não pode mover certos blocos, incluindo nodos de aura, alguns blocos do AE, conduítes agrupados, potes de essência reforçados e outros dispositivos especiais.

**Interface Transvetora e Deslocador**

- Uma <ItemLink id="ThaumicTinkerer:interface" showIcon="left" /> vinculada a um bloco alvo estende suas interfaces de itens, fluidos e outras.<br>
Vincule-a com um <ItemLink id="ThaumicTinkerer:connector" showIcon="left" />, dentro de um alcance de **4 blocos**. Ela compartilha as capacidades correspondentes do alvo, fornecendo pontos de conexão adicionais ao redor de um dispositivo.
<br>
- Um <ItemLink id="ThaumicTinkerer:dislocator" showIcon="left" /> troca o bloco à sua frente com o local vinculado quando acionado por redstone, movendo também entidades nessas posições.<br>
Seu alcance de vinculação é de **16 blocos**, e sua orientação pode ser ajustada com uma varinha.

**Atratores e uso automatizado de ferramentas**

- O <ItemLink id="ThaumicTinkerer:magnet" showIcon="left" /> afeta itens largados no chão, enquanto o Atrator Corpóreo afeta criaturas vivas. O modo azul atrai e o modo vermelho repele;<br>
o alcance é metade da intensidade do sinal de redstone, até **7,5 blocos**. O Atrator Corpóreo também usa Moldes de Alma para filtrar tipos de criaturas e distinguir adultos de filhotes.
<br>
- O <ItemLink id="ThaumicTinkerer:animationTablet" showIcon="left" /> executa ações de clique esquerdo ou direito com a ferramenta ou item inserido, seja continuamente ou sob controle de redstone.<br>
O tipo e a durabilidade da ferramenta também afetam seu trabalho ao colher, colocar blocos ou realizar outras ações automatizadas.

Esses dispositivos complementam os controles existentes de logística e redstone. Veja [Automação Mágica](./magic_automation.md) para mais detalhes sobre coleta, monitoramento de inventário e suporte à produção.

## Iluminação, Movimentação e Dispositivos Portáteis

**Iluminação e escurecimento**

O <ItemLink id="ThaumicTinkerer:brightNitor" showIcon="left" /> ilumina a área ao redor de seu portador mesmo enquanto guardado no inventário, tornando-o útil em cavernas e áreas sem iluminação fixa.

O <ItemLink id="ThaumicTinkerer:gaseousLightItem" showIcon="left" /> e o <ItemLink id="ThaumicTinkerer:gaseousShadowItem" showIcon="left" /> liberam gases que se espalham e, respectivamente, iluminam ou escurecem a área ao redor.

O <ItemLink id="ThaumicTinkerer:gasRemover" showIcon="left" /> dissipa ambos os tipos de gás próximos, permitindo alterar uma área já preparada.

**Movimentação e armazenamento**

- O <ItemLink id="ThaumicTinkerer:focusFlight" showIcon="left" /> consome Vis para erguer o conjurador no ar, oferecendo movimentação de curta distância e uma forma de ultrapassar obstáculos.
- O <ItemLink id="ThaumicTinkerer:focusEnderChest" showIcon="left" /> fornece acesso remoto ao armazenamento Ender. Com integração do EnderStorage, também pode ser vinculado à combinação de cores de um Baú do Fim.
- Quando equipado e ativado, o <ItemLink id="ThaumicTinkerer:xpTalisman" showIcon="left" /> coleta orbes de experiência próximos. Frascos de vidro no inventário podem ser usados para converter a experiência armazenada em Frascos de Encantamento para armazenamento e transferência.
- O <ItemLink id="ThaumicTinkerer:revealingHelm" showIcon="left" /> combina a proteção de um capacete de Taumio com as habilidades de observação dos Óculos Reveladores, mantendo a proteção da cabeça enquanto usa essas habilidades.

## Fogo Elemental

Os seis fogos elementais do Thaumic Tinkerer estão envolvidos na transformação ambiental e na pesquisa posterior de Sementes Infundidas.

- <ItemLink id="ThaumicTinkerer:fireFire" showIcon="left" />: Converte alguns blocos comuns em suas contrapartes do Nether, como pedra em netherrack.
- <ItemLink id="ThaumicTinkerer:fireWater" showIcon="left" />: Transforma o terreno em água, gelo e neve, incluindo alguns terrenos do Nether.
- <ItemLink id="ThaumicTinkerer:fireAir" showIcon="left" />: Converte alguns blocos em contrapartes de deserto.
- <ItemLink id="ThaumicTinkerer:fireEarth" showIcon="left" />: Transforma pedra, pedregulho e outros blocos em terra, com transformações adicionais como cascalho em argila.
- <ItemLink id="ThaumicTinkerer:fireOrder" showIcon="left" />: Não possui resultados utilizáveis de transformação de blocos na versão atual, mas sua pesquisa continua sendo um pré-requisito para Sementes Infundidas.
- <ItemLink id="ThaumicTinkerer:fireChaos" showIcon="left" />: Remove a magia de outros fogos elementais, transformando-os de volta em fogo comum.

> [!WARNING]
> O NH permite que o fogo elemental se espalhe e transforme blocos por padrão. Controle sua área de efeito e evite liberá-lo perto de bases, fazendas, construções de madeira ou instalações importantes. O fogo comum deixado pelo Fogo Imbuído de Perditio também pode continuar queimando.

## Plantações Infundidas

As <ItemLink id='ThaumicTinkerer:infusedSeeds:0:{mainAspect:{Aspects:[{key:"aer",amount:1}]},aspectTendencies:{Aspects:[]}}' showIcon="left" /> carregam um aspecto principal e tendências de aspectos primais. Cada aspecto principal tem uma tabela de saques diferente; combinações de aspectos permitem cruzar plantações que produzem materiais específicos.

A pesquisa de Sementes Infundidas exige todas as seis entradas de pesquisa de fogo elemental. As seis sementes primais são feitas por infusão, usando Sementes de Trigo como ingrediente central e **4 aglomerados de cristais do aspecto correspondente**.<br>
Cada receita exige **32 de Messis, 32 de Meto e 16 de essência do aspecto primal correspondente**, com instabilidade de **4**. Sementes de aspectos compostos são obtidas por meio de cruzamentos posteriores.

As sementes podem ser plantadas em terra arada comum, convertendo-a em Terra Arada Infundida. O crescimento exige pelo menos **nível de luz 9**. Colher plantações maduras produz sementes e o saque correspondente, deixando resíduo de aspectos no solo.

Uma plantação madura deixa seu aspecto principal na terra arada abaixo quando colhida. A terra arada comporta até **20 pontos** de resíduo no total; o excesso de resíduo faz com que alguns aspectos sejam reduzidos aleatoriamente.

Quando uma plantação madura é colhida, seu aspecto principal pode se combinar com um aspecto no solo, transformando a semente derrubada em uma nova semente de aspecto composto.<br>
Por exemplo, <Color color="#B7A0D6">Aer + Ignis = Lux</Color>. Cultivar plantações de Ignis em solo com resíduo acumulado de Aer pode render sementes de Lux na colheita. Seguir combinações posteriores de aspectos leva a aspectos principais mais complexos.

**Tendências de aspectos primais**

As tendências afetam o crescimento, o rendimento e a mutação. Uma plantação pode ter no máximo **50 pontos de tendência** no total; o excesso de pontos faz com que algumas tendências sejam reduzidas aleatoriamente.

| Tendência | Efeito Principal |
| --- | --- |
| Aqua | Acelera o crescimento |
| Terra | Aumenta o resíduo deixado no solo após colher uma plantação madura |
| Ignis | Melhora a chance de produzir sementes de aspectos compostos |
| Ordo | Aumenta o número de rolagens de saque |
| Perditio | Aumenta a queda de sementes |
| Aer | Acelera a aquisição de tendências de plantações adjacentes |

Plantações de aspectos compostos podem adquirir a tendência correspondente de plantações primais adjacentes, até **5 pontos** por tendência por meio desse método. Plantações compostas adjacentes também transferem tendências entre si; valores mais altos exigem cruzamentos adicionais por meio dessa troca.

**Saques e NEI**

O Thaumic Tinkerer fornece consulta de saques no NEI para Sementes Infundidas, mostrando as saídas possíveis e suas probabilidades para uma plantação de determinado aspecto. Essas probabilidades vêm de sua tabela de saques, enquanto a tendência Ordo também afeta o número de rolagens de saque por colheita.

- Plantações dos **quatro elementos naturais** produzem o Grão Imbuído correspondente, que pode ser usado na alquimia para fazer poções de Aer, Ignis, Aqua e Terra.
- Plantações de **Ordo e Perditio** produzem vidro e areia, respectivamente.
- A tabela de saques de **Cognitio** inclui papel, livros, estantes e Fragmentos de Conhecimento.
- A tabela de saques de **Alienis** inclui Pérolas do Fim, Olhos do Fim e Sementes do Vazio.
- Outros aspectos compostos têm suas próprias tabelas de saques. Pesquise as receitas de um item alvo no NEI para encontrar um aspecto principal adequado para cruzar.

Para colheitas de longo prazo, preserve as sementes e suas tendências, o resíduo do solo e os locais de cultivo, designando áreas de plantio adequadas para cruzamento e produção.

## Desbloqueando Pesquisas KAMI

O principal ponto de entrada para <Color color="#B7A0D6">KAMI</Color> é a pesquisa **Ichor**. Seus pré-requisitos abrangem as principais categorias do Thaumcraft e pesquisas relevantes do Thaumic Tinkerer. Concluí-las abre caminho para Ichorcloth, Ichorium e seus dispositivos avançados.

Desbloquear a pesquisa de Ichor é exigente e muitas vezes deixa o pesquisador com mais de 300 de Distorção, portanto prepare proteção adequada contra Distorção.

Verifique os pré-requisitos da receita de Ichor no `NEI` para ver o que permanece bloqueado e identificar pré-requisitos ocultos. O livro de missões também destaca pesquisas fáceis de deixar passar, como o Pé de Cabra de Taumio e a Lâmina do Espírito Amaldiçoado.

## Ichor, Ichorcloth e Ichorium

**Fragmentos dimensionais**

<ItemLink id="ThaumicTinkerer:kamiResource:6" showIcon="left" /> e <ItemLink id="ThaumicTinkerer:kamiResource:7" showIcon="left" /> são ingredientes importantes para Ichor.

- Homens-Porco Zumbis mortos por um jogador no **Nether** têm **1/16** de chance de derrubar um Fragmento do Nether.
- Endermen mortos por um jogador no **End** têm **1/32** de chance de derrubar um Fragmento do Fim.
- O NH também fornece receitas de infusão para fragmentos dimensionais, usando vários fragmentos do Forbidden Magic, fragmentos infundidos e os ingredientes centrais correspondentes. A apicultura oferece outra rota para um fornecimento contínuo.

Os drops exigem a dimensão correspondente e uma eliminação feita por jogador; leve essas condições em conta ao projetar um fornecimento de criaturas.<br>
Um `EEC` processando as criaturas correspondentes em sua dimensão exigida também produz fragmentos.

**Ichor**

<ItemLink id="ThaumicTinkerer:kamiResource:0" showIcon="left" /> é feito infundindo uma Estrela do Nether.

A receita usa uma Estrela do Nether como ingrediente central, cercada por um Diamante Impecável, Fragmento do Nether, Olho do Fim e Fragmento do Fim, produzindo **2 Ichor**.<br>
Seus requisitos de essência são **32 de Humanus, 32 de Lux, 64 de Spiritus, 16 de Alienis e 16 de Ordo**, com instabilidade de **10**. A pesquisa de Ichor em si adiciona **5 de Distorção**.

**Ichorcloth e Ichorium**

- <ItemLink id="ThaumicTinkerer:kamiResource:1" showIcon="left" /> combina Ichor, Tecido Encantado, Folha de Metal do Vazio, Folha de Osmiridium e Diamantes Impecáveis. É um material principal para Vestes de Ichorcloth e suas melhorias despertas.
- **Ichorium** combina Ichor, metal do vazio, Osmiridium e Diamantes Impecáveis. Lingotes e formas de material de Ichorium do GT são usados para fazer placas, parafusos, anéis e vários componentes de ferramentas.

Ambas as receitas de fabricação arcana exigem **125 de Vis de cada um dos seis aspectos primais**. A capacidade da varinha e os descontos de Vis afetam quais receitas você realmente consegue fabricar. Veja [Varinhas, Vis e Nodos](./wands_vis_nodes.md) para os equipamentos relevantes e fontes de desconto.

**Componentes de varinha de Ichorium**

As <ItemLink id="ThaumicTinkerer:kamiResource:4" showIcon="left" /> fornecem **30%** de desconto de Vis para todos os aspectos primais. O <ItemLink id="ThaumicTinkerer:kamiResource:5" showIcon="left" /> dá a uma varinha capacidade de **1000 de Vis por aspecto primal**.

Esse caminho dá suporte a grandes receitas arcanas e ao uso sustentado de focos. As ponteiras, o núcleo e a varinha finalizada exigem, cada um, sua pesquisa e fabricação correspondentes.

## Armadura de Ichorcloth e Despertar

A armadura comum de Ichorcloth consiste em <ItemLink id="ThaumicTinkerer:ichorclothHelm" showIcon="left" />, <ItemLink id="ThaumicTinkerer:ichorclothChest" showIcon="left" />, <ItemLink id="ThaumicTinkerer:ichorclothLegs" showIcon="left" /> e <ItemLink id="ThaumicTinkerer:ichorclothBoots" showIcon="left" />.<br>
Essas peças não perdem durabilidade. A infusão pode despertá-las para conceder habilidades adicionais de movimentação, proteção e observação.

- <ItemLink id="ThaumicTinkerer:ichorclothHelmGem" showIcon="left" />: Fornece habilidades de revelação, respiração subaquática, visão subaquática clara e regeneração contínua de vida mesmo com fome.
- <ItemLink id="ThaumicTinkerer:ichorclothChestGem" showIcon="left" />: Fornece voo sustentado, proteção contra queda e proteção contra projéteis comuns.
- <ItemLink id="ThaumicTinkerer:ichorclothLegsGem" showIcon="left" />: Fornece proteção contra fogo e converte dano de fogo recebido em cura.
- <ItemLink id="ThaumicTinkerer:ichorclothBootsGem" showIcon="left" />: Melhora movimentação, salto e alcance sobre vãos, permite subir automaticamente degraus de um bloco e fornece Pressa e proteção contra queda.

Os efeitos das armaduras despertas são controlados pela tecla **Alternar Armadura Desperta**, configurada por padrão em `U`.<br>
O NH desativa por padrão a colocação automática de luz das calças despertas, mantendo a habilidade das botas despertas de transformar terra sob o usuário em grama.

As receitas de despertar usam gemas avançadas, componentes de Ichorium e outros dispositivos mágicos, com alta instabilidade.<br>
Uma vez estabelecida a produção de materiais, são necessários um Altar de Infusão estável e reservas suficientes de essência. Veja [Fabricação por Infusão](./infusion_crafting.md) para fornecimento e estabilidade do altar.

## Ferramentas de Ichorium e a Dimensão da Rocha Matriz

A <ItemLink id="ThaumicTinkerer:ichorPick" showIcon="left" />, a <ItemLink id="ThaumicTinkerer:ichorShovel" showIcon="left" />, o <ItemLink id="ThaumicTinkerer:ichorAxe" showIcon="left" /> e a <ItemLink id="ThaumicTinkerer:ichorSword" showIcon="left" /> não perdem durabilidade e podem ser despertados posteriormente.

Clique com Shift + botão direito para alternar o modo de trabalho de uma ferramenta desperta:

- <ItemLink id="ThaumicTinkerer:ichorPickGem" showIcon="left" />: Mineração de bloco único, **área 5×5** e **linha de 10 blocos**, com a habilidade de quebrar rocha matriz.
- <ItemLink id="ThaumicTinkerer:ichorShovelGem" showIcon="left" />: Mineração de bloco único, **área 5×5** e coluna vertical do mesmo tipo de bloco.
- <ItemLink id="ThaumicTinkerer:ichorAxeGem" showIcon="left" />: Corte de bloco único, **área 5×5** e derrubada de árvores inteiras.
- <ItemLink id="ThaumicTinkerer:ichorSwordGem" showIcon="left" />: Ataques de alvo único, ataques em área contra criaturas próximas do mesmo tipo e um modo que concede Corações de Alma.

> [!WARNING]
> A mineração em área e em linha afeta vários blocos de uma vez. Antes de usar ferramentas despertas perto da sua base ou de dispositivos, verifique o modo atual e a direção para evitar quebrar blocos que pretende manter.

**Dimensão da Rocha Matriz**

A habilidade de quebrar rocha matriz da Picareta de Ichorium Desperta também dá acesso à **Dimensão da Rocha Matriz**. Minerar rocha matriz em **Y=0–4** na Superfície enquanto estiver agachado cria uma entrada. Lá dentro, você pode continuar minerando rocha matriz e os veios verticais de minério dentro dela.

Essa dimensão oferece um espaço especial de mineração. O GTNH ajusta seu conteúdo de minérios; mineradores convencionais precisam primeiro de espaço para trabalhar, portanto planeje um meio adequado de limpar a rocha matriz.

O livro de missões alerta que sair pode colocá-lo na superfície próxima ou dentro de blocos. Prepare métodos de retorno, ferramentas de mineração e registros de localização antes de entrar para reduzir problemas causados pela mudança nos pontos de entrada e saída.

## Dispositivos KAMI de Construção e Teletransporte

**Armazenando e colocando grandes quantidades de blocos**

- Uma vez vinculado a um tipo de bloco, o <ItemLink id="ThaumicTinkerer:blockTalisman" showIcon="left" /> absorve blocos correspondentes do inventário além de um pack, deixando um pack disponível para uso. Ele armazena mais de 2 bilhões de blocos de um tipo e pode depositá-los em recipientes ou colocá-los no mundo.
- O <ItemLink id="ThaumicTinkerer:placementMirror" showIcon="left" /> pré-visualiza e coloca blocos em uma área selecionada. Os materiais podem vir do inventário ou de Anéis do Buraco Negro contendo o bloco necessário.
- A <ItemLink id="ThaumicTinkerer:protoclay" showIcon="left" /> alterna entre as ferramentas de Ichorium Despertas do portador para usar a ferramenta adequada ao alvo atual.
- A <ItemLink id="ThaumicTinkerer:ichorPouch" showIcon="left" /> fornece um grande inventário portátil enquanto mantém as funções de uma Bolsa de Focos. O NH impede seu uso na dimensão dos sonhos do Witchery.

**Portais Celestiais e Retorno**

Um <ItemLink id="ThaumicTinkerer:warpGate" showIcon="left" /> usa uma <ItemLink id="ThaumicTinkerer:skyPearl" showIcon="left" /> para registrar a posição de outro portal. Cada portal comporta **10 destinos**, conectando bases, locais de mineração e outros pontos usados com frequência.

Vincule uma Pérola Celestial a um portal de destino e insira-a no portal de partida para criar uma conexão de mão única. Uma rota de volta exige uma pérola configurada em cada extremidade. A interface do portal também pode restringir conexões vindas de outros portais.

O <ItemLink id="ThaumicTinkerer:focusRecall" showIcon="left" /> usa uma Pérola Celestial vinculada na barra rápida e consome Vis para teletransportar o conjurador até seu destino, estendendo uma rede fixa de teletransporte em um meio portátil de voltar para casa.

</Column>