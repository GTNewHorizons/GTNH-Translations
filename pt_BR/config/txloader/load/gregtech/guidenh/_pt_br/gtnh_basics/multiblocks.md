---
navigation:
  title: Máquinas Multibloco
  icon: structurelib:item.structurelib.constructableTrigger
  parent: ./gtnh_basics_index.md
---

# Máquinas Multibloco

> [!NOTE]
> Alguns links estão quebrados devido às suas páginas não estarem disponíveis no momento. Ajude a apoiar o desenvolvimento do GTNH [contribuindo com o guia](https://github.com/GTNewHorizons/GTNH-Guide-Pack)!

Um **Multibloco** é uma máquina construída a partir de dois ou mais blocos. Os tamanhos variam desde pequenas Refinarias Térmicas até superestruturas massivas como a Forja dos Deuses. Eles geralmente servem a um propósito muito específico e são sempre melhores do que seu equivalente de bloco único (ou seja, rodam mais rápido, receitas melhores), caso exista um. A maioria dos multiblocos tem seus próprios revestimentos e estrutura exclusivos, mas a entrada/saída (E/S) de itens, fluidos e energia é quase universal. Itens são transferidos via barramentos, fluidos são transferidos via escotilhas, e energia é transferida via escotilhas de energia/dínamo. Há também a escotilha de manutenção para consertar a máquina e a escotilha de silenciador para liberar poluição. Use a dica de ferramenta e/ou o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para ver quais barramentos/escotilhas são necessários e onde eles se encaixam na estrutura geral.

> [!IMPORTANT]
> Nem todos os multiblocos no GTNH são do GregTech. Existem alguns poucos de outros mods (ex.: Caldeiras do Railcraft e Fundições) que não seguem nenhuma das informações desta página. Visite suas páginas individuais para mais detalhes.

---

# Construção

Embora os multiblocos venham em uma variedade de formas, tamanhos e revestimentos, existem muitos componentes comuns para a E/S de itens, fluidos e energia. As subseções a seguir descrevem o propósito e a função de cada um. Observe que os multiblocos raramente exigem TODOS eles para se formarem e que pode haver restrições quanto às suas quantidades e localizações. Sempre verifique a dica de ferramenta e o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para informações detalhadas sobre os requisitos de construção de um multibloco.

## Controlador

O controlador é o coração do multibloco. Ele determina o posicionamento e a orientação de toda a estrutura, bem como as configurações operacionais da máquina. Clique com o botão direito no controlador para abrir a interface que contém (1) o nome da máquina no topo, (2) o status da máquina, (3) um alternador de som, (4) alguns parâmetros configuráveis, (5) o painel de energia e (6) quaisquer substituições manuais. Uma breve descrição de cada um dos parâmetros configuráveis e substituições manuais é fornecida abaixo.

- **Modo de Descarte (Void Mode)** - Determina o comportamento do multibloco quando não há espaço no barramento de saída e/ou na escotilha de saída. Escolha descartar apenas itens, apenas fluidos ou ambos. Não descartar nada significa pausar temporariamente a máquina até que haja espaço suficiente para todos os produtos.
- **Separação de Entrada** - Impede que ingredientes SÓLIDOS em diferentes barramentos de entrada sejam usados na mesma receita, incluindo quaisquer circuitos programados. Isso é particularmente útil para multiblocos com alto potencial para conflitos de receitas.
- **Modo em Lote (Batch Mode)** - Executa múltiplos da mesma receita como uma única receita grande. Isso NÃO fornece nenhum tipo de desconto de tempo nem aumenta a vazão da máquina. O objetivo é reduzir o lag e melhorar o TPS diminuindo o número de verificações de receitas.
- **Travar Receita** - Impede que o multibloco execute outras receitas. Isso pode ser definido enquanto um multibloco está em execução no momento ou antes da receita desejada.
- **Atualizar Estrutura** - Força uma verificação da estrutura. Os multiblocos já fazem verificações periódicas da estrutura, mas isso pode economizar alguns segundos (ou minutos) de espera.
- **Interruptor de Energia** - Ativa ou desativa o multibloco. Isso NÃO interrompe receitas ativas.

Existem duas opções dentro do painel de energia. A primeira é definir o número máximo de paralelos, que por padrão é o máximo disponível. Não há muito motivo para reduzi-lo ou definir manualmente o valor, a menos que haja um cenário muito específico que exija precisão absoluta sobre a eficiência energética. A segunda opção alterna os eventos de falha de energia, o que inclui a mensagem no chat e o ícone piscante de falha de energia que aparece ao olhar para o controlador à distância. No multijogador, use o primeiro comando para convidar outros jogadores para a mesma equipe do SpaceProject e compartilhar informações de falha de energia. Use o segundo comando para limpar imediatamente todos os ícones de falha de energia do mundo.

/sp invite 
/powerfails clear


Existem também algumas interações e atalhos exclusivos para alterar as configurações operacionais da máquina sem ter que entrar na interface. Todos eles envolvem clicar com o botão direito no controlador com algum tipo de ferramenta do GregTech na mão. Isso reduz a durabilidade da ferramenta, mas funciona muito bem com o Anel de Loki para configurar rapidamente várias máquinas ao mesmo tempo.

- **Chave Inglesa** - Gira o controlador e, portanto, toda a estrutura. Agache e clique com o botão direito para inverter o controlador horizontalmente.
- **Chave de Fenda** - Ativa/desativa a separação de entrada. Também usada para alterar o modo de certos multiblocos.
- **Alicate de Corte** - Ativa/desativa o modo em lote.
- **Martelo de Borracha** - Ativa/desativa a máquina.
- **Martelo** - Ativa/desativa o abafamento de som.
- **Ferro de Solda** - Define a intensidade (forte/fraca) do sinal de redstone das tampas. Isso não é exclusivo para controladores.

## Barramentos

<ItemImage id="minecraft:chest" /> **Barramento de Entrada** / <ItemImage id="minecraft:chest" /> **Barramento de Saída**

Barramentos de entrada e saída servem para inserir e extrair ingredientes SÓLIDOS, respectivamente. Fluidos e gases não podem ser fornecidos por meio de células, baldes ou recipientes semelhantes. Os barramentos de entrada não puxam automaticamente de inventários adjacentes, mas os barramentos de saída empurram automaticamente para inventários adjacentes, caso exista um. O nível do barramento determina a capacidade disponível ou o número total de espaços de itens:

| Nível | ULV | LV | MV | HV+ |
|------|-----|----|----|-----|
| Espaços | 1 | 4 | 9 | 16 |

Clique com o botão direito em um barramento de entrada com uma chave de fenda para ativar/desativar o filtro que impede que quaisquer ingredientes sem uso no multibloco entrem no barramento. Agache e clique com o botão direito no barramento de entrada com uma chave de fenda para ativar/desativar o modo de ordenação e limitação. O modo de ordenação empurra constantemente os itens para os espaços mais altos, enquanto o modo de limitação impede que mais de um pack de um item entre no barramento. Há também um filtro na interface dos barramentos de saída para travá-los em itens específicos (arraste do NEI).

- **Super Barramentos** - Uma melhoria em relação aos barramentos de entrada/saída comuns, embora a única diferença seja sua capacidade de espaços. Os barramentos comuns são limitados a 16 espaços, enquanto os super barramentos variam de 32 a 160 espaços. O problema, no entanto, é que são muito mais caros e exigem um barramento de entrada comum de Nível+3 para serem fabricados. O super barramento LV, por exemplo, é fabricado a partir de cinco módulos transportadores LV, dois motores LV e um barramento de entrada EV.

- **Barramento de Entrada com Estoque (ME)** e **Barramento de Saída (ME)** - Uma melhoria ainda melhor em relação aos barramentos de entrada/saída comuns porque se conectam diretamente a uma rede AE2 para E/S contínua de itens. Clique com o botão direito com um alicate de corte para permitir que canais ME se conectem a qualquer lado, incluindo outros barramentos/escotilhas. A versão avançada suporta até mesmo puxada automática (auto-pull), permitindo que ele se abasteça com qualquer item na rede.

## Escotilhas

<ItemImage id="minecraft:cauldron" /> **Escotilha de Entrada** / <ItemImage id="minecraft:cauldron" /> **Escotilha de Saída**

Escotilhas de entrada e saída servem para inserir e extrair ingredientes FLUIDOS, respectivamente. As escotilhas de entrada não puxam automaticamente de inventários adjacentes, mas as escotilhas de saída empurram automaticamente para inventários adjacentes, caso exista um. O nível da escotilha determina a capacidade disponível. As escotilhas de entrada podem tecnicamente "armazenar" muito mais do que essas quantidades colocando um pack de células grandes de fluido em seu inventário.

| Nível | ULV | LV | MV | HV | EV | IV | ... |
|------|-----|----|----|----|----|----|-----|
| Capacidade | 8.000 L | 16.000 L | 32.000 L | 64.000 L | 128.000 L | 256.000 L | ... |

Clique com o botão direito em uma escotilha de saída com uma chave de fenda para alterar se deve sair vapor e/ou outros fluidos. Alternativamente, defina o filtro na interface da escotilha de saída para travá-la em um fluido específico (arraste do NEI).

- **Escotilhas de Entrada Quádruplas** - Uma melhoria em relação às escotilhas de entrada comuns que podem armazenar até quatro fluidos diferentes simultaneamente com 1/4 da capacidade de uma escotilha de entrada comum do mesmo nível. Elas combinam muito bem com tubos de fluido quádruplos para transportar múltiplos fluidos.

- **Escotilha de Entrada com Estoque (ME)** e **Escotilha de Saída (ME)** - Uma melhoria ainda melhor em relação às escotilhas de entrada/saída comuns porque se conectam diretamente a uma rede AE2 para E/S contínua de fluidos. Clique com o botão direito com um alicate de corte para permitir que canais ME se conectem a qualquer lado, incluindo outros barramentos/escotilhas. A versão avançada suporta até mesmo puxada automática (auto-pull), permitindo que ela se abasteça com qualquer fluido na rede.

## Escotilhas de Energia e Dínamo

<ItemImage id="minecraft:redstone_block" /> **Escotilha de Energia** / <ItemImage id="minecraft:redstone_block" /> **Escotilha de Dínamo**

Elas servem para inserir e extrair energia em um nível de tensão específico. Mais especificamente, uma escotilha de energia padrão pode fornecer até 2A de energia a um multibloco e uma escotilha de dínamo padrão pode extrair até 1A de energia de um multibloco. Tenha muito cuidado para usar a tensão e a amperagem corretas com essas escotilhas, caso contrário, os cabos podem queimar, os ingredientes podem ser perdidos (voided) e as máquinas podem explodir.

- **Escotilhas de Dínamo com Buffer** - Uma pequena melhoria em relação às escotilhas de dínamo padrão e podem extrair até 4A de energia de um multibloco. Elas também têm um buffer interno um pouco maior para armazenar energia quando não há para onde ela ir. *(Obsoleto a partir da 2.9 - em vez disso, use uma escotilha Multi-Amp de 4A.)*

- **Escotilhas Multi-Amp** - Uma melhoria em relação às escotilhas de energia/dínamo padrão e podem transferir até 64A de energia para/de um multibloco. Se elas são permitidas ou não depende muito do multibloco.

- **Escotilhas a Laser** - Desbloqueadas muito mais tarde e podem transferir milhões de amperes para/de um multibloco por meio de tubos a vácuo a laser. Novamente, se elas são permitidas ou não depende muito do multibloco.

## Escotilha de Manutenção

<ItemImage id="minecraft:iron_door" /> **Escotilha de Manutenção**

Esta escotilha serve para consertar quaisquer problemas de manutenção -- ocorrências aleatórias que aumentam o consumo de energia do multibloco em 10% cada. Existem seis problemas de manutenção diferentes no total e ter todos eles simultaneamente é o suficiente para desligar o multibloco. Cada um gera uma mensagem muito específica no controlador e corresponde a uma ferramenta muito específica do GregTech. O WAILA também exibe **HAS PROBLEMS** em texto vermelho ao olhar para o controlador.

Conserte problemas de manutenção abrindo a escotilha de manutenção, pegando a ferramenta necessária e clicando com o botão esquerdo no botão central. Isso consome uma pequena quantidade de durabilidade e/ou carga a cada uso.

| Problema de Manutenção | Ferramenta para Consertar |
|-------------------|-------------|
| "Pipe is loose" | Chave Inglesa |
| "Screws are loose" | Chave de Fenda |
| "Something is stuck" | Martelo de Borracha |
| "Platings are dented" | Martelo |
| "Circuitry burned out" | Ferro de Solda |
| "That doesn't belong there" | Pé de Cabra |

Há uma chance de 1 em 6.000 a cada 50 segundos de tempo de execução para que um novo problema de manutenção apareça. Isso dá uma média de 300.000 segundos ou 83,3 horas de execução entre problemas de manutenção. Multiblocos desativados ou ociosos não aumentam o tempo de execução e, portanto, não geram problemas de manutenção nem aumentam a probabilidade deles. Multiblocos sem escotilhas de manutenção ignoram completamente essa mecânica.

Existem alguns tipos diferentes de escotilhas de manutenção e métodos para consertá-las, listados abaixo. As escotilhas de manutenção podem compartilhar paredes (wallshared) entre máquinas, embora os reparos ainda devam ser feitos para cada uma individualmente.

- **Caixa de Ferramentas (LV)** - Comporta até nove ferramentas e aplica todas elas simultaneamente quando uma escotilha de manutenção recebe um clique com o botão direito do lado de FORA de sua interface interna. Isso consome durabilidade e/ou carga de todas as ferramentas internas, independentemente do(s) problema(s) presente(s). Material de solda para o ferro de solda também pode ser armazenado e usado a partir da Caixa de Ferramentas. Pode ser automatizada com uma Tábua do Dinamismo e precisa de uma tampa de manutenção.

- **Fita Adesiva Reforçada Avançada da BrainTech Aerospace (MV)** - Um item de uso único que resolve todos os problemas de manutenção simultaneamente. A fita aparece visualmente ao redor da escotilha de manutenção, mas isso não impede futuros problemas de manutenção nem reduz as chances de ocorrerem.

- **Foco de Varinha: Manutenção (HV)** - Um foco de varinha reutilizável do Thaumcraft (do Electromagic Tools) que resolve todos os problemas de manutenção simultaneamente ao custo de 25 ignis, 25 terra e 25 ordo. Descontos de Vis e o aprimoramento de foco frugal podem reduzir o custo desses reparos.

- **Módulo de Downlink de Drone (IV)** - Conserta automaticamente quaisquer problemas de manutenção se houver um Centro de Drones ativo dentro do alcance da escotilha. Drones de Nível 1 e Nível 2 têm chance de cair e serem destruídos a cada segundo, mas consertar problemas de manutenção é totalmente gratuito. Ele também permite o controle remoto sobre multiblocos conectados, o que é muito útil após uma queda de energia generalizada.

- **Escotilha de Manutenção Automática (LuV)** - Conserta automaticamente qualquer problema de manutenção ao custo de 4 fitas adesivas, 2 células de lubrificante, 4 parafusos de aço e 2 circuitos HV. O inventário interno possui quatro espaços no total, ou um para cada tipo de item.

- **Escotilha de Manutenção com Fita Automática (UV)** - Conserta automaticamente qualquer problema de manutenção sem custo algum. A solução permanente para manutenção.

## Escotilha de Silenciador

<ItemImage id="minecraft:dispenser" /> **Escotilha de Silenciador**

Esta escotilha libera a poluição da máquina. Deve haver pelo menos um bloco de ar na frente da escotilha de silenciador para que o multibloco funcione. Até mesmo tubos e fios são considerados uma obstrução. A quantidade de poluição gerada depende do multibloco e do nível da escotilha de silenciador:

| Nível | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV |
|------|----|----|----|----|----|-----|-----|----|-----|
| Poluição | 100% | 87% | 75% | 62% | 50% | 37% | 25% | 12% | 0% |

Se a poluição estiver desativada, as escotilhas de silenciador ainda são necessárias, mas seu nível não é mais relevante.

## Compartilhamento de Paredes (Wallsharing)

Uma propriedade única dos multiblocos do GregTech é a capacidade de compartilhar paredes de partes de sua estrutura para economizar em revestimentos, vidros, bobinas, barramentos/escotilhas e muito mais. Basta sobrepor estruturas para permitir que várias máquinas usem o(s) mesmo(s) bloco(s) simultaneamente. Existem *pouquíssimas* exceções em que isso não é benéfico para o jogador e, portanto, é extremamente útil durante todo o jogo, seja construindo um segundo [Alto-Forno Elétrico](../multiblocks/lv/electric_blast_furnace.md) ou um segundo Olho da Harmonia.

Escotilhas de manutenção e de silenciador são sempre seguras para compartilhar, mas tenha cuidado ao compartilhar escotilhas de energia, pois elas só podem puxar até 2A de energia. Certifique-se de que as receitas de um multibloco não excedam 1A de energia e conserte problemas de manutenção o mais rápido possível, caso contrário, o custo adicional de energia pode fazer com que ambas as máquinas sofram falha de energia.

---

# Uso

Embora os multiblocos operem de forma muito semelhante às [máquinas de bloco único](../singleblock/singleblock_index.md), existem algumas diferenças distintas. Em primeiro lugar, os multiblocos **destroem (void)** os ingredientes quando sofrem falha de energia. Não há reinício da receita como nos blocos únicos; os ingredientes simplesmente desaparecem permanentemente. O multibloco também desliga e precisa ser reiniciado manualmente. Verifique periodicamente seu armazenamento de energia para evitar que isso aconteça e desligue os multiblocos ou pare de usá-los quando os níveis de energia estiverem baixos. Certifique-se também de que todo o multibloco esteja com chunks carregados (chunkloaded) para evitar que o controlador carregue antes das escotilhas de energia.

## Overclocking

Um overclock ocorre quando a energia fornecida é pelo menos 1 nível de tensão acima do exigido pela receita. Blocos únicos só conseguem isso com máquinas de nível superior, mas multiblocos podem usar escotilhas de energia de nível superior e/ou múltiplas escotilhas de energia. O jogador encontra o overclocking pela primeira vez ao usar o [Alto-Forno Elétrico](../multiblocks/lv/electric_blast_furnace.md); são necessárias duas escotilhas de energia para fornecer 4A de energia LV, simulando 1A de energia MV. Existem dois tipos diferentes de overclocks e o tipo utilizado depende do próprio multibloco. Aqueles classificados como "mistos" podem usar ambos na mesma receita ou dependem de um aprimoramento. Aqueles classificados como "únicos" seguem suas próprias regras especiais e não se encaixam em nenhuma das categorias.

- **Overclocks Imperfeitos** - Consomem 4x mais energia para 2x mais velocidade (4/2). Este é o comportamento padrão da maioria dos multiblocos. Por exemplo, considere uma receita que normalmente leva 128 EU/t e 60s para rodar, totalizando 153.600 EU. Um overclock imperfeito muda isso para 512 EU/t e 30s para rodar, totalizando 307.200 EU. Observe que a energia total é dobrada, o que significa que a velocidade extra nem sempre vale o custo adicional de energia. Alternativamente, construa mais do mesmo multibloco no mesmo nível de tensão para obter o mesmo efeito pela metade da energia.

- **Overclocks Perfeitos** - Consomem 4x mais energia para 4x mais velocidade (4/4). A energia total permanece a mesma, então não há desvantagem em aumentar a tensão/amperagem fornecida. O único motivo para construir vários do mesmo multibloco com overclocks perfeitos é quando não há espaço suficiente para escotilhas de energia adicionais. Pouquíssimos multiblocos permitem overclocks perfeitos.

O overclocking só é possível até 1 tick, pois essa é a menor unidade de tempo no Minecraft, mas quase todos os multiblocos no GTNH são capazes de fazer subticking ou aumentar seu número de paralelos em uma quantidade correspondente para simular overclocks adicionais. A única exceção é a Linha de Montagem Avançada, que é limitada a 1 tick por fatia.

## Paralelos

Um paralelo é um múltiplo de uma receita que é executado simultaneamente com a original. Os paralelos aumentam a vazão e o consumo de energia de um multibloco sem aumentar a duração geral da receita. Dois paralelos, por exemplo, dobram o EU/t para processar o dobro da quantidade de entradas simultaneamente. O EU total permanece o mesmo, assim como nos overclocks perfeitos, o que significa que os paralelos são perfeitamente eficientes em termos de energia e muito poderosos. Observe que adicionar paralelos NÃO é o mesmo que aumentar o tamanho do lote -- o último serve apenas para economizar TPS e não aumenta a vazão do multibloco.

- **Tamanho do Lote (Batch Size)** - Mais receitas por iteração, mesmo EU/t, maior duração.
- **Paralelos** - Mais receitas por iteração, maior EU/t, mesma duração.

Os paralelos são calculados DEPOIS dos descontos de energia e ANTES dos overclocks. Considere uma receita que consome 2.000 EU/t durante 16 segundos no Volcanus, que oferece 8 paralelos e usa apenas 90% do EU/t normalmente exigido. O desconto de energia primeiro reduz a receita base para 1.800 EU/t durante 16 segundos. Se houver energia suficiente para o número máximo de paralelos, o multibloco consome 8 x 1.800 = 14.400 EU/t durante 16 segundos. Se ainda houver energia suficiente e bobinas altas o bastante para conceder um overclock perfeito, o multibloco consome 4 x 14.400 = 57.600 EU/t durante 4 segundos. Por fim, um overclock imperfeito aumenta o consumo de energia para 4 x 57.600 = 230.400 EU/t durante 2 segundos.

EU/t = Base EU/t x EU Usage x Parallels x 4^Overclocks


## Solução de Problemas

Se um multibloco não estiver funcionando, a primeira coisa a fazer é abrir o controlador para obter uma pista sobre o que está errado. A seguir estão algumas mensagens de erro comuns e o que elas podem significar. Se tudo mais falhar, releia a dica de ferramenta e os requisitos de construção na wiki antes de reconstruir todo o multibloco com o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" />.

### \*\* HAS PROBLEMS \*\*

- Precisa de Manutenção
  - Use ferramentas dentro da interface da Escotilha de Manutenção, **OU**
  - Clique com o botão direito com a Caixa de Ferramentas na Escotilha de Manutenção
    - Deve ter o conjunto completo de ferramentas
    - O Ferro de Solda deve estar carregado
    - Precisa de material de solda (consumível)
- Volcanus sem Pyrotheum - causa perda de itens (voiding) e problemas de manutenção
- Freezer Criogênico sem Cryotheum - causa perda de itens (voiding) e problemas de manutenção

### \*\* INCOMPLETE STRUCTURE \*\*

- Multibloco construído incorretamente
  - Peças faltando - segure Shift esquerdo sobre o controlador no NEI
  - Peças na posição errada
  - Excede os máximos ou não atinge os mínimos
  - Revestimentos errados - alguns blocos são visualmente semelhantes
  - Escotilha de Energia de nível insuficiente
  - Bobinas ou tipos de revestimento misturados
  - Controlador virado para o interior do multibloco
  - Algo dentro de um multibloco que deveria ser oco
- Estrutura não reconhecida
  - Não construído em um único chunk ou sem chunkload completo
  - Quebre e recoloque o Controlador

### Não Liga

- Sem energia
  - Linha de energia com interrupções / não conectada
  - Uma tampa está bloqueando a transmissão de energia em algum lugar
  - Transformadores não estão orientados corretamente
  - A entrada da Escotilha de Energia não está virada para a fonte de energia
  - Gerador(es) não estão ligados e conectados
  - Gerador(es) sem combustível
  - Buffer de Baterias sem baterias
  - Baterias não estão carregadas
  - Nível da bateria e do Buffer não coincidem
- Receita incorreta
  - Líquidos não estão na Escotilha de Entrada
  - Itens não estão no Barramento de Entrada
  - Circuito Programado não definido no Barramento de Entrada / Controlador
  - Ingredientes errados, verifique pelos metadados
  - Bobinas/Revestimentos/Escotilha de Energia de nível insuficiente para a receita
  - Bloqueado por itens de receita inutilizáveis nos barramentos/escotilhas
- Desativado
  - Atingido com Martelo de Borracha
  - Pressione o botão de ligar no controlador
- Sem Escotilha de Energia - adicione pelo menos uma Escotilha de Energia para aceitar energia
- Estrutura insuficiente - a configuração do multibloco não atende às necessidades da receita; gás/líquido precisa de uma saída em um local diferente

### Liga e depois Descarta (Voids) / Desliga

- Energia insuficiente
  - Geração de energia insuficiente - verifique a receita
  - Muita energia sendo usada por outras máquinas
  - Energia entregue insuficiente devido à perda nos cabos
  - Limitado em excesso por diodo ou transformador
  - Buffers de Baterias fornecem apenas 1A por bateria
  - A receita está fazendo overclock, consumindo mais energia do que o esperado
  - Nem todas as Escotilhas de Energia estão conectadas à energia
  - Escotilhas de Energia insuficientes para aceitar energia (máx. 2A cada)
- Escotilha de Silenciador bloqueada
  - O silenciador não está apontando para fora
  - O silenciador não tem um bloco de ar acima/na frente dele
  - Escotilhas de Silenciador Avançadas precisam de filtros de ar
- Consumíveis Ausentes
  - Item de turbina para Filtros de Ar e Turbinas
  - Cryotheum para Freezer Criogênico
  - Pyrotheum para Volcanus

### Saída Errada

- Circuito incorreto definido
- Separação de entrada não ativada em uma configuração com múltiplos barramentos
- Condições de Água/Lava não atendidas para o Quebrador de Rochas

### Descarta (Voids) Aleatoriamente / Funciona de Forma Intermitente

- Perda de energia - outra máquina está competindo por amperes ou a produção de energia é inconsistente
- Trabalho Concluído - não restam ingredientes para processar ou não há poluição nos chunks para o Filtro de Ar

### Precisa de Mais Energia

- Nível insuficiente da Escotilha de Energia
- Nível insuficiente do revestimento/casco para a receita

### Transbordou (Overflowed)

- Incompatibilidade de bobinas / revestimentos térmicos

### Espaço de Saída Insuficiente

- A saída não tem espaços suficientes para a receita
- A saída está cheia/ausente
- Faltando uma saída para produtos direcionais
  - O EBF precisa de uma escotilha no topo para gás e uma escotilha na parte inferior para fluidos

### Nenhuma Receita Válida Encontrada

- Nenhuma combinação de itens válidos / item errado
- Escotilha/barramento de entrada ausente