---
item_ids:
- gregtech:gt.blockmachines:31080
bindings:
- {type: "betterquesting", id: "0rUmaWIPQPaL93q-_pgKXw"}
navigation:
  title: Steam Separator
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:31080
  position: -501
---
# Steam Separator
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31080" tier={1} />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:31080" showIcon="left" /> é uma Centrifuge multibloco disponível na Era do Vapor (Steam age). Ele usa vapor para separar materiais em lotes e pode processar até oito cópias da mesma receita de uma vez. Ele pode purificar dusts de minério, obter Raw Rubber Dust a partir de Sticky Resin e coletar saídas de itens e fluidos de receitas de Centrifuge.

A máquina possui estruturas básicas de bronze e de alta pressão de aço que compartilham o mesmo controlador. Ela torna receitas elegíveis de Centrifuge disponíveis na Era do Vapor. Atualizar para a estrutura de alta pressão aumenta a vazão, mas não eleva o nível máximo da receita.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | Steam; a receita do controlador exige Cast Iron Plates, Bronze Gears, uma Tumbaga Frame Box e outros materiais |
| Dimensões | Base de 5×5, cinco blocos de altura; controlador no centro frontal da segunda camada |
| Energia | Exatamente uma Escotilha de Vapor (Steam Hatch); sem Escotilha de Energia (Energy Hatch) |
| Faixa de receitas | Receitas de Centrifuge em LV ou inferior, exigindo no máximo 32 EU/t |
| Entradas e saídas | Barramentos de Entrada a vapor (Steam Input Buses) aceitam itens, Barramentos de Saída a vapor (Steam Output Buses) enviam itens para fora e Escotilhas de Saída comuns (Output Hatches) enviam fluidos para fora; Escotilhas de Entrada comuns (Input Hatches) não são aceitas |
| Paralelos | Até oito cópias da mesma receita; a estrutura de alta pressão não aumenta esse limite |
| Duração do processamento | Aproximadamente 1,6× a duração exibida no NEI para a estrutura básica, ou 0,8× para a estrutura de alta pressão |
| Atualizações e overclocking | A estrutura de alta pressão dobra a velocidade e a taxa de consumo de vapor; sem overclocking de tensão |
| Manutenção e poluição | Sem manutenção, sem poluição e sem necessidade de Escotilha de Silenciador (Muffler Hatch) |

## Fabricação e Construção

As receitas atuais para o controlador, revestimento básico e Steam Hatch são exibidas abaixo. Clique nos itens da tabela para ver as receitas dos outros componentes.

<RecipesFor id="gregtech:gt.blockmachines:31080" />

<RecipesFor id="gregtech:gt.blockcasings:10" />

<RecipesFor id="gregtech:gt.blockmachines:31040" />

### Materiais da Estrutura

As quantidades a seguir pressupõem um Steam Hatch, um Input Bus, um Output Bus e uma Output Hatch, permitindo coletar tanto saídas de itens quanto de fluidos. A estrutura básica usa componentes de bronze, enquanto a estrutura de alta pressão usa seus equivalentes de aço. **Os revestimentos (casings), Gear Box Casings, Pipe Casings e Firebox Casings em uma mesma máquina devem ser todos do mesmo nível.**

| Componente | Estrutura básica | Estrutura de alta pressão | Quantidade e posição |
| --- | --- | --- | --- |
| Revestimento (Casing) | <ItemLink id="gregtech:gt.blockcasings:10" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:0" showIcon="left" /> | 65 na configuração descrita acima; podem ser substituídos pelas escotilhas ou barramentos abaixo, mas pelo menos 60 revestimentos reais devem permanecer |
| Gear Box Casing | <ItemLink id="gregtech:gt.blockcasings2:2" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:3" showIcon="left" /> | Oito: quatro ao redor do Firebox Casing central em cada uma das segunda e quarta camadas |
| Pipe Casing | <ItemLink id="gregtech:gt.blockcasings2:12" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:13" showIcon="left" /> | Quatro, ao redor do Firebox Casing central na terceira camada |
| Firebox Casing | <ItemLink id="gregtech:gt.blockcasings3:13" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings3:14" showIcon="left" /> | Três: um no centro de cada uma das segunda, terceira e quarta camadas |
| Controlador | <ItemLink id="gregtech:gt.blockmachines:31080" showIcon="left" /> | Mesmo controlador | Um, no centro frontal da segunda camada |
| Steam Hatch | <ItemLink id="gregtech:gt.blockmachines:31040" showIcon="left" /> | Mesma escotilha | Exatamente um, substituindo um revestimento |
| Input Bus | <ItemLink id="gregtech:gt.blockmachines:31046" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Output Bus | <ItemLink id="gregtech:gt.blockmachines:31047" showIcon="left" /> | Mesmo barramento | Instale conforme necessário para saídas de itens, substituindo um revestimento |
| Output Hatch | Por exemplo, <ItemLink id="gregtech:gt.blockmachines:60" showIcon="left" /> | Mesma escotilha | Instale conforme necessário para saídas de fluidos, substituindo um revestimento |

