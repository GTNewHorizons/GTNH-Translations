---
navigation:
  title: "Máquinas de Bloco Único"
  icon: gregtech:gt.blockmachines:106
  parent: /index.md
  position: 10
---

# Máquinas de Bloco Único

Máquinas de bloco único consistem em apenas um bloco. Seus usos são restritos, e elas são sempre mais lentas ou menos eficientes do que a [máquina multibloco](../multiblocks/multiblocks_index.md) equivalente, caso exista uma. Elas não podem ser melhoradas, exceto pelas máquinas a vapor de alta pressão, portanto substituí-las sempre significa fabricar uma nova máquina. Mesmo assim, elas são essenciais para a progressão inicial, e algumas permanecem úteis durante todo o jogo. Entre EV e IV, assim que a maioria das [máquinas multibloco](../multiblocks/multiblocks_index.md) fica disponível, os jogadores gradualmente deixam de usar blocos únicos.

# Orientação da Máquina

Toda máquina de bloco único, seja a vapor ou elétrica, possui duas faces especiais e quatro faces comuns. Você pode alterar sua orientação com <ItemLink id="gregtech:gt.metatool.01:16" showIcon="left" />, usando as regras de grade 3x3 da chave inglesa do GregTech.

- **Face frontal**: a face mais distinta visualmente, e ela só pode apontar na horizontal. Ela não pode receber nem enviar itens, fluidos, vapor ou energia de forma alguma.
  - Segure uma chave inglesa e pressione <kbd>Shift</kbd> + <kbd>Clique direito</kbd> em uma face lateral para alterar a direção da face frontal.
- **Face de saída**: a face com uma pequena porta de moldura branca sobre fundo preto.
  - Para máquinas a vapor, esta é a saída de exaustão que libera a pressão do vapor gasto.
  - Para máquinas elétricas, esta é a face de saída de itens usada para ejetar produtos.
  - Segure uma chave inglesa e pressione <kbd>Clique direito</kbd> em uma face lateral para alterar a face de saída.
- **Todas as outras faces**: as quatro faces restantes são equivalentes e podem receber ou enviar itens, fluidos, vapor ou energia.

# Máquinas a Vapor

Máquinas a vapor de bloco único funcionam a vapor e são muito usadas durante a era do vapor. O vapor é produzido por caldeiras. Cada versão padrão tem uma versão correspondente de alta pressão feita com aço.

Máquinas a vapor não explodem, são resistentes à chuva e à neve e podem ser colocadas ao ar livre com segurança.

## Categorias

Existem apenas seis máquinas a vapor de bloco único, cada uma com uma versão padrão e uma de alta pressão:

| Função | Padrão | Alta Pressão |
|--------|--------|--------------|
| Fornalha | <ItemLink id="gregtech:gt.blockmachines:103" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:104" showIcon="left" /> |
| Fundidor de Ligas | <ItemLink id="gregtech:gt.blockmachines:118" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:119" showIcon="left" /> |
| Compressor | <ItemLink id="gregtech:gt.blockmachines:115" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:116" showIcon="left" /> |
| Macerador | <ItemLink id="gregtech:gt.blockmachines:106" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:107" showIcon="left" /> |
| Extrator | <ItemLink id="gregtech:gt.blockmachines:109" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:110" showIcon="left" /> |
| Martelo de Forja | <ItemLink id="gregtech:gt.blockmachines:112" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmachines:113" showIcon="left" /> |

## Interface Gráfica do Usuário

- **Medidor de vapor**: canto superior esquerdo, mostrando o buffer interno de vapor. Todas as máquinas a vapor têm um buffer interno de 16.000 L.
- **Slots de armazenamento**: os dois slots inferiores, sem comportamento especial.
- **Botão de silenciar**: canto superior direito. Você também pode alterná-lo clicando com o <kbd>Botão direito</kbd> na máquina com <ItemLink id="gregtech:gt.metatool.01:12" showIcon="left" />.

Máquinas a vapor não suportam saída automática.

## Energia

