---
item_ids:
- Thaumcraft:ItemEldritchObject:0
- Thaumcraft:ItemEldritchObject:2
- Thaumcraft:ItemEldritchObject:3
- Thaumcraft:ItemSanityChecker
- Thaumcraft:ItemSanitySoap
- Thaumcraft:ItemBathSalts
- WarpTheory:item.warptheory.paper
- WarpTheory:item.warptheory.cleanser
navigation:
  title: Distorção e Conhecimento Arcano
  parent: ./index.md
  icon: 'Thaumcraft:ItemEldritchObject:0'
  position: 30
---

# Distorção e Conhecimento Arcano

<Column width="600" align="center" gap="8">

<Column width="300" align="center" wrap="top-bottom" gap="0">
  <FloatingImage src="/assets/images/thaumcraft_logo.png" x="50" y="132" width="2078" height="445" displayWidth="300" wrap="inline" title="Thaumcraft" />
</Column>

O conhecimento Eldritch explora os segredos mais profundos do mundo, mas muitas vezes desvia seus estudantes do caminho.<br>
Aprofundar-se em pesquisas proibidas acumula gradualmente <Color color="#B7A0D6">Distorção</Color>.<br>
Os sussurros, alucinações e mudanças físicas que ela traz também podem levar a descobertas em <Color color="#B7A0D6">Estudos Eldritch</Color>.

Estudos Eldritch abrange metal do vazio, energia primal e a exploração das Terras Exteriores, conectando-se à Fornalha Alquímica Avançada, ao Núcleo de Cajado do Primal e às pesquisas posteriores do KAMI.
O **Warp Theory** do GTNH expande os eventos de Distorção e fornece formas de lidar com a Distorção permanente.

## Origens e Tipos de Distorção

Pesquisas marcadas com avisos roxos de conhecimento proibido no Thaumonomicon são uma grande fonte de Distorção.<br>
Fabricar certos itens, comer alguns alimentos e usar ferramentas mágicas também podem adicionar Distorção; procure as marcações relevantes nas entradas de pesquisa e nas dicas dos itens.

| Tipo | Propriedades | Tratamento |
| --- | --- | --- |
| **Distorção Temporária** | Desaparece gradualmente durante as verificações de Distorção | Espere, ou remova com itens como Sabão Higienizador |
| **Distorção Pegajosa** | Não desaparece naturalmente; também chamada de Distorção normal | O Sabão Higienizador tem chance de reduzi-la; itens de limpeza de addons também podem removê-la |
| **Distorção Permanente** | O Sabão Higienizador comum não consegue removê-la | No NH, itens como Lágrimas Puras e Talismãs de Purificação podem removê-la |

Equipamentos com a propriedade **Distorcendo (Warping)** também adicionam Distorção aos cálculos de eventos.<br>
Essa contribuição vem de itens atualmente vestidos ou empunhados e desaparece quando são desequipados; itens de limpeza não removem a propriedade do equipamento em si.

**Verificando sua Distorção**

A sobreposição IGI do GTNH pode exibir a Distorção diretamente. Você também pode verificá-la com os seguintes itens:

- <ItemLink id="WarpTheory:item.warptheory.paper" showIcon="left" />: Mostra as quantidades exatas de Distorção permanente, pegajosa e temporária no chat quando usado. Mudanças de cor, queimaduras e outras reações também indicam o nível de perigo.
- <ItemLink id="Thaumcraft:ItemSanityChecker" showIcon="left" />: Exibe uma barra de Distorção enquanto empunhado. Roxo escuro representa Distorção permanente, roxo claro representa Distorção pegajosa e rosa representa Distorção temporária. A barra fica cheia em um total combinado de 100; use papel de tornassol para verificar valores maiores.

## Eventos de Distorção e o Temporizador

Os próprios eventos de Distorção do Thaumcraft incluem Fome Antinatural, Repulsa ao Sol, visão embaçada, custos aumentados de Vis e Guardiões Eldritch surgindo em névoa densa. Alguns sussurros também concedem pontos de pesquisa ou novas descobertas.

