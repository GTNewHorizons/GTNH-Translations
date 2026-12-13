---
navigation:
  title: "Máquinas de Bloco Único"
  icon: gregtech:gt.blockmachines:106
  parent: /index.md
  position: 10
---

# Máquinas de Bloco Único

Máquinas de bloco único consistem em apenas um bloco. Seus usos são limitados e elas são sempre mais lentas ou menos eficientes do que a [máquina multibloco](../multiblocks/multiblocks_index.md) equivalente, caso exista uma. Elas não podem ser aprimoradas, exceto pelas máquinas a vapor de alta pressão, portanto substituí-las sempre significa fabricar uma nova máquina. Mesmo assim, elas são essenciais para a progressão inicial e algumas continuam úteis durante todo o jogo. Entre EV e IV, quando a maioria das [máquinas multibloco](../multiblocks/multiblocks_index.md) se torna disponível, os jogadores gradualmente deixam de usar blocos únicos.

# Orientação da Máquina

Toda máquina de bloco único, seja a vapor ou elétrica, possui duas faces especiais e quatro faces comuns. Você pode alterar sua orientação com <ItemLink id="gregtech:gt.metatool.01:16" showIcon="left" />, usando as regras de grade 3x3 da chave inglesa do GregTech.

- **Face frontal**: a face mais distinta visualmente, e só pode apontar na horizontal. Ela não pode receber nem liberar itens, fluidos, vapor ou energia de forma alguma.
  - Segure uma chave inglesa e pressione <kbd>Shift</kbd> + <kbd>Clique direito</kbd> em uma face lateral para alterar a direção da face frontal.
- **Face de saída**: a face com uma pequena porta de borda branca sobre fundo preto.
  - Para máquinas a vapor, esta é a saída de exaustão que libera a pressão do vapor gasto.
  - Para máquinas elétricas, esta é a face de saída de itens usada para ejetar produtos.
  - Segure uma chave inglesa e pressione <kbd>Clique direito</kbd> em uma face lateral para alterar a face de saída.
- **Todas as outras faces**: as quatro faces restantes são equivalentes e podem receber ou liberar itens, fluidos, vapor ou energia.

# Máquinas a Vapor

Máquinas a vapor de bloco único funcionam com vapor e são muito usadas durante a era do vapor. O vapor é produzido por caldeiras. Toda versão padrão possui uma versão correspondente de alta pressão feita de aço.

Máquinas a vapor não explodem, são resistentes à chuva e à neve e podem ser colocadas ao ar livre com segurança.

## Categorias

Existem apenas seis máquinas a vapor de bloco único, cada uma com uma versão padrão e uma de alta pressão:

| Função | Padrão | Alta Pressão |
|----------|----------|---------------|
| Fornalha | <ItemLink id="gregtech:gt.blockmachines:103" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:104" showIcon="left" /> |
| Fundidor de Ligas | <ItemLink id="gregtech:gt.blockmachines:118" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:119" showIcon="left" /> |
| Compressor | <ItemLink id="gregtech:gt.blockmachines:115" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:116" showIcon="left" /> |
| Macerador | <ItemLink id="gregtech:gt.blockmachines:106" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:107" showIcon="left" /> |
| Extrator | <ItemLink id="gregtech:gt.blockmachines:109" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:110" showIcon="left" /> |
| Martelo de Forja | <ItemLink id="gregtech:gt.blockmachines:112" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:113" showIcon="left" /> |

## Interface Gráfica (GUI)

- **Medidor de vapor**: no canto superior esquerdo, mostrando o reservatório interno de vapor. Todas as máquinas a vapor têm um reservatório interno de 16.000 L.
- **Slots de armazenamento**: os dois slots inferiores, sem comportamento especial.
- **Botão de silenciar**: no canto superior direito. Você também pode alterná-lo clicando com o <kbd>Botão direito</kbd> na máquina com <ItemLink id="gregtech:gt.metatool.01:12" showIcon="left" />.

Máquinas a vapor não suportam saída automática.

## Energia