A máquina aceita vapor pelas quatro faces que não são nem a face frontal nem a face de exaustão, enchendo seu buffer interno. Ela executa receitas de nível LV na proporção de 4 L de vapor = 1 EU, o que equivale a 50% de eficiência. Máquinas de bronze levam o dobro da duração normal de uma receita LV.

| Tipo de Máquina | Custo de Vapor (L/t) | Duração |
|-----------------|----------------------|---------|
| Máquina a vapor | 2x | 2x |
| Máquina a vapor de alta pressão | 4x | 1x |

A versão de alta pressão consome vapor no dobro da taxa e reduz pela metade a duração da receita, realizando efetivamente um [overclock](../tierskipping-overcloking-parallels/overclocking.md) 2/2 sem perdas.

Você pode pausar ou retomar a máquina clicando com o <kbd>Botão direito</kbd> nela com <ItemLink id="gregtech:gt.metatool.01:14" showIcon="left" />.

## Transporte de Itens e Exaustão

As quatro faces diferentes da face frontal e da face de exaustão podem receber ou enviar itens. Máquinas a vapor não conseguem ejetar itens por conta própria, então você precisa de funis ou outro sistema de transporte para extrair os produtos.

A saída de exaustão é a face de saída de uma máquina a vapor. Após cada receita ser concluída, a máquina precisa liberar sua exaustão por essa face. Se a saída estiver bloqueada, a máquina não consegue finalizar a receita. Ficar ao lado da saída de exaustão quando uma receita é concluída causa 3,5 corações de dano ao jogador.

## Falhas

- Saída de exaustão bloqueada -> um ícone de falha aparece, e a máquina não continua até que a exaustão seja liberada.
- Buffer de vapor vazio -> um ícone de falha aparece. Se o buffer de vapor encher novamente logo em seguida, a máquina tenta a receita de novo. Se o seu fornecimento de vapor for fundamentalmente insuficiente, a máquina pode falhar repetidamente, perder todo o progresso e desperdiçar vapor.

# Máquinas Elétricas