- **Vis drenado da sua varinha**, afetando fabricações e combates subsequentes.
- **Itens do inventário trocados ou embaralhados**, junto com teleporte aleatório e movimentação incomum.
- **Veneno, Wither, Cegueira** e outros efeitos, ou o surgimento de Morcegos de Fogo e criaturas hostis.
- Eventos que causam danos duradouros, como **explosões com contagem regressiva, decomposição de blocos próximos e invocar um Wither**.

Os eventos são acionados por verificações aleatórias. Os eventos disponíveis também dependem da força da Distorção, do temporizador e da configuração.<br>
A tabela abaixo lista alguns limiares de eventos na configuração padrão do NH. A **força efetiva** usada para selecionar um evento depende da Distorção atual e do temporizador, e equipamentos como placas faciais podem reduzi-la.

| Limiar de Força Efetiva | Risco Adicional |
| --- | --- |
| 50 | Drenar Vis da sua varinha |
| 125 | Trocar itens do inventário |
| 130 | Teleporte aleatório |
| 150 | Embaralhar itens do inventário |
| 160 | Explosão com contagem regressiva |
| 180 | Decomposição de blocos próximos |
| 200 | Invocar um Wither |

A decomposição de blocos afeta blocos, plantas e folhas que o evento pode transformar; explosões com contagem regressiva e Withers podem causar danos adicionais às instalações próximas.<br>
Onde você permanece enquanto acumula Distorção também determina o quanto esses eventos podem causar dano.

**Decaimento de eventos no 2.9**

Depois que você para de ganhar nova Distorção, os eventos enfraquecem gradualmente; eventos aleatórios comuns param assim que o temporizador acaba.<br>
**Ganhar Distorção novamente reativa o temporizador.** Pesquisas proibidas, fabricações relacionadas e outras fontes podem encerrar esse período calmo.<br>
Equipamentos com a propriedade Distorcendo afetam a força do evento, mas **não reiniciam o temporizador**. Distorção pegajosa e permanente existentes permanecem após os eventos pararem.

> [!WARNING]
> Eventos de Distorção alta podem causar explosões, danificar o terreno ou invocar um Wither perto do jogador. Fique longe de máquinas importantes, armazenamento e instalações de outros jogadores ao ganhar grandes quantidades de Distorção, esperar por descobertas Eldritch ou usar itens de limpeza com retaliação.

## Proteção contra Distorção e Alívio de Sintomas

O efeito <Color color="#B7A0D6">Proteção contra Distorção</Color> impede eventos comuns de Distorção enquanto durar. Sua Distorção existente permanece, tornando-o útil para suprimir eventos enquanto você fabrica, explora ou realiza atividades diárias.

**Sais de Banho Purificadores e o Spa Arcano**

Jogar <ItemLink id="Thaumcraft:ItemBathSalts" showIcon="left" /> na água cria Fluido Purificador. Tomar banho nele concede Proteção contra Distorção; maior Distorção permanente encurta a proteção.

Um <ItemLink id="Thaumcraft:blockStoneDevice:12" showIcon="left" /> usa água e Sais de Banho Purificadores para reabastecer o Fluido Purificador na área acima dele, oferecendo uma forma prática de renovar a proteção na sua base.

O <ItemLink id='Botania:brewFlask:0:{brewKey:"warpWard"}' showIcon="left" /> do Botania também fornece Proteção contra Distorção. Cada dose de um frasco comum concede 10 minutos de proteção.

Um <ItemLink id="WarpTheory:item.warptheory.portableshower" showIcon="left" /> equipado reaplica Proteção contra Distorção quando ela expira, tornando-o útil ao usar regularmente equipamentos com a propriedade Distorcendo.

O <ItemLink id="thaumicbases:rosehipSyrup" showIcon="left" /> reduz o nível de efeitos como visão embaçada, Fome Antinatural e Exaustão de Vis, removendo-os quando já estão no nível mais baixo. Ele também trata alguns efeitos negativos comuns de poções.

## Reduzindo e Removendo Distorção

**Sabão Higienizador**

Concluir a animação de uso do <ItemLink id="Thaumcraft:ItemSanitySoap" showIcon="left" /> remove toda a Distorção temporária e tem chance de reduzir a Distorção pegajosa em 1.

- A chance base é de **33%**.
- Proteção contra Distorção adiciona **25 pontos percentuais**.
- Ficar dentro de Fluido Purificador adiciona mais **25 pontos percentuais**, chegando a **83%** quando ambas as condições são atendidas.