A estrutura tem 69 posições para revestimentos ou escotilhas. Instalar as quatro interfaces listadas acima deixa 65 revestimentos. Se processar apenas receitas com saídas de itens, omitir a Output Hatch exige 66 revestimentos em vez disso. Adicionar barramentos ou Output Hatches reduz a contagem de revestimentos de acordo, mas pelo menos 60 revestimentos reais devem permanecer. Escotilhas e barramentos não podem substituir Gear Box Casings, Pipe Casings ou Firebox Casings.

Conte as camadas de baixo para cima a partir da base. O layout dos revestimentos difere entre as camadas, portanto siga a estrutura interativa ou o holograma; posições vazias não precisam ser preenchidas. Instale pelo menos um Steam Output Bus ou uma Output Hatch comum. Se uma receita produzir tanto itens quanto fluidos, instale ambos os tipos de interface de saída.

Os Firebox Casings são blocos estruturais. Eles não precisam de combustível nem de um fornecimento separado de água. O vapor para a máquina é produzido por uma caldeira externa e fornecido através do Steam Hatch.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O canal mestre tier 1 seleciona a estrutura básica, e o tier 2 seleciona a estrutura de alta pressão. Após a construção assistida, instale as escotilhas e verifique a estrutura.

## Usos da Máquina

O Steam Separator usa o mapa de receitas de Centrifuge. Ao verificar o NEI, primeiro confirme se a receita pertence à **Centrifuge** e, em seguida, verifique seu nível, forma de entrada, configuração do Circuito Programado (Programmed Circuit) e todas as saídas.

| Uso | Receitas comuns e considerações |
| --- | --- |
| Purificação de dusts de minério | Transforma Impure Dust, Purified Dust e outros intermediários elegíveis em dust comum e subprodutos correspondentes; verifique o NEI para as quantidades e formas de saída de cada mineral |
| Processamento de Sticky Resin | Produz Raw Rubber Dust, uma chance de Plantball e Glue; tanto as saídas de itens quanto as de fluidos devem ser tratadas |
| Centrifugação de troncos (logs) | Receitas elegíveis de troncos produzem Methane, enquanto Rubber Wood também possui saídas de itens baseadas em chance; verifique a configuração do Circuito Programado exigida pelo NEI |
| Separação de minerais e materiais | Processa Netherrack Dust, Endstone Dust e outras receitas elegíveis de Centrifuge, com múltiplas saídas de itens ou fluidos para coletar |
| Receitas com células (cells) | Processa apenas receitas de Centrifuge com itens como entrada; algumas receitas também exigem Empty Cells extras, portanto uma célula cheia sozinha pode não fornecer todas as entradas necessárias |

### Sticky Resin e Borracha

A receita atual de Sticky Resin consome **uma Sticky Resin** e produz **três Raw Rubber Dust e 100 L de Glue**, com **10% de chance de um Plantball**.

Envie Sticky Resin para o Steam Input Bus, colete Raw Rubber Dust e Plantballs através de um Steam Output Bus e colete Glue através de uma Output Hatch comum. Glue é uma saída da receita. **Não instale uma Input Hatch para recebê-la.**

Em oito paralelos, um ciclo consome oito Sticky Resin e produz 24 Raw Rubber Dust e 800 L de Glue. Plantballs continuam sendo saídas baseadas em chance; não há garantia de que um ciclo produza oito. Antes da operação contínua, deixe espaço para ambos os tipos de itens e use canos de fluidos para continuar extraindo Glue.

### Limite de Entrada de Fluidos

Esta máquina suporta **saídas** de fluidos, mas não aceita Fluid Input Hatches comuns. Receitas que exigem entradas de fluidos no NEI não podem ser habilitadas adicionando uma Input Hatch comum, mesmo que sejam de nível LV ou inferior. O Steam Hatch fornece energia e não pode servir como entrada para fluidos de receita, como Air ou ácidos.

Por exemplo, uma receita de Centrifuge que recebe diretamente o fluido Air no NEI exige uma Centrifuge que aceite entradas de fluidos. Células cheias só podem ser enviadas para um Steam Input Bus quando a receita correspondente as listar explicitamente como **entradas de itens**.

> [!NOTE]
> A máquina está disponível na Era do Vapor, mas aceita apenas receitas até LV. Atualizar para a estrutura de alta pressão de aço não habilita receitas de nível MV ou superior e não remove o limite de entrada de fluidos.