> [!WARNING]
> Máquinas elétricas de bloco único podem explodir. Leia a seção de [explosões](#explosions) com atenção.

Máquinas elétricas de bloco único são as primeiras máquinas obrigatórias em LV. Elas têm usos específicos, níveis de tensão fixos e precisam ser totalmente substituídas ao serem melhoradas.

## Interface Gráfica do Usuário

A interface das máquinas elétricas é mais complexa do que a das máquinas a vapor:

- **Slots de entrada/saída de itens**: os slots claros à esquerda e à direita da barra de progresso.
- **Slots de entrada/saída de fluidos**: os slots escuros abaixo dos slots de itens. Você pode interagir diretamente com eles segurando recipientes: <kbd>Clique esquerdo</kbd> enche ou esvazia todos os recipientes de fluido correspondentes, enquanto <kbd>Clique direito</kbd> processa apenas um recipiente.
- **Slot de energia**: aceita ferramentas ou baterias da mesma tensão. Quando o buffer interno está cheio o suficiente, ele as carrega; quando o buffer está baixo, pode puxar energia delas. Também pode ser usado como um slot de armazenamento normal.
- **Slot de dados**: aparece apenas em máquinas especiais, como scanners, impressoras e copiadoras.
- **Slot de circuito integrado**: canto inferior direito. Role a <kbd>roda do mouse</kbd> ou clique para aumentar ou diminuir o número do circuito; <kbd>Shift</kbd> + <kbd>Clique esquerdo</kbd> abre a interface de seleção; <kbd>Shift</kbd> + <kbd>Clique direito</kbd> o limpa.
- **Botões de saída automática**: os dois botões no canto inferior esquerdo. Uma vez ativados, a máquina pode ejetar itens ou fluidos. Máquinas a vapor não possuem esse recurso.
- **Botão de silenciar**: canto superior direito. Você também pode alterná-lo clicando com o <kbd>Botão direito</kbd> na máquina com <ItemLink id="gregtech:gt.metatool.01:12" showIcon="left" />.

## Energia

Máquinas elétricas funcionam com EU. Elas têm um pequeno buffer interno de EU igual a 64 vezes a tensão da máquina em EU, o que equivale à quantidade consumida por 1A na tensão padrão durante 3,2 segundos. Por exemplo, uma máquina LV armazena 2.048 EU, enquanto uma máquina HV armazena 32.768 EU.

As máquinas solicitam continuamente pacotes de energia da rede elétrica local para encher seu buffer. Sua corrente máxima de entrada é:

$$\text{Corrente Máxima de Entrada} = \left\lfloor\frac{\text{Potência Nominal da Receita} \times 2}{\text{Tensão de Operação da Máquina}}\right\rfloor + 1 \text{ A}$$

- Maioria das máquinas de bloco único: máximo de 2A.
- Thermal Centrifuge: máximo de 4A.
- Arc Furnace: máximo de 6A.

Você pode pausar ou retomar a máquina clicando com o <kbd>Botão direito</kbd> nela com <ItemLink id="gregtech:gt.metatool.01:14" showIcon="left" />.

## Overclock

Máquinas elétricas de bloco único usam overclocks imperfeitos 4/2: cada overclock multiplica o consumo de potência por 4 e reduz o tempo da receita pela metade, fazendo com que a energia total dobre. O Mass Fabricator de bloco único é a única exceção, usando overclocks 2/2 sem perdas.

Veja **[Overclock](../tierskipping-overcloking-parallels/overclocking.md)** para o sistema completo.

## Logística

Todas as cinco faces diferentes da face frontal podem enviar saída. As quatro faces que não são nem a face frontal nem a face de saída podem receber entrada.

- **Saída automática**: ative o botão de saída automática na interface, e a face de saída poderá ejetar itens ou fluidos.
- **Permitir entrada pela face de saída**: segure <ItemLink id="gregtech:gt.metatool.01:22" showIcon="left" /> e pressione <kbd>Clique direito</kbd> na face frontal ou na face de saída para alternar.
- **Filtragem de entrada**: segure uma chave de fenda e pressione <kbd>Shift</kbd> + <kbd>Clique direito</kbd> na face frontal ou na face de saída para ativar. Quando ativada, os itens de entrada são filtrados pelo mapa de receitas.
- **Empilhamento de entrada**: segure <ItemLink id="Forestry:solderingIron" showIcon="left" /> e pressione <kbd>Shift</kbd> + <kbd>Clique direito</kbd> na face frontal para ativar, permitindo múltiplos tipos de itens no mesmo slot.

## Falhas

Quando o buffer interno de EU seca, a máquina falha. O progresso da receita é perdido, mas o estado dos insumos é preservado. Se o buffer encher novamente logo em seguida, a máquina tenta a receita de novo. Se o próprio fornecimento de energia for insuficiente, a máquina pode falhar repetidamente, perder progresso e desperdiçar EU.

## Explosões

Máquinas elétricas de bloco único podem explodir nas seguintes situações:

- **Sobretensão**: se receberem um pacote de energia acima de sua própria tensão, explodem imediatamente. Por exemplo, alimentar uma máquina LV com pacotes MV.
- **Fogo**: se a máquina armazenar EU maior que 20% da capacidade, ela verifica uma vez por tick com chance de 1/1000. Se qualquer lado estiver pegando fogo, a máquina explode.
- **Chuva ou neve**: se a máquina armazenar EU, ela também verifica uma vez por tick com chance de 1/1000. Durante chuva, tem chance de 1/10 de explodir imediatamente e 9/10 de pegar fogo; durante tempestades, tem chance de 1/3 de explodir imediatamente.
- Uma explosão libera todo o EU armazenado para cada fio conectado ou máquina adjacente como energia de nível IV, o que pode causar explosões em cadeia ou sobrecarregar fios próximos.
- Válvulas energizadas em [máquinas multibloco](../multiblocks/multiblocks_index.md) também podem pegar fogo ou explodir pelos mesmos motivos.