Continue usando o sabão até a animação terminar. Usá-lo em Fluido Purificador economiza materiais ao remover grandes quantidades de Distorção pegajosa.

**Sabões do Thaumic Insurgence**

O Thaumic Insurgence fornece opções adicionais de limpeza:

- <ItemLink id="thaumicinsurgence:item.ItemSanitySoapAlpha" showIcon="left" /> (sabão α): Também remove Distorção temporária e tem chance de reduzir a Distorção pegajosa em 1, com uma chance base maior de 50%. Proteção contra Distorção e Fluido Purificador elevam isso para 100%.

- <ItemLink id="thaumicinsurgence:item.ItemSanitySoapBeta" showIcon="left" />: Quando bem-sucedido, converte **1 de Distorção permanente em 2 de Distorção pegajosa**, que pode então ser removida com sabão comum ou α. A chance base é de 10%, com Proteção contra Distorção e Fluido Purificador adicionando 15 pontos percentuais cada. Falhar adiciona 2 de Distorção temporária.

**Lágrima Impura**

A <ItemLink id="WarpTheory:item.warptheory.cleanserminor" showIcon="left" /> remove 5 de Distorção quando a soma da sua Distorção permanente, pegajosa e temporária for de **pelo menos 50**.<br>
Ela remove a Distorção temporária primeiro, depois a pegajosa e então a permanente. Pode reduzir Distorção alta, mas não consegue continuar limpando assim que o total cai abaixo do limiar. Sua pesquisa exige Epifania Eldritch, Papel de Tornassol Arcano e outros pré-requisitos.

**Lágrima Pura**

A <ItemLink id="WarpTheory:item.warptheory.cleanser" showIcon="left" /> remove de uma só vez toda a Distorção temporária, pegajosa e permanente acumulada.<br>
Seu efeito poderoso coloca sua pesquisa atrás de Revelação Eldritch, Ichor e outros pré-requisitos, com requisitos exigentes de materiais.

A missão **Purge Your Warp** oferece outra forma de obter uma Lágrima Pura. Confira as entregas exigidas e as recompensas mesmo que ainda não tenha concluído a pesquisa correspondente.

> [!WARNING]
> Uma Lágrima Pura enfileira uma série de eventos de retaliação com base na sua Distorção antes da limpeza. **Proteção contra Distorção não pode impedir essa retaliação.** Após usá-la, fique longe da sua base até que os eventos concentrados terminem.

**Talismã de Purificação**

Um <ItemLink id="WarpTheory:item.warptheory.amulet" showIcon="left" /> equipado tenta periodicamente reduzir a Distorção, removendo gradualmente a Distorção permanente também. Ele é indicado para limpeza contínua.

O processo de limpeza ainda enfileira eventos comuns de Distorção. Proteção contra Distorção atrasa esses eventos, que podem retomar após o término da proteção; escolha um local adequado para ficar enquanto limpa.

## Descobrindo Pesquisas Eldritch

As duas descobertas Eldritch vêm de verificações aleatórias durante eventos de Distorção do Thaumcraft. Elas usam a **soma da Distorção permanente e pegajosa do jogador**:

- **Epifania Eldritch**: Pode desbloquear quando o total for **maior que 25**, revelando a aba Eldritch no Thaumonomicon e abrindo caminhos de pesquisa como metal do vazio e o Verificador de Sanidade.
- **Revelação Eldritch**: Pode desbloquear quando o total for **maior que 50**. É um pré-requisito para Abrir o Olho e algumas pesquisas avançadas de Eldritch.

Distorção temporária e Distorção de equipamentos não contam para esses limiares. Atingir a quantidade necessária ainda deixa você aguardando uma verificação aleatória, então o tempo necessário varia.

**Proteção contra Distorção impede essa verificação.** Se você usa regularmente um Chuveiro Portátil ou mantém outra fonte de proteção, remova-o e espere em uma área preparada para eventos de Distorção.<br>
Você pode reduzir sua Distorção após receber as descobertas; as pesquisas desbloqueadas permanecem disponíveis.

## Culto Carmesim e Abrindo o Olho

<Column width="240" align="right" wrap="square" alignItems="center" gap="4">

