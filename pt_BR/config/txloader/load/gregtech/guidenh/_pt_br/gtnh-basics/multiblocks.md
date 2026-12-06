---
navigation:
  title: Máquinas Multiblock
  icon: structurelib:item.structurelib.constructableTrigger
  parent: ./gtnh-basics-index.md
---

# Máquinas Multiblock

> [!NOTE]
> Alguns links estão quebrados porque suas páginas não estão disponíveis no momento. Ajude a apoiar o desenvolvimento do GTNH [contribuindo com o guia](https://github.com/GTNewHorizons/GTNH-Guide-Pack)!

Uma **Multiblock** é uma máquina construída a partir de dois ou mais blocos. Os tamanhos variam de pequenas Refinarias Térmicas (Thermal Refineries) a superestruturas massivas como a Forja dos Deuses (Forge of the Gods). Elas costumam ter um propósito muito específico e são sempre melhores que seu equivalente de bloco único (singleblock) — ex.: funcionam mais rápido, têm receitas melhores —, caso exista um. A maioria das multiblocks tem suas próprias carcaças e estrutura exclusivas, mas a entrada/saída (I/O) de itens, fluidos e energia é quase universal. Itens são transferidos por barramentos (buses), fluidos por escotilhas (hatches) e energia por escotilhas de energia/dínamo (energy/dynamo hatches). Há também a escotilha de manutenção (maintenance hatch) para reparar a máquina e a escotilha de silenciador (muffler hatch) para liberar poluição. Use a dica de ferramenta (tooltip) e/ou o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para ver quais barramentos/escotilhas são necessários e onde eles se encaixam na estrutura geral.

> [!IMPORTANT]
> Nem todas as multiblocks no GTNH são do GregTech. Há algumas selecionadas de outros mods (ex.: Caldeiras e Fundições do Railcraft) que não seguem nenhuma das informações desta página. Visite as páginas individuais delas para mais detalhes.

---

# Construção

Embora as multiblocks venham em uma variedade de formatos, tamanhos e carcaças, há muitos componentes comuns para a entrada/saída (I/O) de itens, fluidos e energia. As subseções a seguir descrevem o propósito e a função de cada um. Note que as multiblocks raramente exigem TODOS esses componentes para se formarem e que pode haver restrições quanto às suas quantidades e localizações. Sempre verifique a dica de ferramenta (tooltip) e o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para obter informações detalhadas sobre os requisitos de construção de uma multiblock.

## Controlador

O controlador é o coração da multiblock. Ele determina o posicionamento e a orientação de toda a estrutura, bem como as configurações operacionais da máquina. Clique com o botão direito no controlador para abrir a interface gráfica (GUI), que contém (1) o nome da máquina no topo, (2) o status da máquina, (3) um botão de som, (4) alguns parâmetros configuráveis, (5) o painel de energia e (6) quaisquer substituições manuais (manual overrides). Uma breve descrição de cada parâmetro configurável e substituição manual é fornecida abaixo.

- **Modo de Descarte (Void Mode)** - Determina o comportamento da multiblock quando não há espaço no barramento de saída e/ou na escotilha de saída. Escolha descartar (void) apenas itens, apenas fluidos ou ambos. Descartar nada significa pausar temporariamente a máquina até que haja espaço suficiente para todos os produtos.
- **Separação de Entrada (Input Separation)** - Impede que ingredientes SÓLIDOS em diferentes barramentos de entrada sejam usados na mesma receita, incluindo quaisquer circuitos programados (programmed circuits). Isso é particularmente útil para multiblocks com alto potencial de conflito de receitas.
- **Modo em Lote (Batch Mode)** - Executa múltiplos da mesma receita como uma única receita grande. Isso NÃO fornece nenhum tipo de desconto de tempo nem aumenta a vazão da máquina. O objetivo é reduzir o lag e melhorar o TPS diminuindo o número de verificações de receita.
- **Bloquear Receita (Lock Recipe)** - Impede que a multiblock execute outras receitas. Isso pode ser definido enquanto uma multiblock está em execução ou antes da receita desejada.
- **Atualizar Estrutura (Update Structure)** - Força uma verificação de estrutura. As multiblocks já fazem verificações periódicas de estrutura, mas isso pode economizar alguns segundos (ou minutos) de espera.
- **Chave de Energia (Power Switch)** - Ativa ou desativa a multiblock. Isso NÃO interrompe receitas ativas.

Há duas opções dentro do painel de energia. A primeira é definir o número máximo de paralelos, que por padrão é o máximo disponível. Não há muitos motivos para reduzi-lo ou definir o valor manualmente, a menos que haja um cenário muito específico que exija precisão absoluta em vez de eficiência energética. A segunda opção alterna os eventos de falha de energia (powerfail), o que inclui a mensagem no chat e o ícone piscante de falha de energia que aparece ao olhar para o controlador à distância. No multijogador, use o primeiro comando para convidar outros jogadores para a mesma equipe do SpaceProject e compartilhar informações de falha de energia. Use o segundo comando para limpar imediatamente todos os ícones de falha de energia do mundo.

/sp invite 
/powerfails clear


Há também algumas interações e atalhos exclusivos para alterar as configurações operacionais da máquina sem precisar entrar na interface gráfica. Todos eles envolvem clicar com o botão direito no controlador com algum tipo de ferramenta do GregTech na mão. Isso reduz a durabilidade da ferramenta, mas funciona muito bem com o Anel de Loki (Ring of Loki) para configurar rapidamente várias máquinas ao mesmo tempo.

- **Chave Inglesa (Wrench)** - Gira o controlador e, portanto, toda a estrutura. Agache e clique com o botão direito (sneak right-click) para espelhar o controlador horizontalmente.
- **Chave de Fenda (Screwdriver)** - Ativa/desativa a separação de entrada. Também usada para alterar o modo de certas multiblocks.
- **Alicate de Corte (Wire Cutters)** - Ativa/desativa o modo em lote.
- **Martelo Macio (Soft Mallet)** - Ativa/desativa a máquina.
- **Martelo (Hammer)** - Ativa/desativa o abafamento de som.
- **Ferro de Solda (Soldering Iron)** - Define a intensidade (forte/fraca) do sinal de redstone vindo de coberturas (covers). Isso não é exclusivo de controladores.

## Barramentos (Buses)

<ItemImage id="minecraft:chest" /> **Barramento de Entrada (Input Bus)** / <ItemImage id="minecraft:chest" /> **Barramento de Saída (Output Bus)**

Os barramentos de entrada e saída servem para inserir e extrair ingredientes SÓLIDOS, respectivamente. Fluidos e gases não podem ser fornecidos por meio de células, baldes ou recipientes semelhantes. Barramentos de entrada não puxam automaticamente de inventários adjacentes, mas barramentos de saída enviam automaticamente para inventários adjacentes, caso exista um. O nível (tier) do barramento determina a capacidade disponível ou o número total de espaços de item (item slots):

| Nível | ULV | LV | MV | HV+ |
|------|-----|----|----|-----|
| Espaços | 1 | 4 | 9 | 16 |

Clique com o botão direito em um barramento de entrada com uma chave de fenda para ativar/desativar o filtro que impede a entrada no barramento de quaisquer ingredientes sem utilidade na multiblock. Agache e clique com o botão direito no barramento de entrada com uma chave de fenda para ativar/desativar os modos de ordenação e limitação. O modo de ordenação empurra constantemente os itens para os espaços mais acima, enquanto o modo de limitação impede que mais de uma pilha (stack) de um item entre no barramento. Há também um filtro na interface gráfica dos barramentos de saída para travá-los em itens específicos (arraste do NEI).

- **Super Barramentos (Super Buses)** - Uma melhoria em relação aos barramentos de entrada/saída comuns, embora a única diferença seja a capacidade de espaços. Barramentos comuns têm limite de 16 espaços, enquanto super barramentos variam de 32 a 160 espaços. O problema, no entanto, é que são muito mais caros e exigem um barramento de entrada comum de Nível+3 para serem fabricados. O super barramento LV, por exemplo, é fabricado a partir de cinco módulos de esteira LV, dois motores LV e um barramento de entrada EV.

- **Barramento de Entrada de Estoque (ME) (Stocking Input Bus)** e **Barramento de Saída (ME) (Output Bus)** - Uma melhoria ainda melhor em relação aos barramentos de entrada/saída comuns, pois conectam-se diretamente a uma rede AE2 para entrada/saída (I/O) perfeita de itens. Clique com o botão direito com um alicate de corte para permitir que canais ME conectem-se a qualquer lado, incluindo outros barramentos/escotilhas. A versão avançada suporta até mesmo puxada automática (auto-pull), permitindo que ela se abasteça com qualquer item da rede.

## Escotilhas (Hatches)

<ItemImage id="minecraft:cauldron" /> **Escotilha de Entrada (Input Hatch)** / <ItemImage id="minecraft:cauldron" /> **Escotilha de Saída (Output Hatch)**

As escotilhas de entrada e saída servem para inserir e extrair ingredientes FLUIDOS, respectivamente. Escotilhas de entrada não puxam automaticamente de inventários adjacentes, mas escotilhas de saída enviam automaticamente para inventários adjacentes, caso exista um. O nível da escotilha determina a capacidade disponível. Escotilhas de entrada podem tecnicamente "armazenar" muito mais do que esses valores colocando uma pilha de células grandes de fluido em seu inventário.

| Nível | ULV | LV | MV | HV | EV | IV | ... |
|------|-----|----|----|----|----|----|-----|
| Capacidade | 8,000 L | 16,000 L | 32,000 L | 64,000 L | 128,000 L | 256,000 L | ... |

Clique com o botão direito em uma escotilha de saída com uma chave de fenda para alterar se deve emitir vapor e/ou outros fluidos. Como alternativa, defina o filtro na interface gráfica da escotilha de saída para travá-la em um fluido específico (arraste do NEI).

- **Escotilhas de Entrada Quádruplas (Quadruple Input Hatches)** - Uma melhoria em relação às escotilhas de entrada comuns que podem armazenar até quatro fluidos diferentes simultaneamente com 1/4 da capacidade de uma escotilha de entrada comum do mesmo nível. Elas combinam bem com canos de fluido quádruplos para transportar vários fluidos.

- **Escotilha de Entrada de Estoque (ME) (Stocking Input Hatch)** e **Escotilha de Saída (ME) (Output Hatch)** - Uma melhoria ainda melhor em relação às escotilhas de entrada/saída comuns, pois conectam-se diretamente a uma rede AE2 para entrada/saída (I/O) perfeita de fluidos. Clique com o botão direito com um alicate de corte para permitir que canais ME conectem-se a qualquer lado, incluindo outras escotilhas/barramentos. A versão avançada suporta até mesmo puxada automática (auto-pull), permitindo que ela se abasteça com qualquer fluido da rede.

## Escotilhas de Energia e Dínamo

<ItemImage id="minecraft:redstone_block" /> **Escotilha de Energia (Energy Hatch)** / <ItemImage id="minecraft:redstone_block" /> **Escotilha de Dínamo (Dynamo Hatch)**

Servem para inserir e extrair energia em um nível de tensão específico. Mais especificamente, uma escotilha de energia padrão pode fornecer até 2A de energia para uma multiblock e uma escotilha de dínamo padrão pode extrair até 1A de energia de uma multiblock. Tenha muito cuidado para usar a tensão e a amperagem corretas com essas escotilhas; caso contrário, cabos podem queimar, ingredientes podem ser descartados (void) e máquinas podem explodir.

- **Escotilhas de Dínamo com Buffer (Buffered Dynamo Hatches)** - Uma pequena melhoria em relação às escotilhas de dínamo padrão e podem extrair até 4A de energia de uma multiblock. Elas também têm um buffer interno um pouco maior para armazenar energia quando não há para onde ela ir. *(Obsoletas a partir da 2.9 — em vez disso, use uma escotilha Multi-Ampere de 4A.)*

- **Escotilhas Multi-Ampere (Multi-Amp Hatches)** - Uma melhoria em relação às escotilhas de energia/dínamo padrão e podem transferir até 64A de energia para/de uma multiblock. Se elas são permitidas ou não depende muito da multiblock.

- **Escotilhas a Laser (Laser Hatches)** - Desbloqueadas bem mais tarde no jogo e podem transferir milhões de amperes para/de uma multiblock por meio de canos a vácuo a laser (laser vacuum pipes). Novamente, se elas são permitidas ou não depende muito da multiblock.

## Escotilha de Manutenção (Maintenance Hatch)

<ItemImage id="minecraft:iron_door" /> **Escotilha de Manutenção (Maintenance Hatch)**

Esta escotilha serve para reparar quaisquer problemas de manutenção — ocorrências aleatórias que aumentam o consumo de energia da multiblock em 10% cada. Há seis problemas de manutenção diferentes no total, e ter todos eles simultaneamente é o bastante para desligar a multiblock. Cada um gera uma mensagem bem específica no controlador e corresponde a uma ferramenta específica do GregTech. O WAILA também exibe **HAS PROBLEMS** em texto vermelho ao olhar para o controlador.

Repare problemas de manutenção abrindo a escotilha de manutenção, pegando a ferramenta necessária e clicando com o botão esquerdo no botão central. Isso consome uma pequena quantidade de durabilidade e/ou carga a cada uso.

| Problema de Manutenção | Ferramenta para Corrigir |
|------------------------|--------------------------|
| "Pipe is loose" | Chave Inglesa (Wrench) |
| "Screws are loose" | Chave de Fenda (Screwdriver) |
| "Something is stuck" | Martelo Macio (Soft Mallet) |
| "Platings are dented" | Martelo (Hammer) |
| "Circuitry burned out" | Ferro de Solda (Soldering Iron) |
| "That doesn't belong there" | Pé de Cabra (Crowbar) |

Há uma chance de 1 em 6,000 a cada 50 segundos de tempo de funcionamento (runtime) para que um novo problema de manutenção apareça. Isso dá uma média de 300,000 segundos ou 83.3 horas de funcionamento entre problemas de manutenção. Multiblocks desativadas ou ociosas não aumentam o tempo de funcionamento e, portanto, não geram problemas de manutenção nem aumentam a probabilidade deles. Multiblocks sem escotilhas de manutenção ignoram a mecânica completamente.

Há alguns tipos diferentes de escotilhas de manutenção e métodos para repará-las, listados abaixo. Escotilhas de manutenção podem ser compartilhadas entre máquinas (wallshared), embora os reparos ainda tenham que ser feitos para cada uma individualmente.

- **Caixa de Ferramentas (LV) (Tool Box)** - Armazena até nove ferramentas e aplica todas elas simultaneamente quando uma escotilha de manutenção é clicada com o botão direito de FORA de sua interface gráfica interna. Isso consome durabilidade e/ou carga de todas as ferramentas dentro dela, independentemente do(s) problema(s) presente(s). Material de solda para o ferro de solda também pode ser armazenado e usado a partir da Caixa de Ferramentas. Pode ser automatizada com um Tablet de Dinamismo (Dynamism Tablet) e precisa de uma cobertura de manutenção (maintenance cover).

- **Fita Adesiva Reforçada Avançada BrainTech Aerospace (MV) (BrainTech Aerospace Advanced Reinforced Duct Tape)** - Um item de uso único que resolve todos os problemas de manutenção simultaneamente. A fita aparece visualmente ao redor da escotilha de manutenção, mas isso não impede problemas de manutenção futuros nem reduz as chances de eles ocorrerem.

- **Foco de Varinha: Manutenção (HV) (Wand Focus: Maintenance)** - Um foco de varinha reutilizável do Thaumcraft do mod Electromagic Tools que resolve todos os problemas de manutenção simultaneamente ao custo de 25 ignis, 25 terra e 25 ordo. Descontos de vis e a melhoria de foco econômico (frugal focus upgrade) podem reduzir o custo desses reparos.

- **Módulo de Downlink de Drone (IV) (Drone Downlink Module)** - Repara automaticamente quaisquer problemas de manutenção se houver um Centro de Drones (Drone Centre) ativo dentro do alcance da escotilha. Drones de Nível 1 e Nível 2 têm chance de cair e serem destruídos a cada segundo, mas corrigir problemas de manutenção é totalmente gratuito. Ele também permite o controle remoto sobre multiblocks conectadas, o que é muito útil após uma queda de energia generalizada.

- **Escotilha de Manutenção Automática (LuV) (Auto Maintenance Hatch)** - Repara automaticamente qualquer problema de manutenção ao custo de 4 fitas adesivas (duct tape), 2 células de lubrificante, 4 parafusos de aço e 2 circuitos HV. O inventário interno tem quatro espaços no total, ou um para cada tipo de item.

- **Escotilha de Manutenção de Fita Automática (UV) (Auto-Taping Maintenance Hatch)** - Repara automaticamente qualquer problema de manutenção sem custo. A solução definitiva para a manutenção.

## Escotilha de Silenciador (Muffler Hatch)

<ItemImage id="minecraft:dispenser" /> **Escotilha de Silenciador (Muffler Hatch)**

Esta escotilha libera a poluição da máquina. Deve haver pelo menos um bloco de ar na frente da escotilha de silenciador para que a multiblock funcione. Mesmo canos e fios são considerados uma obstrução. A quantidade de poluição gerada depende da multiblock e do nível da escotilha de silenciador:

| Nível | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV |
|------|----|----|----|----|----|-----|-----|----|-----|
| Poluição | 100% | 87% | 75% | 62% | 50% | 37% | 25% | 12% | 0% |

Se a poluição estiver desativada, as escotilhas de silenciador ainda são obrigatórias, mas o nível delas deixa de ser relevante.

## Compartilhamento de Paredes (Wallsharing)

Uma propriedade única das multiblocks do GregTech é a capacidade de compartilhar partes de sua estrutura (wallshare) para economizar carcaças, vidros, bobinas, barramentos/escotilhas e mais. Basta sobrepor estruturas para permitir que várias máquinas usem o(s) mesmo(s) bloco(s) simultaneamente. Há *pouquíssimas* exceções em que isso não beneficia o jogador e, portanto, é extremamente útil durante todo o jogo, seja construindo um segundo [Alto-Forno Elétrico](../tiers/lv/electric-blast-furnace.md) ou um segundo Olho da Harmonia (Eye of Harmony).

Escotilhas de manutenção e de silenciador são sempre seguras de compartilhar, mas tenha cuidado ao compartilhar escotilhas de energia, pois elas só conseguem puxar até 2A de energia. Garanta que as receitas de uma multiblock não excedam 1A de energia e repare problemas de manutenção o quanto antes; caso contrário, o custo adicional de energia pode fazer ambas as máquinas sofrerem falha de energia (powerfail).

---

# Uso

Embora as multiblocks operem de forma muito semelhante às [máquinas de bloco único](../singleblock/singleblock-index.md), há algumas diferenças distintas. A primeira e mais importante é que as multiblocks **descartam (void)** ingredientes quando sofrem falha de energia. Não há como reiniciar a receita como nas máquinas de bloco único; os ingredientes simplesmente desaparecem, permanentemente. A multiblock também desliga e precisa ser reiniciada manualmente. Verifique periodicamente seu armazenamento de energia para evitar que isso aconteça e desligue multiblocks ou pare de usá-las quando os níveis de energia estiverem baixos. Certifique-se também de que toda a multiblock esteja carregada por chunks (chunkloaded) para evitar que o controlador carregue antes das escotilhas de energia.

## Overclocking

Um overclock ocorre quando a energia fornecida é pelo menos 1 nível de tensão (voltage tier) maior do que o exigido pela receita. Máquinas de bloco único só conseguem isso com máquinas de nível superior, mas multiblocks podem usar escotilhas de energia de nível superior e/ou múltiplas escotilhas. O jogador encontra o overclocking pela primeira vez ao usar o [Alto-Forno Elétrico](../tiers/lv/electric-blast-furnace.md); duas escotilhas de energia são necessárias para fornecer 4A de energia LV, simulando 1A de energia MV. Há dois tipos diferentes de overclocks, e o usado depende da própria multiblock. Aquelas sob "misto" ("mixed") podem usar ambos na mesma receita ou dependem de uma melhoria. Aquelas sob "único" ("unique") seguem suas próprias regras especiais e não se encaixam em nenhuma das categorias.

- **Overclocks Imperfeitos** - Consomem 4x a energia para 2x a velocidade (4/2). Este é o comportamento padrão da maioria das multiblocks. Por exemplo, considere uma receita que normalmente leva 128 EU/t e 60s para rodar, num total de 153,600 EU. Um overclock imperfeito muda isso para 512 EU/t e 30s para rodar, num total de 307,200 EU. Note que a energia total é dobrada, o que significa que a velocidade extra nem sempre vale o custo adicional de energia. Como alternativa, construa mais da mesma multiblock no mesmo nível de tensão para obter o mesmo efeito pela metade da energia.

- **Overclocks Perfeitos** - Consomem 4x a energia para 4x a velocidade (4/4). A energia total permanece a mesma, então não há desvantagem em aumentar a tensão/amperagem fornecida. O único motivo para construir várias da mesma multiblock com overclocks perfeitos é quando não há espaço suficiente para escotilhas de energia adicionais. Pouquíssimas multiblocks permitem overclocks perfeitos.

O overclocking só é possível até 1 tick, pois essa é a menor unidade de tempo no Minecraft, mas quase toda multiblock no GTNH é capaz de fazer subticking ou aumentar seu número de paralelos por uma quantidade correspondente para simular overclocks adicionais. A única exceção é a Linha de Montagem Avançada (Advanced Assembly Line), que tem limite de 1 tick por fatia (slice).

## Paralelos (Parallels)

Um paralelo é um múltiplo de uma receita que roda simultaneamente com a original. Paralelos aumentam a vazão e o consumo de energia de uma multiblock sem aumentar a duração geral da receita. Dois paralelos, por exemplo, dobram o EU/t para processar o dobro do número de entradas simultaneamente. O EU total permanece o mesmo, assim como nos overclocks perfeitos, o que significa que paralelos são perfeitamente eficientes em energia e muito poderosos. Note que adicionar paralelos NÃO é o mesmo que aumentar o tamanho do lote (batch size) — este último serve apenas para economizar TPS e não aumenta a vazão da multiblock.

- **Tamanho do Lote (Batch Size)** - Mais receitas por iteração, mesmo EU/t, maior duração.
- **Paralelos (Parallels)** - Mais receitas por iteração, maior EU/t, mesma duração.

Paralelos são calculados DEPOIS dos descontos de energia e ANTES dos overclocks. Considere uma receita que consome 2,000 EU/t ao longo de 16 segundos no Volcanus, que oferece 8 paralelos e usa apenas 90% do EU/t normalmente exigido. O desconto de energia primeiro reduz a receita base para 1,800 EU/t ao longo de 16 segundos. Se houver energia suficiente para o número máximo de paralelos, a multiblock consome 8 x 1,800 = 14,400 EU/t ao longo de 16 segundos. Se ainda houver energia suficiente e bobinas altas o bastante para conceder um overclock perfeito, a multiblock consome 4 x 14,400 = 57,600 EU/t ao longo de 4 segundos. Por fim, um overclock imperfeito aumenta o consumo de energia para 4 x 57,600 = 230,400 EU/t ao longo de 2 segundos.

EU/t = Base EU/t x EU Usage x Parallels x 4^Overclocks


## Solução de Problemas (Troubleshooting)

Se uma multiblock não estiver funcionando, a primeira coisa a fazer é abrir o controlador para obter uma pista sobre o que está errado. A seguir estão algumas mensagens de erro comuns e o que elas podem significar. Se nada mais der certo, releia a dica de ferramenta (tooltip) e os requisitos de construção na wiki antes de reconstruir toda a multiblock com o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" />.

### \*\* HAS PROBLEMS \*\*

- Precisa de Manutenção
  - Use as ferramentas dentro da interface gráfica da Escotilha de Manutenção, **OU**
  - Clique com o botão direito com a Caixa de Ferramentas (Tool Box) na Escotilha de Manutenção
    - Deve ter o conjunto completo de ferramentas
    - O Ferro de Solda deve estar carregado
    - Precisa de material de solda (consumível)
- Volcanus sem Pirotéum (Pyrotheum) - causa descarte (voiding) e problemas de manutenção
- Congelador Criogênico (Cryogenic Freezer) sem Criotéum (Cryotheum) - causa descarte (voiding) e problemas de manutenção

### \*\* INCOMPLETE STRUCTURE \*\*

- Multiblock construída incorretamente
  - Faltam peças - segure Shift esquerdo sobre o controlador no NEI
  - As peças estão na posição errada
  - Excede os máximos ou não atinge os mínimos
  - Carcaças erradas - alguns blocos são visualmente semelhantes
  - A Escotilha de Energia é de nível insuficiente
  - Bobinas ou tipos de carcaça misturados
  - O controlador está voltado para o interior da multiblock
  - Algo dentro de uma multiblock que deveria ser oca
- Estrutura não reconhecida
  - Não construída em um único chunk ou totalmente carregada por chunks (chunkloaded)
  - Quebre e recoloque o Controlador

### Não Liga (Does Not Turn On)

- Sem energia
  - A linha de energia tem quebras / não está conectada
  - Uma cobertura (cover) está bloqueando a transmissão de energia em algum lugar
  - Transformadores não estão orientados corretamente
  - A entrada da Escotilha de Energia não está voltada para a energia
  - Gerador(es) não estão ligados e conectados
  - Gerador(es) sem combustível
  - O Buffer de Bateria (Battery Buffer) não tem baterias
  - Baterias não estão carregadas
  - O nível da bateria e do buffer não correspondem
- Receita incorreta
  - Líquidos não estão na Escotilha de Entrada
  - Itens não estão no Barramento de Entrada
  - Circuito Programado (Programmed Circuit) não definido no Barramento de Entrada / Controlador
  - Ingredientes errados, verifique por metadados (metadata)
  - Bobinas/Carcaças/Escotilha de Energia de nível insuficiente para a receita
  - Bloqueada por itens de receita inutilizáveis nos barramentos/escotilhas
- Desativada
  - Atingida com Martelo Macio (Soft Mallet)
  - Pressione o botão de energia no controlador
- Sem Escotilha de Energia - adicione pelo menos uma Escotilha de Energia para aceitar energia
- Estrutura insuficiente - a configuração da multiblock não atende às necessidades da receita; gás/líquido precisa de uma saída em um local diferente

### Liga e Depois Descarta / Desliga (Turns On then Voids / Shuts Down)

- Energia insuficiente
  - Geração de energia insuficiente - verifique a receita
  - Energia demais sendo usada por outras máquinas
  - Energia insuficiente entregue devido à perda nos cabos (cable loss)
  - Limitada em excesso por diodo ou transformador
  - Buffers de Bateria emitem apenas 1A por bateria
  - A receita está fazendo overclock, consumindo mais energia do que o esperado
  - Nem todas as Escotilhas de Energia estão conectadas à energia
  - Escotilhas de Energia insuficientes para aceitar energia (máx. de 2A cada)
- Escotilha de Silenciador (Muffler) bloqueada
  - O silenciador não está apontando para fora
  - O silenciador não tem um bloco de ar acima dele
  - Escotilhas de Silenciador Avançadas precisam de filtros de ar (air filters)
- Consumíveis Faltando
  - Item de turbina para Filtros de Ar e Turbinas
  - Criotéum para o Congelador Criogênico
  - Pirotéum para o Volcanus

### Saída Errada (Wrong Output)

- Circuito incorreto definido
- Separação de entrada não ativada em uma configuração com múltiplos barramentos
- Condições de água/lava não atendidas para o Quebrador de Rochas (Rock Breaker)

### Descarta Aleatoriamente / Funciona de Forma Intermitente (Voids at Random / Runs Intermittently)

- Perda de energia - outra máquina está disputando amperes, ou a produção de energia é inconsistente
- Trabalho Concluído (Job Done) - não restam ingredientes para processar, ou não há poluição nos chunks para o Filtro de Ar

### Precisa de Mais Energia (Needs More Power)

- Nível de Escotilha de Energia insuficiente
- Nível de carcaça/casco (hull) insuficiente para a receita

### Transbordou (Overflowed)

- Incompatibilidade entre bobinas e carcaças de calor (heat casings)

### Espaço de Saída Insuficiente (Not Enough Output Space)

- A saída não tem espaços suficientes para a receita
- A saída está cheia/faltando
- Falta uma saída para produtos direcionais
  - O EBF precisa de uma escotilha no topo para gás e uma escotilha na parte inferior para fluidos

### Nenhuma Receita Válida Encontrada (No Valid Recipe Found)

- Nenhuma combinação de itens válidos / item errado
- Falta escotilha/barramento de entrada