### Primeira Inicialização

1. Verifique a estrutura e confirme que o Steam Hatch, o Steam Input Bus e as interfaces de saída exigidas estão instalados.
2. Conecte o cano de vapor ao Steam Hatch e confirme que o vapor realmente entra nele.
3. Verifique o nível da receita, todas as entradas e a configuração do Circuito Programado no NEI, incluindo se uma entrada de fluido é exigida.
4. Deixe espaço para todas as saídas de itens e fluidos, comece com uma pequena quantidade de material e observe as saídas e o buffer de vapor.
5. Aumente as quantidades de entrada e os paralelos após confirmar um fornecimento contínuo de vapor e a coleta das saídas.

## Fornecimento de Vapor e Vazão

O Steam Separator pode processar até oito cópias de **uma mesma receita** de uma vez. Isso não significa que ele possa processar oito itens diferentes em um ciclo. Os paralelos reais também dependem das quantidades de entrada, do espaço de saída e do limite de paralelos definido na interface (GUI).

A estrutura básica leva aproximadamente 1,6× a duração da receita exibida no NEI, enquanto a estrutura de alta pressão leva aproximadamente 0,8×. Por exemplo, a receita de Sticky Resin exibida como 15 segundos leva cerca de 24 segundos na estrutura básica ou 12 segundos na estrutura de alta pressão. Os paralelos aumentam o número de receitas processadas em um ciclo sem dividir a duração do ciclo pela contagem de paralelos.

| Propriedade | Estrutura básica | Estrutura de alta pressão |
| --- | --- | --- |
| Níveis de receita aceitos | LV e inferiores | LV e inferiores |
| Máximo de paralelos | 8 | 8 |
| Duração do processamento em relação ao NEI | Aproximadamente 1,6× | Aproximadamente 0,8× |
| Taxa de consumo de vapor para a mesma receita e contagem de paralelos | 1× | 2× |
| Consumo total de vapor por receita | Base | Aproximadamente o mesmo da estrutura básica |

A atualização para alta pressão aumenta a velocidade e a taxa de consumo de vapor em conjunto. Ela melhora principalmente a vazão, com aproximadamente o mesmo custo total de vapor por item que a estrutura básica. A duração real e o consumo de vapor também são afetados pelo arredondamento de ticks e números inteiros.

O Steam Hatch armazena em buffer 64.000 L de vapor, mas isso cobre apenas faltas temporárias e não substitui a produção contínua das caldeiras. Dimensione as caldeiras e os canos para a **taxa de consumo de vapor durante o processamento**. A entrada de itens, a saída de itens e a saída de fluidos também devem acompanhar ao aumentar os paralelos.

Use o Waila para verificar a taxa de consumo de vapor em operação e observe se o buffer continua caindo durante o processamento contínuo. Se um valor for exibido em L/t, multiplique por 20 para obter L/s a 20 TPS normais. Use unidades compatíveis ao comparar a vazão dos canos. Se o fornecimento de vapor for insuficiente, reduza o limite de paralelos na interface (GUI) e depois aumente a produção das caldeiras ou melhore a tubulação.

> [!WARNING]
> Ficar sem vapor durante o processamento aborta a operação atual, e os materiais já consumidos não são devolvidos. Verifique a produção de vapor e a vazão dos canos antes de atualizar para alta pressão ou aumentar o limite de paralelos.

## Atualizando para Alta Pressão

<GameScene interactive={true} wrap="square" align="right" width="320" height="280">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31080" tier={2} />
</GameScene>

A estrutura de alta pressão mantém as mesmas dimensões, posições de escotilha e controlador. Substitua **todos** os Bronze Plated Bricks, Bronze Gear Box Casings, Bronze Pipe Casings e Bronze Firebox Casings pelos Solid Steel Machine Casings, Steel Gear Box Casings, Steel Pipe Casings e Steel Firebox Casings listados na tabela.

Interrompa o processamento e a entrada de materiais antes de atualizar. Após substituir os componentes, verifique a estrutura novamente e confirme se a máquina exibe o nível de alta pressão antes de restaurar o vapor e a produção.

Alta pressão é o nível estrutural da máquina. Ela ainda usa vapor comum, e o Steam Hatch, os barramentos a vapor e as Output Hatches existentes podem ser reutilizados. A atualização dobra a velocidade e a taxa de consumo de vapor, mas o máximo continua sendo oito paralelos.

## Automação e Roteamento de Saídas

Os Steam Input e Output Buses possuem quatro slots de itens cada. Eles não puxam automaticamente de baús adjacentes nem empurram produtos para eles; colocar um baú ao lado de um barramento não é suficiente para automação.