<GameScene interactive={true} width="240" height="280" showBackground={false} allowLayerSlider={false} gridButtonEnabled={false}>
  <ImportStructure src="/assets/structures/eldritch_obelisk.snbt" />
  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

<Column width="120" align="center" gap="0">

Obelisco Eldritch Comum

</Column>

<GameScene interactive={true} width="240" height="280" showBackground={false} allowLayerSlider={false} gridButtonEnabled={false}>
  <ImportStructure src="/assets/structures/crimson_cult_obelisk.snbt" />
  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

<Column width="120" align="center" gap="0">

Obelisco do Culto Carmesim

</Column>

</Column>

Enquanto explora, você pode descobrir dois tipos de Obeliscos Eldritch. Clérigos Carmesins e Cavaleiros Carmesins podem ser encontrados perto de obeliscos do Culto Carmesim, e derrotá-los pode render <ItemLink id="Thaumcraft:ItemEldritchObject:1" showIcon="left" />.<br>

Analisar os inimigos relevantes ajuda a revelar pistas de pesquisa. Segure o livro e clique com o botão direito para lê-lo, desbloqueando **Culto Carmesim**.<br>
Cavaleiros Carmesins lutam corpo a corpo, enquanto Clérigos Carmesins usam magia à distância.

(Clérigos Carmesins não atacam se não forem provocados. Deixar alguns clérigos vivos permite que Cavaleiros Carmesins continuem surgindo, aumentando muito suas chances de obter <ItemLink id="Thaumcraft:ItemEldritchObject:1" showIcon="left" />.)

Guardiões Eldritch também podem aparecer ao redor da área do ritual. Esses locais são boas fontes de Ritos Carmesins, Olhos Eldritch e análises relacionadas.

Após concluir **Culto Carmesim** e **Revelação Eldritch**, você pode pesquisar **Abrindo o Olho** para obter acesso às Terras Exteriores.

O ritual exige um Obelisco Eldritch de qualquer um dos tipos gerado naturalmente e intacto, com seu Altar Eldritch na base e o Nodo Sinistro acima preservados.<br>
Insira **4 <ItemLink id="Thaumcraft:ItemEldritchObject:0" showIcon="left" />** no altar e clique com o botão direito nele com uma varinha para abrir um Portal Eldritch.<br>
O ritual tem um requisito base de **100 de Vis de cada um dos seis aspectos primais**. **Descontos de Vis de fabricação arcana se aplicam.**

Olhos Eldritch podem cair de Guardiões Eldritch ou ser feitos por infusão após concluir a pesquisa Abrindo o Olho.<br>
O nodo acima do altar participa da abertura do portal; engarrafá-lo ou convertê-lo afeta o ritual.

O Gadomancy fornece o **Portão dos Andarilhos do Vazio**, uma entrada artificial construída usando um Manipulador de Nodos e um Foco de Redirecionamento.<br>
Ele também exige Olhos Eldritch e Vis de varinha. A pesquisa correspondente mostra sua estrutura.

> [!WARNING]
> O Portão dos Andarilhos do Vazio permite que apenas uma entidade passe por ele, após o que a entrada desaparece. Prepare outro meio de retornar ou esteja pronto para concluir o desafio das Terras Exteriores antes de sair.

## Explorando as Terras Exteriores

<Color color="#B7A0D6">As Terras Exteriores</Color> são um labirinto separado construído de Pedra Antiga. Corredores conectam salas contendo inimigos, Urnas Antigas, pistas de pesquisa e áreas de chefe. Uma expedição geralmente envolve encontrar uma sala de chave, obter um Tablete Rúnico, abrir uma sala de chefe e retornar com uma Pérola Primordial.

Entrar por um Portal Eldritch concede a pesquisa **As Terras Exteriores**. Blocos especiais e glifos revelam pistas adicionais de pesquisa; obter uma pérola abre caminhos extras de pesquisa Eldritch e de addons no Thaumonomicon.

**O labirinto e pistas de pesquisa**

<Column width="240" align="right" wrap="square" alignItems="center" gap="4">

<GameScene interactive={true} width="240" height="280" showBackground={false} allowLayerSlider={false} gridButtonEnabled={false}>
  <ImportStructure src="/assets/structures/eldritch_key_room.snbt" />
  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

