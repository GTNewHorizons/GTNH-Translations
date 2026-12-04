---
item_ids:
- Automagy:blockTally
- Automagy:blockThirstyTank
- Thaumcraft:blockMirror:0
navigation:
  title: Automação Mágica
  parent: ./index.md
  icon: 'Automagy:blockTally'
  position: 40
---

# Automação Mágica

<Column width="600" align="center" gap="8">

<Column width="300" align="center" wrap="top-bottom" gap="0">
  <FloatingImage src="/assets/images/thaumcraft_logo.png" x="50" y="132" width="2078" height="445" displayWidth="300" wrap="inline" title="Thaumcraft" />
</Column>

O Thaumcraft e o **Automagy** fornecem instalações para coleta de itens, monitoramento de inventário, transporte por longas distâncias e fornecimento de fluidos.<br>
Eles podem se conectar a tubos existentes, redes ME e controles de redstone para lidar com partes específicas de um sistema de produção.

Seus principais usos envolvem <Color color="#B7A0D6">coleta e distribuição, condições de inventário, transporte espacial e suporte à produção</Color>.

## Coleta e Distribuição de Itens

**Coletando itens largados**

Um <ItemLink id="Thaumcraft:blockChestHungry" showIcon="left" /> absorve itens largados que tocam nele. Posicionado onde um dispositivo ejeta itens, ele coleta os produtos em um inventário para que a logística existente os extraia.

**Retirando itens de inventários adjacentes**

Um <ItemLink id="Automagy:blockGreedyChest" showIcon="left" /> monitora itens adicionados a inventários vizinhos e transfere uma parte para si mesmo de acordo com suas configurações.<br>
Sua parcela padrão é de 50%. Abra suas configurações com uma varinha para selecionar as direções de extração e os modos de operação.

- **Distribuição proporcional:** Retira uma parcela escolhida das entradas para um inventário adjacente, dividindo uma fonte entre diferentes usos.
- **Manutenção de estoque:** Retira itens de acordo com uma quantidade alvo, mantendo um suprimento fixo para uma ramificação da linha de produção.
- **Retirada de excedente:** Deixa o estoque exigido em um inventário adjacente e retira a quantidade acima do limite.
- **Filtragem de itens:** Use um <ItemLink id="Automagy:enchantedPaper:1" showIcon="left" /> ou <ItemLink id="Automagy:enchantedPaper:2" showIcon="left" /> para selecionar quais itens participam da distribuição.

Um Baú Ganancioso não retirará itens de um funil diretamente abaixo dele. Transferências entre dois Baús Gananciosos também dependem de suas configurações de direção.<br>
Ao usar um ao lado do buffer de receitas de uma máquina, configure primeiro as direções e os filtros para evitar desviar ingredientes necessários.

**Preservando amostras de itens**

Um <ItemLink id="Automagy:blockTenaciousChest" showIcon="left" /> preserva amostras de cada tipo de item, impedindo que a automação que segue suas regras de extração remova todos eles.<br>
Ele tenta separar um item em uma pilha própria para que o estoque restante possa continuar sendo extraído. Jogadores ainda podem remover os itens reservados manualmente.

Este recipiente é ideal para sementes, mudas e amostras de triagem. Uma vez configurado, a logística pode extrair continuamente o estoque excedente enquanto preserva as amostras necessárias para reiniciar a produção ou identificar itens.

## Espelhos e Transporte por Longas Distâncias

Pares vinculados de blocos de <ItemLink id="Thaumcraft:blockMirror:0" showIcon="left" /> transferem itens por longas distâncias e até entre dimensões. Itens podem ser jogados em um espelho ou inseridos por meio da logística. A extremidade receptora precisa de um inventário ou dispositivo de coleta de itens para lidar com a saída.

Espelhos Mágicos padrão vinculam-se em pares. Quando removidos, retêm suas informações de emparelhamento anteriores e também podem ser vinculados a um novo alvo. Após mover um espelho, verifique seu local de recebimento e suas instalações de coleta.

Grandes quantidades de tráfego contínuo acumulam tensão nos espelhos, reduzindo a velocidade de saída. Essa tensão desaparece com o tempo, e essência de Ordo também pode ajudar a removê-la.<br>
Quando várias linhas de produção compartilham um ponto de coleta, leve em conta tanto a vazão do espelho quanto a capacidade de processamento da extremidade receptora.