A máquina aceita vapor pelas quatro faces que não são nem a face frontal nem a face de exaustão, enchendo seu reservatório interno. Ela executa receitas de nível LV na proporção de 4 L de vapor = 1 EU, o que representa 50% de eficiência. Máquinas de bronze levam o dobro da duração normal de uma receita LV.

| Tipo de Máquina | Custo de Vapor (L/t) | Duração |
|--------------|------------|----------|
| Máquina a vapor | 2x | 2x |
| Máquina a vapor de alta pressão | 4x | 1x |

A versão de alta pressão consome vapor com o dobro da taxa e reduz a duração da receita pela metade, realizando efetivamente um [overclock](../tierskipping-overcloking-parallels/overclocking.md) 2/2 sem perdas.

Você pode pausar ou retomar a máquina clicando com o <kbd>Botão direito</kbd> nela com <ItemLink id="gregtech:gt.metatool.01:14" showIcon="left" />.

## Transporte de Itens e Exaustão

As quatro faces diferentes da frontal e da de exaustão podem receber ou liberar itens. Máquinas a vapor não conseguem ejetar itens sozinhas, então você precisa de funis ou outro sistema de transporte para extrair os produtos.

A saída de exaustão é a face de saída de uma máquina a vapor. Após cada receita concluída, a máquina precisa liberar o vapor gasto por essa face. Se a saída estiver bloqueada, a máquina não consegue concluir a receita. Ficar próximo à saída quando uma receita termina causa 3,5 corações de dano ao jogador.

## Falhas

- Saída de exaustão bloqueada -> um ícone de falha aparece, e a máquina não continua até que o vapor seja liberado.
- Reservatório de vapor vazio -> um ícone de falha aparece. Se o reservatório encher novamente logo em seguida, a máquina tenta refazer a receita. Se o seu suprimento de vapor for fundamentalmente insuficiente, a máquina pode falhar repetidamente, perder todo o progresso e desperdiçar vapor.

# Máquinas Elétricas