<Column width="120" align="center" gap="0">

Sala de Chave

</Column>

</Column>

- <ItemLink id="Thaumcraft:blockEldritch:5" showIcon="left" /> e <ItemLink id="Thaumcraft:blockCosmeticSolid:11" showIcon="left" />: Analise-os após entrar nas Terras Exteriores para descobrir **Revelações nas Terras Exteriores** e saber mais sobre o labirinto.
- **Bibliotecas e outras salas especiais**: Seus layouts diferem dos corredores comuns e contêm blocos especiais e saques ligados a pesquisas.
- **Urnas Antigas**: Encontradas em corredores e salas, liberam saques quando quebradas. Urnas de maior qualidade também podem aparecer ao redor de salas de chefe.
- **Salas de chave**: Um Tablete Rúnico flutua acima do pedestal de pedra central, guardado por Guardiões Eldritch. Essas salas são a fonte de tabletes gerados naturalmente.
- **Entradas de salas de chefe**: Um Mecanismo de Trancamento Antigo exige um Tablete Rúnico para ser ativado.

Os inimigos no labirinto incluem Guardiões Eldritch, Cascas Cambaleantes e Caranguejos Eldritch. Corredores estreitos afetam ataques à distância e movimentação; névoa densa, efeitos negativos e ramificações também podem atrasar a exploração.

As Terras Exteriores restringem formas comuns de voo criativo e levitação do Thaumcraft, então mudanças de elevação ao longo dos corredores importam.<br>
Marcar a entrada, as ramificações exploradas e as salas de chefe ajuda você a encontrar o caminho de volta.

## Tabletes Rúnicos e Mecanismos de Trancamento Antigos

Um <ItemLink id="Thaumcraft:ItemEldritchObject:2" showIcon="left" /> é a chave para abrir uma sala de chefe das Terras Exteriores.<br>
Tabletes gerados naturalmente aparecem no centro de salas de chave dedicadas. Procure no labirinto para encontrar um e então leve-o até a entrada de uma sala de chefe.

Após concluir Abrindo o Olho, você pode pesquisar **Tablete Rúnico** e fabricar tabletes por infusão. A pesquisa em si adiciona 5 de Distorção, e a receita tem uma instabilidade de **10**.

Os ingredientes principais incluem:

- <ItemLink id="DraconicEvolution:infoTablet" showIcon="left" /> como ingrediente central.
- **2 Olhos Eldritch** e **4 Sementes do Vazio**.
- <ItemLink id="ThaumicExploration:pureZombieBrain" showIcon="left" />.
- <ItemLink id="Automagy:crystalBrain:3" showIcon="left" />.

<Column width="240" align="right" wrap="square" alignItems="center" gap="4">

<GameScene interactive={true} width="240" height="280" showBackground={false} allowLayerSlider={false} gridButtonEnabled={false}>
  <ImportStructure src="/assets/structures/eldritch_boss_door.snbt" />
  <IsometricCamera yaw="90" pitch="0" />
</GameScene>

<Column width="120" align="center" gap="0">

Porta da Sala de Chefe

</Column>

</Column>

Os requisitos de essência são **128 Praecantatio, 64 Alienis, 64 Cognitio, 32 Iter, 32 Tenebrae e 32 Vacuos**.<br>
Tabletes fabricados são úteis assim que você tiver os materiais e o fornecimento de essência, reduzindo o tempo gasto procurando uma sala de chave a cada expedição.

**Uso e consumo**

Clicar com o botão direito no mecanismo de trancamento com um tablete consome **1 tablete**. Após um curto período de carregamento, o mecanismo transforma a sala e cria seu desafio.

Cada mecanismo só pode ser ativado uma vez. Após obter mais tabletes, procure salas de chefe ainda não abertas em novos labirintos.<br>
Os desafios das Terras Exteriores incluem um Construto Eldritch, um Guardião Eldritch (Eldritch Warden), o Culto Carmesim e Mácula. O tipo de sala é determinado pela geração do mundo.

## Desafios de Chefe nas Terras Exteriores

**Construto Eldritch**

O construto possui duas formas de combate. Um ataque que derrotaria seu corpo inicial faz com que ele descarte a cabeça e entre em uma forma sem cabeça, continuando a luta.<br>
Perder a cabeça também causa uma explosão. Derrote o corpo transformado para obter uma Pérola Primordial.