- **Entrada:** Use funis (hoppers), canos de itens do GT, esteiras (conveyors) ou conduítes de itens para enviar itens para a face frontal do Input Bus. Forneça também as Empty Cells e a configuração do Circuito Programado exigidas pela receita.
- **Saída de itens:** Extraia ativamente da face frontal do Output Bus com canos, conduítes ou esteiras e então roteie os produtos para o armazenamento principal, armazenamento de subprodutos ou próxima máquina.
- **Saída de fluidos:** Extraia Glue, Methane e outros produtos das Output Hatches comuns. Configure o armazenamento e os filtros para cada tipo de fluido e forneça Output Hatches suficientes para receitas com múltiplas saídas de fluidos.
- **Vapor:** Conecte uma linha separada de fornecimento de vapor ao Steam Hatch, mantendo as linhas de fluidos produzidos afastadas dele.
- **Roteamento de minérios:** Defina filtros para dust comum, Impure Dust, Purified Dust e pequenos subprodutos para que itens já centrifugados não preencham o buffer de entrada novamente.

Receitas de Centrifuge frequentemente produzem vários itens diferentes ao mesmo tempo. Um único Output Bus com quatro slots pode não comportar todas as saídas. Output Buses adicionais ampliam o espaço de saída de itens, mas não aumentam o limite de paralelos. Mantenha pelo menos 60 revestimentos reais ao adicionar escotilhas ou barramentos e não instale um segundo Steam Hatch.

> [!WARNING]
> Para coletar todos os subprodutos, defina o modo de descarte (voiding mode) na interface (GUI) como "Do Not Void" e forneça espaço para cada saída de item e fluido. Se o descarte de fluidos estiver ativado, Glue e outros produtos podem ser descartados quando uma Output Hatch estiver ausente ou bloqueada.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | A base tem 5×5 e a altura é de cinco blocos? O controlador está no centro frontal da segunda camada? Os Gear Box Casings, Pipe Casings e Firebox Casings estão posicionados como no holograma? |
| Incompatibilidade de nível da estrutura | Os revestimentos, Gear Box Casings, Pipe Casings e Firebox Casings são todos do mesmo nível? Apenas alguns componentes de bronze foram substituídos? |
| Steam Hatch ou Input Bus ausente | Há exatamente um Steam Hatch e pelo menos um Steam Input Bus? Barramentos de itens de máquinas elétricas comuns foram usados por engano? |
| Interface de saída ausente | Há pelo menos um Steam Output Bus ou uma Output Hatch comum instalados? Ambos os tipos de interface exigidos estão instalados para as saídas da receita? |
| A estrutura falha após adicionar escotilhas | Restam pelo menos 60 revestimentos reais? Algum Gear Box Casing, Pipe Casing ou Firebox Casing foi substituído por escotilhas? |
| Entradas presentes, mas nenhuma receita encontrada | O item tem uma receita de Centrifuge? Uma receita de Thermal Centrifuge foi verificada por engano? As quantidades de entrada, Empty Cells e configuração de circuito estão corretas? |
| Receita LV com entradas de fluidos não processa | Esta máquina não aceita Input Hatches comuns. Use uma Centrifuge que aceite a forma de entrada exigida. |
| Nível de receita alto demais | A receita exibida no NEI ultrapassa LV? A estrutura de alta pressão também não consegue processar receitas de nível MV ou superior. |
| Saídas de itens aparecem, mas Glue ou outros fluidos estão faltando | Há uma Output Hatch comum instalada? Ela está travada no fluido errado? O descarte de fluidos (fluid voiding) está ativado? Os canos já extraíram o produto? |
| Sem Plantballs ou outros subprodutos baseados em chance | A saída depende de chance? Não obter nenhum em um pequeno número de receitas pode ser normal; verifique também o espaço de saída e as configurações de descarte. |
| Espaço de saída insuficiente | Há espaço para todas as saídas de itens e fluidos? Um único Output Bus de quatro slots é insuficiente? As Output Hatches estão bloqueadas ou travadas no fluido errado? |
| A máquina para apesar de haver vapor na escotilha | O fornecimento contínuo acompanha? Os canos estão restritos ou dividindo vapor com outras máquinas? A contagem atual de paralelos e o nível de alta pressão excedem a capacidade da caldeira? |
| Baú ao lado de um barramento não transfere itens | Barramentos a vapor não puxam nem empurram itens automaticamente. Verifique o equipamento de transferência ativo, a face de conexão, a direção e os filtros. |

Para verificações gerais de estrutura e uso de ferramentas, veja [Máquinas Multibloco](./multiblocks_index.md).

## Páginas Relacionadas

- [Wiki do GTNH: Steam Separator](https://wiki.gtnewhorizons.com/wiki/Steam_Separator)