**Enviando itens para casa enquanto viaja**

Um <ItemLink id="Thaumcraft:HandMirror" showIcon="left" /> pode ser carregado com você. Uma vez vinculado a um Espelho Mágico fixo, sua interface envia itens de volta para aquele local.<br>
É útil para enviar itens para a base enquanto explora, coleta recursos ou transporta suprimentos. Sistemas existentes de coleta e triagem podem recebê-los na base.

**Combinando múltiplas fontes**

Um <ItemLink id="Automagy:blockMirrorAlt:0" showIcon="left" /> aceita apenas entradas. Use um <ItemLink id="Automagy:crystalEye" showIcon="left" /> para selecionar um Espelho Mágico que já esteja emparelhado, conectando o dispositivo àquele canal de transporte de espelho.

Múltiplos Espelhos de Fusão podem enviar itens de diferentes locais para um ponto de coleta compartilhado, atendendo fazendas espalhadas, dispositivos de processamento e pontos distantes de coleta. O Espelho Mágico alvo deve manter um emparelhamento válido, e a extremidade de saída precisa de coleta contínua de itens.

> [!WARNING]
> As saídas de espelhos podem gerar itens largados no chão. As instalações de coleta, a capacidade de armazenamento e a velocidade de saída da extremidade receptora devem dar conta da vazão real para evitar que itens fiquem no chão e desapareçam. Confirme o local de recebimento antes de enviar materiais valiosos pelos espelhos.

## Monitoramento de Inventário e Controle Automático

**Sinais baseados em quantidades de itens**

Uma <ItemLink id="Automagy:blockTally" showIcon="left" /> lê os itens em um inventário alvo e emite um sinal de redstone de acordo com as condições definidas por uma Lista Branca ou Lista Negra Rúnica. Ela fica voltada para o inventário verificado e emite o sinal na direção oposta.

Conecte o resultado ao controle de redstone de um dispositivo de produção para reabastecer estoques baixos, parar em uma quantidade alvo ou acionar outro dispositivo assim que um conjunto de materiais estiver pronto.

Caixas de Contagem também podem usar lentes para alterar o que detectam:

- <ItemLink id="Automagy:tallyLens:1" showIcon="left" />: Detecta itens soltos no local alvo, permitindo verificar acúmulos em um ponto de coleta.
- <ItemLink id="Automagy:tallyLens:2" showIcon="left" />: Verifica os possíveis drops do bloco alvo, incluindo resultados comuns e de Toque Suave, permitindo que a presença de um bloco específico se torne uma condição de ativação.

**Lendo inventários remotamente**

Um <ItemLink id="Automagy:blockRemoteComparator" showIcon="left" /> usa um Olho Cristalino para se vincular a um alvo e lê o estado de comparador de um inventário ou bloco compatível em até 20 blocos. Isso permite que dispositivos de detecção fiquem perto da fiação de controle, deixando as faces do inventário livres para conexões de logística.

Posicionado acima de uma Caixa de Contagem, um Comparador Remoto repassa informações sobre os itens em um inventário distante para a caixa avaliar. Caixas de Contagem e Comparadores Remotos também podem retransmitir informações de alvos em cadeia, levando condições de inventário para pontos de controle mais distantes.

**Detectando contagem de entidades**

Um <ItemLink id="Automagy:blockEntitySignal" showIcon="left" /> detecta entidades de um tipo selecionado dentro do alcance, com a quantidade delas afetando a intensidade do sinal.<br>
Use um <ItemLink id="Automagy:crystalEntityEye" showIcon="left" /> para selecionar o tipo alvo. Animais adultos ou filhotes podem ser selecionados separadamente, tornando o dispositivo útil para reprodução, abate e outras instalações controladas por contagem de entidades.

A área máxima de detecção é de 11×11×11. Blocos sólidos ao redor do dispositivo alteram as direções e a área de detecção: bloquear uma face limita a detecção naquela direção e a estende para o lado oposto. Vidro, água e blocos semelhantes não obstruem a detecção da mesma forma.<br>
Ao posicioná-lo perto de cercados de animais, verifique sua cobertura em relação às paredes.