Essa transformação interrompe o ritmo do combate; fique atento à explosão e aos ataques seguintes ao lutar a curta distância.

**Guardião Eldritch (Eldritch Warden)**

O guardião ataca principalmente com projéteis Eldritch à distância e pode aplicar Wither, Fraqueza e outros efeitos.<br>
Ele surge com vida de absorção adicional. Esgotar esse escudo ativa uma fúria, tornando-o brevemente invulnerável e criando um campo de força.

Deixe espaço suficiente para desviar de seus projéteis e campo de força. Derrotar o guardião rende uma Pérola Primordial e uma Bolsa de Tesouro Rara.

**Culto Carmesim**

O Portal Carmesim no centro da sala invoca continuamente Cavaleiros e Clérigos Carmesins, seguido por um Pretor Carmesim. O pretor restaura a vida dos cultistas próximos; lidar com ele primeiro torna os inimigos restantes mais fáceis de limpar.

O portal tem forte regeneração de vida antes de o pretor aparecer. **A Pérola Primordial nesta sala cai do Portal Carmesim**, que deve ser derrotado. O pretor também derruba uma Bolsa de Tesouro Rara.

**Mácula**

Essas salas contêm terreno maculado e vários tentáculos, incluindo Tentáculos de Mácula Gigantes. Seus ataques e o ambiente maculado interferem na movimentação, portanto leve em conta seu posicionamento e os ataques de outros tentáculos ao limpá-los.

O último Tentáculo de Mácula Gigante derrotado derruba uma Pérola Primordial. Derrotar apenas um pode deixar outros Tentáculos de Mácula Gigantes na sala.

Mantenha Proteção contra Distorção durante uma expedição nas Terras Exteriores para reduzir eventos adicionais de Distorção durante o combate. Após concluir o desafio, use o portal de retorno para sair.

### Metal do Vazio e Energia Primal

**Metal do vazio**

Após as pesquisas Epifania Eldritch e Taumio, você pode pesquisar metal do vazio. <ItemLink id="Thaumcraft:ItemResource:17" showIcon="left" /> é usado para fazer <ItemLink id="Thaumcraft:ItemResource:16" showIcon="left" />, e também é exigido para Olhos Eldritch, Tabletes Rúnicos e vários dispositivos de addons.

O metal do vazio abre vários caminhos:

- **Ferramentas e armaduras de metal do vazio**: Algumas ferramentas e equipamentos reparam sua própria durabilidade e têm a propriedade Distorcendo.
- **Ponteiras de varinha de metal do vazio**: Reduzem os custos de Vis da varinha e suportam melhorias posteriores de varinha.
- **Armazenamento avançado de essência**: Expande a capacidade de armazenamento para aspectos individuais, suportando receitas maiores de alquimia e infusão.
- **Vestes de Taumaturgo do Vazio**: Combinam proteção, descontos de Vis e habilidades como as dos Óculos Reveladores.
- **Caminhos de materiais de addons**: Pesquisas sobre metal das sombras, equipamentos da Fortaleza das Sombras e equipamentos Primordiais continuam construindo sobre as descobertas de metal do vazio.

**Energia primal e o Núcleo de Cajado do Primal**

<ItemLink id="Thaumcraft:ItemResource:15" showIcon="left" /> é um ingrediente importante na fabricação Eldritch, usado para Olhos Eldritch, o Britador Primal e várias receitas mágicas avançadas.

**Foco de Varinha: Primal** dispara esferas poderosas de energia primal que podem danificar o ambiente ao redor. Tanto o foco quanto suas esferas fazem parte dos pré-requisitos de análise para o Núcleo de Cajado do Primal.<br>
O núcleo de cajado baseia-se em pesquisas sobre vários núcleos de cajado elementais. Veja [Varinhas, Vis e Nodos](./wands_vis_nodes.md) para sua capacidade, carregamento e pré-requisitos.

## Pérolas Primordiais e Seus Usos em Pesquisas

Uma <ItemLink id="Thaumcraft:ItemEldritchObject:3" showIcon="left" /> é uma recompensa importante das Terras Exteriores e um material fundamental para desenvolver dispositivos Eldritch mais avançados.<br>
Analisá-la revela a pesquisa **Pérola Primordial**, conectando-se à Fornalha Alquímica Avançada, ao Britador Primal, à Manipulação Primordial de Nodos e a vários caminhos de pesquisa de addons.