> [!WARNING]
> Máquinas elétricas de bloco único podem explodir. Leia a seção de [explosões](#explosões) com atenção.

Máquinas elétricas de bloco único são as primeiras máquinas obrigatórias em LV. Elas têm usos específicos, níveis de voltagem fixos e precisam ser totalmente substituídas ao serem aprimoradas.

## Interface Gráfica (GUI)

A interface de uma máquina elétrica é mais complexa que a de uma máquina a vapor:

- **Slots de entrada/saída de itens**: os slots claros à esquerda e à direita da barra de progresso.
- **Slots de entrada/saída de fluidos**: os slots escuros abaixo dos slots de itens. Você pode interagir com eles diretamente segurando recipientes: <kbd>Clique esquerdo</kbd> enche ou esvazia todos os recipientes de fluido compatíveis, enquanto <kbd>Clique direito</kbd> processa apenas um recipiente.
- **Slot de energia**: aceita ferramentas ou baterias da mesma voltagem. Quando o reservatório interno está cheio o suficiente, ele as carrega; quando o reservatório está baixo, pode puxar energia delas. Também pode ser usado como um slot de armazenamento normal.
- **Slot de dados**: aparece apenas em máquinas especiais como scanners, impressoras e copiadoras.
- **Slot de circuito integrado**: no canto inferior direito. Role a <kbd>roda do mouse</kbd> ou clique para aumentar ou diminuir o número do circuito; <kbd>Shift</kbd> + <kbd>Clique esquerdo</kbd> abre a interface de seleção; <kbd>Shift</kbd> + <kbd>Clique direito</kbd> limpa o slot.
- **Botões de saída automática**: os dois botões no canto inferior esquerdo. Quando ativados, a máquina pode ejetar itens ou fluidos. Máquinas a vapor não têm esse recurso.
- **Botão de silenciar**: no canto superior direito. Você também pode alterná-lo clicando com o <kbd>Botão direito</kbd> na máquina com <ItemLink id="gregtech:gt.metatool.01:12" showIcon="left" />.

## Energia

Máquinas elétricas funcionam com EU. Elas possuem um pequeno reservatório interno de EU igual a 64 vezes a voltagem da máquina em EU, que equivale à quantidade consumida por 1A na voltagem padrão durante 3,2 segundos. Por exemplo, uma máquina LV armazena 2.048 EU, enquanto uma máquina HV armazena 32.768 EU.

As máquinas solicitam continuamente pacotes de energia da rede elétrica local para preencher seu reservatório. Sua corrente máxima de entrada é:

$$\text{Corrente Máxima de Entrada} = \left\lfloor\frac{\text{Potência Nominal da Receita} \times 2}{\text{Voltagem de Operação da Máquina}}\right\rfloor + 1 \text{ A}$$

- Maioria das máquinas de bloco único: máximo de 2A.
- Centrífuga Térmica: máximo de 4A.
- Forno a Arco: máximo de 6A.

Você pode pausar ou retomar a máquina clicando com o <kbd>Botão direito</kbd> nela com <ItemLink id="gregtech:gt.metatool.01:14" showIcon="left" />.

## Overclocking

Máquinas elétricas de bloco único usam overclocks imperfeitos 4/2: cada overclock multiplica o consumo de energia por 4 e reduz o tempo da receita pela metade, dobrando a energia total gasta. O Fabricador de Massa de bloco único é a única exceção, usando overclocks 2/2 sem perdas.

Consulte **[Overclocking](../tierskipping-overcloking-parallels/overclocking.md)** para o sistema completo.

## Logística

Todas as cinco faces diferentes da face frontal podem liberar saídas. As quatro faces que não são nem a frontal nem a de saída podem receber entradas.

- **Saída automática**: ative o botão de saída automática na interface para que a face de saída possa ejetar itens ou fluidos.
- **Permitir entrada pela face de saída**: segure <ItemLink id="gregtech:gt.metatool.01:22" showIcon="left" /> e pressione <kbd>Clique direito</kbd> na face frontal ou na face de saída para alternar.
- **Filtragem de entrada**: segure uma chave de fenda e pressione <kbd>Shift</kbd> + <kbd>Clique direito</kbd> na face frontal ou na face de saída para ativar. Quando ativada, os itens de entrada são filtrados pelo mapa de receitas.
- **Empilhamento de entrada**: segure <ItemLink id="Forestry:solderingIron" showIcon="left" /> e pressione <kbd>Shift</kbd> + <kbd>Clique direito</kbd> na face frontal para ativar, permitindo vários tipos de itens no mesmo slot.

## Falhas

Quando o reservatório interno de EU seca, a máquina falha. O progresso da receita é perdido, mas o estado da entrada é preservado. Se o reservatório encher novamente logo em seguida, a máquina tenta refazer a receita. Se o fornecimento de energia em si for insuficiente, a máquina pode falhar repetidamente, perder progresso e desperdiçar EU.

## Explosões

Máquinas elétricas de bloco único podem explodir nas seguintes situações:

- **Sobretensão**: se receberem um pacote de energia acima de sua própria voltagem, explodem imediatamente. Por exemplo, enviar pacotes MV para uma máquina LV.
- **Fogo**: se a máquina armazenar EU acima de 20% da capacidade, ela faz uma verificação a cada tick com chance de 1/1000. Se qualquer lado estiver pegando fogo, a máquina explode.
- **Chuva ou neve**: se a máquina armazenar EU, ela também faz uma verificação a cada tick com chance de 1/1000. Durante a chuva, tem 1/10 de chance de explodir imediatamente e 9/10 de chance de pegar fogo; durante tempestades, tem 1/3 de chance de explodir imediatamente.
- Uma explosão libera todo o EU armazenado para cada fio conectado ou máquina adjacente como energia de nível IV, o que pode causar explosões em cadeia ou sobrecarregar fios próximos.
- Válvulas energizadas em [máquinas multibloco](../multiblocks/multiblocks_index.md) também podem pegar fogo ou explodir pelos mesmos motivos.