**Ativação temporizada**

Uma <ItemLink id="Automagy:blockHourglassMagic" showIcon="left" /> fornece temporização repetível e saída de redstone.<br>
Ela pode produzir pulsos quando a contagem termina, sinais contínuos durante a contagem, saída alternada e breves interrupções. Sinais de entrada também podem iniciar, reiniciar ou parar o temporizador.

Uma Ampulheta Mágica fornece temporização para abastecimento intermitente, coleta periódica ou ativação de dispositivos. Após ajustar seu tempo e modos com uma varinha, combine-a com condições de inventário para decidir quando um dispositivo pode operar.

**Fiação de Redcrystal**

O <ItemLink id="Automagy:blockRedcrystal" showIcon="left" /> pode ser fixado em diferentes faces de blocos e contornar quinas. Uma varinha ajusta as conexões com o redcrystal vizinho, ajudando a rotear controles ao redor de instalações compactas.

- <ItemLink id="Automagy:blockRedcrystalAmp" showIcon="left" />: Amplifica um sinal recebido e o emite em uma direção selecionada.
- <ItemLink id="Automagy:blockRedcrystalDim" showIcon="left" />: Limita a intensidade máxima do sinal de saída.
- <ItemLink id="Automagy:blockRedcrystalDense" showIcon="left" />: Deixa passar apenas sinais que atinjam a intensidade mínima escolhida.
- <ItemLink id="Automagy:blockRedcrystalRes" showIcon="left" />: Quando dois cristais ficam voltados um para o outro, transmitem sinais pelo espaço em linha reta, a até 15 blocos de distância.
- <ItemLink id="Automagy:blockRedcrystalMerc" showIcon="left" />: Transmite sinais de redstone através de Espelhos Mágicos emparelhados. Vincule cada extremidade ao seu espelho correspondente e posicione-a dentro de 8 blocos desse espelho.

O Redcrystal Mercurial pode enviar condições de inventário da extremidade receptora de volta para linhas de produção distantes, coordenando fornecimento e coleta por meio da logística de espelhos.

## Coleta e Fornecimento de Fluidos

Um <ItemLink id="Automagy:blockThirstyTank" showIcon="left" /> tem capacidade padrão de 16.000 mB. Ele coleta e armazena um tipo de fluido e pode se conectar a tubos de fluidos. Absorve líquidos conectados que possam ser coletados com um balde, encontrando fontes por meio de regiões conectadas do mesmo líquido.

A configuração padrão do GTNH preserva fontes de água adjacentes, permitindo que um tanque ao lado de uma fonte puxe água continuamente. A configuração atual também permite que tanques expostos coletem água da chuva. Para outros fluidos, posicione o tanque de acordo com a conectividade da poça.

**Adicionando funções com glifos**

Cada uma das seis faces de um Tanque Sedento pode conter um glifo. A face escolhida importa para funções direcionais. Capacidade, velocidade e efeitos de descarte podem ser configurados conforme necessário.

- <ItemLink id="Automagy:glyph:3" showIcon="left" />: Libera fluido para o recipiente na direção daquela face.
- <ItemLink id="Automagy:glyph:4" showIcon="left" />: Retira fluido do recipiente na direção daquela face.
- <ItemLink id="Automagy:glyph:5" showIcon="left" />: Realiza coleta ativa apenas enquanto recebe um sinal de redstone.
- <ItemLink id="Automagy:glyph:6" showIcon="left" />: Retém um pouco de fluido para evitar que o tanque seja completamente esvaziado.
- <ItemLink id="Automagy:glyph:7" showIcon="left" />: Aumenta a frequência de coleta. Múltiplos glifos desse tipo a aumentam ainda mais.
- <ItemLink id="Automagy:glyph:8" showIcon="left" />: Adiciona 16.000 mB de capacidade por glifo.

Glifos de Sifonagem e Inveja fornecem fluido entre recipientes adjacentes. Um Glifo de Temperança pode se conectar ao monitoramento de inventário ou a controles de produção. Para manter um tipo fixo de fluido, um Glifo de Preservação deixa uma reserva que mantém o tanque vinculado àquele tipo.