**Fornalha Alquímica Avançada**

A Fornalha Alquímica Avançada aumenta o buffer e a capacidade de processamento da extração de essência, usando Centi-Vis de Ignis, Perditio e Aqua.<br>
Sua pesquisa também exige conhecimento de Destilação de Essência e energia de Centi-Vis. Assim que as construções e a fornalha estiverem prontas, ela pode se conectar ao armazenamento e à logística de essência existentes para atender às demandas de grandes receitas de infusão.

Veja [Alquimia e Essência](./alchemy_essentia.md) para seus componentes, entradas, saídas e fornecimento de energia.

**Britador Primal**

O <ItemLink id="Thaumcraft:ItemPrimalCrusher" showIcon="left" /> combina habilidades da Pá do Escavador de Terra, da Picareta do Núcleo e de ferramentas de metal do vazio. Ele minera terra e pedra em uma área **3×3** e tem chance de transformar minérios elegíveis em Aglomerados Nativos.<br>
Ele repara sua própria durabilidade, tornando-o útil tanto para grandes escavações quanto para combate.

**Manopla Primordial e dispositivos de addons**

A <ItemLink id="WitchingGadgets:item.WG_PrimordialGlove" showIcon="left" /> do Witching Gadgets comporta um nodo de aura e o usa para recarregar Gemas Infundidas encaixadas. Seus encaixes estabilizam as gemas, permitindo que suas habilidades sejam reutilizadas após a recarga.

Pérolas também são usadas para anéis avançados, equipamentos Primordiais e conteúdos de addons como Thaumic Horizons e Tainted Magic.<br>
Esses caminhos consomem quantidades substanciais de essência e materiais avançados. Um suprimento constante de pérolas permite desenvolver dispositivos de produção, ferramentas e proteção separadamente.

### Manipulação Primordial de Nodos

A pesquisa **Manipulação Primordial de Nodos** fornece uma forma de modificar nodos de aura comuns com pérolas. Usar uma Pérola Primordial em um nodo consome a pérola e altera as quantidades base de aspectos do nodo, com chance de melhorar sua qualidade.

- As quantidades base de **aspectos primais existentes** podem aumentar ou diminuir.
- **Aspectos primais ausentes** têm chance de serem adicionados.
- As quantidades base de **aspectos compostos** podem diminuir.
- Nodos de qualidade **Desvanecendo, Pálido ou Normal** têm chance de melhorar.

Uma pérola pode reagir com um nodo mesmo antes de essa pesquisa ser concluída; concluí-la melhora as chances de algumas mudanças favoráveis. Com um suprimento estabelecido de pérolas, ela oferece outra forma de modificar nodos, levando em conta tanto os resultados aleatórios quanto os custos em pérolas.

Veja [Varinhas, Vis e Nodos](./wands_vis_nodes.md) para nodos personalizados, Manipuladores de Nodos e Nodos Energizados.

## Obtendo um Suprimento Constante de Pérolas Primordiais

**Baga Primordial**

A **Baga Primordial** do CropsNH produz pérolas quando colhida na maturação. Plante uma Pérola Primordial em Estacas de Cultivo como semente para estabelecer a primeira plantação.

- A Baga Primordial não pode ser obtida por cruzamento, espalhar-se naturalmente nem ser cruzada com outras plantas.
- Melhorar seus atributos exige dispositivos como o **Extrator de Genes de Cultivo e o Sintetizador de Cultivo**.
- Suas tags de bioma preferidas incluem **End e Mágico**. Ao menos uma tag de bioma adequada ou umidade suficiente do bioma é necessária para evitar doença na plantação.
- Ela tem um ciclo de crescimento longo e precisa de um ambiente de cultivo estável com aceleração adequada.

**Remontando fragmentos de pérola**

O GTNH também fornece uma rota de <ItemLink id="dreamcraft:PrimordialPearlFragment" showIcon="left" />: processar uma Pérola Primordial em um Martelo de Forja produz **3 fragmentos**. A pesquisa correspondente do Witching Gadgets e a receita de infusão então transformam cada fragmento de volta em uma pérola.

A pesquisa de remontagem exige Pérola Primordial e pré-requisitos ligados a Ichor. Sua receita consome Olhos Eldritch, materiais de Ichor, Blocos de Aurora e grandes quantidades de essência, com uma instabilidade de **20**.<br>
Essa rota transforma uma pérola em várias, tornando-se adequada assim que você tiver um fornecimento completo de materiais de Ichor e infraestrutura de infusão.

## Revitalização de Pérolas e a Pérola Extremamente Primordial

**Revitalização de Pérolas no Witching Gadgets**

Algumas receitas do Witching Gadgets para equipamentos Primordiais drenam a energia de uma pérola, deixando uma <ItemLink id="WitchingGadgets:item.WG_Material:12" showIcon="left" />.<br>
Após concluir a pesquisa **Revitalização de Pérolas**, a infusão pode restaurá-la para uma Pérola Primordial.

A receita usa um fragmento de cada um dos seis aspectos primais e um <ItemLink id="Thaumcraft:blockCrystal:6" showIcon="left" />. Ela exige **64 de essência de cada aspecto primal** e **384 de Praecantatio**, com instabilidade de **10**.<br>
Ao fabricar Manoplas Primordiais, armas e armaduras, essas pérolas restantes podem ser devolvidas ao seu suprimento de materiais.

**Pérola Extremamente Primordial**

A <ItemLink id="Avaritia:big_pearl" showIcon="left" /> vem da integração do Avaritia com o Thaumcraft, desbloqueada após a pesquisa Pérola Primordial.<br>
Sua infusão usa uma Pérola Primordial comum como ingrediente central e **mais 7** ao redor, consumindo **8 pérolas** no total.

Essa infusão tem instabilidade de **12** e exige 64 de essência de cada um dos seis aspectos primais, Alienis e Praecantatio, além de 32 de Terminus. Produzi-la em quantidade exige as reservas de essência correspondentes e estabilidade do altar.

Quando usada como catalisador em receitas posteriores, a Pérola Extremamente Primordial pode ser retida. Ela é usada no Registro Akáshico e em várias receitas de equipamentos Infinity. Ela não empilha; receitas que exigem várias pérolas de uma vez precisam dessa mesma quantidade de pérolas separadas.

## Proteção Adicional: Armadura Primordial

A **Armadura Primordial** consiste em <ItemLink id="WitchingGadgets:item.WG_PrimordialHelm" showIcon="left" />, <ItemLink id="WitchingGadgets:item.WG_PrimordialChest" showIcon="left" />, <ItemLink id="WitchingGadgets:item.WG_PrimordialLegs" showIcon="left" /> e <ItemLink id="WitchingGadgets:item.WG_PrimordialBoots" showIcon="left" />.<br>
Seu caminho de materiais usa equipamentos da Fortaleza das Sombras, metal do vazio e pérolas, valendo a pena considerá-la ao desenvolver proteção mágica avançada.

Cada peça pode ser sintonizada de forma independente a uma **afinidade primal** clicando com Shift + botão direito enquanto a segura. Várias peças sintonizadas ao mesmo aspecto também atendem às contagens de itens exigidas por algumas habilidades.

- **Afinidade com Aer**: Reflete projéteis; pelo menos duas peças sintonizadas com Aer fornecem voo criativo.
- **Afinidade com Terra**: Concede regeneração quando ferido, enquanto as botas também fornecem resistência a recuo.
- **Afinidade com Ignis**: Apaga você automaticamente e reduz dano de fogo e explosão; o capacete pode fornecer Visão Noturna.
- **Afinidade com Aqua**: Remove vários efeitos negativos; o capacete pode fornecer Respiração Aquática e Visão Noturna subaquática.
- **Afinidade com Ordo**: Fornece regeneração e reduz o nível e a duração dos efeitos de status negativos ligados à Distorção do Thaumcraft.
- **Afinidade com Perditio**: Aplica Cegueira e Lentidão aos atacantes quando você é atingido.

O Capacete Primordial também reduz a força efetiva dos eventos do Warp Theory. Ao usá-lo regularmente, combine-o com proteções como um Chuveiro Portátil para gerenciar a Distorção contribuída pelo seu equipamento.

</Column>