> [!WARNING]
> Um <ItemLink id="Automagy:glyph:1" showIcon="left" /> aceita e destrói fluido além da capacidade do tanque, enquanto um <ItemLink id="Automagy:glyph:2" showIcon="left" /> destrói continuamente o fluido dentro dele. Ao organizar a recuperação de fluidos ou o manuseio de subprodutos, certifique-se de que fluidos que você precisa preservar não entrem em tanques configurados para descarte.

**Ordenha automática**

Com um <ItemLink id="Automagy:glyph:9" showIcon="left" /> instalado, o tanque procura vacas na direção do glifo e coleta leite, interrompendo sua coleta habitual de líquidos ao redor. As vacas devem estar dentro da área de detecção relevante, e o tanque precisa de espaço para a saída e de uma forma de extraí-la.

No NH, cada vaca tem um tempo de recarga de ordenha de 2000 ticks de jogo, ou cerca de 100 segundos em velocidade normal. O tempo de recarga é armazenado na vaca, portanto vários tanques compartilhando uma mesma vaca ficam sujeitos ao mesmo limite. Glifos do Glutão aumentam a frequência de busca; uma produção sustentada também depende do número de vacas disponíveis para ordenha em rodízio.

## Suporte à Produção

**Acelerando o crescimento de plantações**

Uma <ItemLink id="Thaumcraft:blockMetalDevice:8" showIcon="left" /> usa essência de Planta (Herba) para acelerar plantas dentro de sua cobertura de luz efetiva. Ela dá suporte a fazendas de plantações comuns, como trigo, cenoura e batata, com a colheita e a coleta sendo feitas por dispositivos existentes.

Posicione-a de modo que a luz cubra a área plantada e mantenha um fornecimento de Herba.

**Reprodução de animais**

Uma <ItemLink id="Thaumcraft:blockMetalDevice:13" showIcon="left" /> consome essência de Vida (Victus) para colocar animais elegíveis dentro do alcance em modo de reprodução. Assim que oito ou mais animais de uma espécie estiverem presentes, a lâmpada para de incentivar a reprodução dessa espécie.

Combine-a com um Signum Entia e dispositivos existentes de coleta animal para que a reprodução, o controle populacional e o processamento de produtos cuidem, cada um, de uma parte do sistema. Filhotes dentro do alcance também contam para o limite, portanto o layout do cercado e a velocidade do processamento seguinte afetam a produção contínua.

**Mineração direcional**

Um <ItemLink id="Thaumcraft:blockWoodenDevice:5" showIcon="left" /> é instalado acima ou abaixo de um <ItemLink id="Thaumcraft:blockWoodenDevice:4" showIcon="left" />. Com um <ItemLink id="Thaumcraft:FocusExcavation" showIcon="left" /> e uma picareta inseridos, o redstone controla a mineração na direção selecionada.

Encantamentos no foco e na picareta afetam o desempenho, enquanto a durabilidade da picareta afeta por quanto tempo a operação pode continuar. Os produtos saem pela porta de saída da base ou entram em um inventário colocado ali. Após alterar a direção, verifique o caminho de mineração e a posição de saída.

Essência de Entropia (Perditio) ou o Centi-Vis correspondente aumenta a velocidade de perfuração. Organize a direção, as ferramentas e as instalações de coleta ao redor da área a ser minerada, com Centi-Vis fornecido por uma rede de nodos existente.

### Usos Adicionais de Golens

Golens podem complementar o transporte, a colheita e as interações de itens entre dispositivos. O núcleo instalado neles determina seu trabalho. Use um <ItemLink id="Thaumcraft:GolemBell" showIcon="left" /> para vincular inventários, locais e alvos de trabalho.

- **Núcleos de alquimia** transportam essência entre alambiques, potes e dispositivos compatíveis.
- **Núcleos de colheita** cuidam de plantações maduras compatíveis, usando melhorias adequadas para replantar. Dispositivos de coleta podem recolher os drops.
- **Núcleos de uso** simulam cliques com um item ou com a mão vazia, atendendo alvos que suportam essas interações.

Ao usar um golem, escolha seu núcleo, material e melhorias para a tarefa e deixe um caminho até seus alvos. Assim que os dispositivos cuidarem da coleta, distribuição e controle de inventário, os golens podem lidar com as interações restantes.

</Column>