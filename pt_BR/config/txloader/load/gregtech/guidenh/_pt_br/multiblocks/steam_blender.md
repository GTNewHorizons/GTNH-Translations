---
item_ids:
- gregtech:gt.blockmachines:31084
bindings:
- {type: "betterquesting", id: "WEwrzX4ZRkSxJ3M6cBesfA"}
navigation:
  title: Steam Blender
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:31084
  position: -501
---
# Steam Blender
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31084" tier={1} />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:31084" showIcon="left" /> é um Mixer multibloco disponível na Era do Vapor (Steam age). Ele usa vapor para misturar materiais em lotes e pode processar até oito cópias da mesma receita de uma vez. Ele pode fabricar Bronze Dust, Brass Dust, Fireclay Dust e outros materiais, além de aceitar e produzir fluidos diretamente para fabricar produtos elegíveis, como Salt Water.

A máquina possui estruturas básicas de bronze e de alta pressão de aço que compartilham o mesmo controlador. Ela torna receitas elegíveis de Mixer disponíveis na Era do Vapor. Atualizar para a estrutura de alta pressão aumenta a vazão, mas não eleva o nível máximo da receita.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | Steam; a receita do controlador exige Tumbaga Rings, Tumbaga Rotors, uma Tumbaga Frame Box e outros materiais |
| Dimensões | Base de 5×5, quatro blocos de altura; controlador no centro frontal da segunda camada |
| Energia | Exatamente uma Escotilha de Vapor (Steam Hatch); sem Escotilha de Energia (Energy Hatch) |
| Faixa de receitas | Receitas de Mixer sem células de fluido em LV ou inferior, exigindo no máximo 32 EU/t |
| Interfaces de itens | Barramentos de Entrada e Saída a vapor (Steam Input and Output Buses); barramentos de itens de máquinas elétricas comuns não podem substituí-los |
| Interfaces de fluidos | Escotilhas de Entrada comuns (Input Hatches) fornecem fluidos da receita, e Escotilhas de Saída comuns (Output Hatches) coletam produtos fluidos; separadas da Steam Hatch usada para energia |
| Paralelos | Até oito cópias da mesma receita; a estrutura de alta pressão não aumenta esse limite |
| Duração do processamento | Aproximadamente 1,6× a duração exibida no NEI para a estrutura básica, ou 0,8× para a estrutura de alta pressão |
| Atualizações e overclocking | A estrutura de alta pressão dobra a velocidade e a taxa de consumo de vapor; sem overclocking de tensão |
| Manutenção e poluição | Sem manutenção, sem poluição e sem necessidade de Escotilha de Silenciador (Muffler Hatch) |

## Fabricação e Construção

As receitas atuais para o controlador, revestimento básico e Steam Hatch são exibidas abaixo. Clique nos itens da tabela para ver as receitas dos outros componentes.

<RecipesFor id="gregtech:gt.blockmachines:31084" />

<RecipesFor id="gregtech:gt.blockcasings:10" />

<RecipesFor id="gregtech:gt.blockmachines:31040" />

### Materiais da Estrutura

A configuração a seguir usa uma Steam Hatch, um Input Bus, um Output Bus, uma Input Hatch e uma Output Hatch para lidar com receitas de itens e fluidos. A estrutura básica usa componentes de bronze, enquanto a estrutura de alta pressão usa seus equivalentes de aço. **Os revestimentos (casings), Frame Boxes, Gear Box Casings e Pipe Casings em uma mesma máquina devem ser todos do mesmo nível.**

| Componente | Estrutura básica | Estrutura de alta pressão | Quantidade e posição |
| --- | --- | --- | --- |
| Revestimento (Casing) | <ItemLink id="gregtech:gt.blockcasings:10" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:0" showIcon="left" /> | 35 na configuração descrita acima; podem ser substituídos pelas escotilhas ou barramentos abaixo, mas pelo menos 25 revestimentos reais devem permanecer |
| Frame Box | <ItemLink id="gregtech:gt.blockframes:300" showIcon="left" /> | <ItemLink id="gregtech:gt.blockframes:305" showIcon="left" /> | Quatro: um à frente, atrás, à esquerda e à direita do Gear Box Casing central na segunda camada |
| Gear Box Casing | <ItemLink id="gregtech:gt.blockcasings2:2" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:3" showIcon="left" /> | Dois: um no centro de cada uma das segunda e quarta camadas |
| Pipe Casing | <ItemLink id="gregtech:gt.blockcasings2:12" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:13" showIcon="left" /> | Um, no centro da terceira camada |
| Controlador | <ItemLink id="gregtech:gt.blockmachines:31084" showIcon="left" /> | Mesmo controlador | Um, no centro frontal da segunda camada |
| Steam Hatch | <ItemLink id="gregtech:gt.blockmachines:31040" showIcon="left" /> | Mesma escotilha | Exatamente um, substituindo um revestimento |
| Input Bus | <ItemLink id="gregtech:gt.blockmachines:31046" showIcon="left" /> | Mesmo barramento | Instale conforme necessário para entradas de itens, substituindo um revestimento; também pode fornecer a configuração do Circuito Programado |
| Output Bus | <ItemLink id="gregtech:gt.blockmachines:31047" showIcon="left" /> | Mesmo barramento | Instale conforme necessário para saídas de itens, substituindo um revestimento |
| Input Hatch | Por exemplo, <ItemLink id="gregtech:gt.blockmachines:51" showIcon="left" /> | Mesma escotilha | Instale conforme necessário para entradas de fluidos, substituindo um revestimento |
| Output Hatch | For example, <ItemLink id="gregtech:gt.blockmachines:60" showIcon="left" /> | Mesma escotilha | Instale conforme necessário para saídas de fluidos, substituindo um revestimento |

A nova estrutura tem 40 posições para revestimentos ou escotilhas. Instalar as cinco interfaces listadas acima deixa 35 revestimentos. Para misturar apenas dusts, uma Steam Hatch, um Steam Input Bus e um Steam Output Bus são suficientes, restando 37 revestimentos. Adicionar barramentos ou escotilhas reduz a contagem de revestimentos de acordo, mas pelo menos 25 revestimentos reais devem permanecer. Escotilhas e barramentos não podem substituir Frame Boxes, Gear Box Casings ou Pipe Casings.

A verificação da estrutura exige at least um tipo de interface de entrada de receita e pelo menos um tipo de interface de saída; ela não exige que todas as interfaces de itens e fluidos estejam instaladas. Para o processamento real, forneça interfaces para todas as entradas e saídas da receita. Quando vários fluidos de entrada são exigidos, uma única Input Hatch comum não consegue comportar todos ao mesmo tempo, portanto forneça o número correspondente de Input Hatches.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O canal mestre tier 1 seleciona a estrutura básica, e o tier 2 seleciona a estrutura de alta pressão. Após a construção assistida, instale as escotilhas e verifique a estrutura.

## Usos da Máquina

### Mapa de Receitas e Células de Fluido

O Steam Blender usa o **mapa de receitas de Multiblock Mixer**, exibido como **Multiblock Mixer** no NEI em inglês. Receitas de Mixer monobloco que envolvem células de fluido geralmente tornam-se receitas que aceitam e produzem diretamente os fluidos correspondentes neste mapa. Os requisitos de itens, incluindo Circuitos Programados (Programmed Circuits), ainda precisam ser atendidos.

Ao verificar o NEI, confirme se a receita pertence a este mapa e, em seguida, verifique as quantidades de itens, tipos e quantidades de fluidos, configuração do Circuito Programado, nível da receita e todas as saídas.

| Uso | Receitas comuns e considerações |
| --- | --- |
| Mistura de dusts de ligas | Copper Dust e Tin Dust tornam-se Bronze Dust; Copper Dust e Zinc Dust tornam-se Brass Dust. Verifique as proporções de entrada e a configuração do circuito; o produto é dust, não barras (ingots). |
| Fireclay Dust | Mistura Brick Dust e Clay Dust para receitas posteriores de materiais refratários |

> [!NOTE]
> A máquina está disponível na Era do Vapor, mas aceita apenas receitas até LV. Verifique o EU/t da receita para determinar se uma dust de liga, mistura química ou outro material pode ser processado. A estrutura de alta pressão de aço não habilita receitas de nível MV ou superior.

### Circuitos Programados e Bronze Dust

Muitas receitas de Mixer exigem um <ItemLink id="gregtech:gt.integrated_circuit:1" showIcon="left" />. Defina a configuração exigida pelo NEI no slot de circuito da interface (GUI) do Steam Input Bus.

A receita comum atual de Bronze Dust exige **três Copper Dust, um Tin Dust e um Circuito Programado configurado em 1** por receita, produzindo **quatro Bronze Dust**. Envie Copper Dust e Tin Dust para o Steam Input Bus, defina a configuração do circuito como 1 e colete Bronze Dust através do Steam Output Bus.

Em oito paralelos, um ciclo consome 24 Copper Dust e oito Tin Dust e produz 32 Bronze Dust. Mantenha uma proporção de entrada de 3:1 durante a operação contínua para que o Copper Dust não preencha todos os slots e impeça a entrada de Tin Dust.

Organize a fundição posterior do Bronze Dust usando o NEI. Outras dusts de ligas podem exigir uma Electric Blast Furnace ou outras máquinas.

### Primeira Inicialização

1. Verifique a estrutura e confirme que a Steam Hatch e as interfaces de itens e fluidos exigidas estão instaladas.
2. Conecte o cano de vapor à Steam Hatch e forneça cada fluido da receita à sua Input Hatch comum.
3. Verifique a receita sem células de fluido, todas as quantidades de entrada, a configuração do Circuito Programado e o nível da receita no NEI.
4. Configure o circuito, deixe espaço para todas as saídas de itens e fluidos e comece com uma pequena quantidade de material.
5. Observe o buffer de vapor, as proporções de entrada e as saídas. Aumente os paralelos após confirmar o fornecimento contínuo de entrada e a coleta das saídas.

## Fornecimento de Vapor e Vazão

O Steam Blender pode processar até oito cópias de **uma mesma receita** de uma vez. Isso não significa que ele possa executar oito receitas diferentes em um ciclo, nem que um ciclo consuma apenas oito itens. Os paralelos reais também dependem das proporções de entrada, das quantidades de itens e fluidos, do espaço de saída e do limite de paralelos definido na interface (GUI).

A estrutura básica leva aproximadamente 1,6× a duração da receita exibida no NEI, enquanto a estrutura de alta pressão leva aproximadamente 0,8×. Por exemplo, a receita de Bronze Dust exibida como dois segundos leva cerca de 3,2 segundos na estrutura básica ou 1,6 segundos na estrutura de alta pressão. Os paralelos aumentam o número de receitas processadas em um ciclo sem dividir a duração do ciclo pela contagem de paralelos.

| Propriedade | Estrutura básica | Estrutura de alta pressão |
| --- | --- | --- |
| Níveis de receita aceitos | LV e inferiores | LV e inferiores |
| Máximo de paralelos | 8 | 8 |
| Duração do processamento em relação ao NEI | Aproximadamente 1,6× | Aproximadamente 0,8× |
| Taxa de consumo de vapor para a mesma receita e contagem de paralelos | 1× | 2× |
| Consumo total de vapor por receita | Base | Aproximadamente o mesmo da estrutura básica |
| Entradas e saídas por receita | Conforme especificado na receita do NEI | Igual à estrutura básica |

A atualização para alta pressão aumenta a velocidade e a taxa de consumo de vapor em conjunto. Ela melhora principalmente a vazão, com aproximadamente o mesmo custo total de vapor por receita que a estrutura básica. A duração real e o consumo de vapor também são afetados pelo arredondamento de ticks e números inteiros. Durante a produção contínua, as taxas de transferência de itens e fluidos da receita devem aumentar junto com a velocidade de processamento.

A Steam Hatch armazena em buffer 64.000 L de vapor, mas isso cobre apenas faltas temporárias e não substitui a produção contínua das caldeiras. Dimensione as caldeiras e os canos para a **taxa de consumo de vapor durante o processamento** e use linhas separadas para os fluidos da receita.

Use o Waila para verificar a taxa de consumo de vapor em operação e observe se o buffer continua caindo durante o processamento contínuo. Se um valor for exibido em L/t, multiplique por 20 para obter L/s a 20 TPS normais. Use unidades compatíveis ao comparar a vazão dos canos. Se o fornecimento de vapor for insuficiente, reduza o limite de paralelos na interface (GUI) e depois aumente a produção das caldeiras ou melhore a tubulação.

> [!WARNING]
> Ficar sem vapor durante o processamento aborta a operação atual, e os itens e fluidos da receita já consumidos não são devolvidos. Verifique a produção de vapor e a vazão dos canos antes de atualizar para alta pressão ou aumentar o limite de paralelos.

## Atualizando para Alta Pressão

<GameScene interactive={true} wrap="square" align="right" width="320" height="280">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31084" tier={2} />
</GameScene>

A estrutura de alta pressão mantém as mesmas dimensões, posições de escotilha e controlador. Substitua **todos** os Bronze Plated Bricks, Bronze Frame Boxes, Bronze Gear Box Casings e Bronze Pipe Casings pelos Solid Steel Machine Casings, Steel Frame Boxes, Steel Gear Box Casings e Steel Pipe Casings listados na tabela.

Interrompa o processamento e a entrada de materiais antes de atualizar. Após substituir os componentes, verifique a estrutura novamente e confirme se a máquina exibe o nível de alta pressão antes de restaurar o vapor, as entradas e a produção.

Alta pressão é o nível estrutural da máquina. Ela ainda usa vapor comum, e a Steam Hatch, os barramentos a vapor e as Input e Output Hatches comuns existentes podem ser reutilizados. A atualização dobra a velocidade e a taxa de consumo de vapor, mas o máximo continua sendo oito paralelos, e receitas de nível MV ou superior continuam indisponíveis.

## Automação e Roteamento de Saídas

Os Steam Input e Output Buses possuem quatro slots de itens cada, e o Input Bus possui um slot adicional de circuito. Eles não puxam automaticamente de baús adjacentes nem empurram produtos para eles; colocar um baú ao lado de um barramento não é suficiente para automação.

- **Entrada de itens:** Use funis (hoppers), canos de itens do GT, esteiras (conveyors) ou conduítes de itens para enviar materiais para a face frontal do Input Bus. Forneça as proporções corretas da receita e reserve slots para cada tipo de dust.
- **Saída de itens:** Extraia ativamente da face frontal do Output Bus com canos, conduítes ou esteiras e então roteie os produtos para o armazenamento de materiais ou próxima máquina de processamento.
- **Entrada de fluidos:** Use linhas e Input Hatches separadas para cada tipo de fluido, verificando filtros, travas de fluido (fluid locks) e quantidades. Conecte a linha de fornecimento de vapor à Steam Hatch.
- **Saída de fluidos:** Extraia produtos da Output Hatch ou posicione um tanque encostado em sua face frontal para saída automática.
- **Circuito Programado:** Mantenha a configuração exigida ao produzir um material. Antes de alterar receitas, interrompa a entrada e aguarde a operação atual terminar, depois lide com os itens e fluidos restantes e ajuste o circuito.
- **Cores das escotilhas:** Deixe as escotilhas sem pintura durante a construção inicial, se desejar. Após pintá-las, certifique-se de que os itens, fluidos e o circuito exigidos por uma receita ainda possam ser lidos como parte do mesmo grupo de entrada.

Se uma receita exigir mais tipos de itens do que um barramento comporta, adicione Steam Input Buses. Múltiplos fluidos ou grandes quantidades por ciclo também podem exigir escotilhas adicionais. Mantenha pelo menos 25 revestimentos reais ao adicionar interfaces e não instale uma segunda Steam Hatch.

> [!WARNING]
> Para coletar todos os produtos, defina o modo de descarte (voiding mode) na interface (GUI) como "Do Not Void" e forneça espaço para cada saída de item e fluido. Se o descarte de fluidos estiver ativado, Salt Water, Aqua Regia e outros produtos podem ser descartados quando uma Output Hatch estiver ausente ou bloqueada.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | A base tem 5×5 e a altura é de quatro blocos? O controlador está no centro frontal da segunda camada? Os Frame Boxes, Gear Box Casings e Pipe Casings estão posicionados como no holograma? |
| Incompatibilidade de nível da estrutura | Os revestimentos, Frame Boxes, Gear Box Casings e Pipe Casings são todos do mesmo nível? Apenas alguns componentes de bronze foram substituídos? |
| Interface de entrada ou saída ausente | Há pelo menos um tipo de entrada de receita e um tipo de saída instalados? Tanto os barramentos de itens quanto as escotilhas de fluidos exigidos pela receita estão presentes? |
| Steam Hatch ausente ou impossibilidade de instalar barramentos a vapor | Há exatamente uma Steam Hatch? Barramentos de itens de máquinas elétricas comuns foram usados por engano? |
| A estrutura falha após adicionar escotilhas | Restam pelo menos 25 revestimentos reais? Algum Frame Box, Gear Box Casing ou Pipe Casing foi substituído por escotilhas? |
| Dusts presentes, mas nenhuma receita encontrada | As formas, tipos e proporções de entrada correspondem ao NEI? As quantidades são suficientes e a configuração do circuito está correta? Uma receita de mistura para outra máquina foi verificada por engano? |
| Células de fluido cheias não processam | Foi verificada uma receita monobloco? Confirme as entradas diretas de fluidos no mapa de receitas sem células e então forneça Input Hatches comuns. |
| Ambos os ácidos presentes, mas Aqua Regia does not process | A configuração de circuito exigida está definida? Os dois fluidos estão em Input Hatches comuns separadas? Há espaço de saída disponível? As cores das escotilhas separaram as entradas? |
| Dust de liga aparece em vez de barras (ingots) | Esta é a saída normal de uma receita de mistura de dusts. Organize a fundição posterior usando o NEI. |
| Nível de receita alto demais | A receita exibida no NEI ultrapassa LV? A estrutura de alta pressão também não consegue processar receitas de nível MV ou superior. |
| Apenas paralelos baixos | Há quantidade suficiente de cada entrada de item e fluido? A capacidade da escotilha ou o espaço de saída limita a quantidade por ciclo? O limite de paralelos na GUI está baixo demais? |
| Saídas de itens aparecem, mas fluidos estão faltando | Há uma Output Hatch comum instalada? Ela está travada no fluido errado? O descarte de fluidos (fluid voiding) está ativado? Os canos já extraíram o produto? |
| Espaço de saída insuficiente | Há espaço para todas as saídas de itens e fluidos? Os Output Buses ou Output Hatches estão bloqueados? As configurações de extração e filtros estão corretas? |
| A máquina para apesar de haver vapor na escotilha | O fornecimento contínuo acompanha? Os canos estão restritos ou dividindo vapor com outras máquinas? A contagem atual de paralelos e o nível de alta pressão excedem a capacidade da caldeira? |
| Baú ao lado de um barramento não transfere itens | Barramentos a vapor não puxam nem empurram itens automaticamente. Verifique o equipamento de transferência ativo, a face de conexão, a direção e os filtros. |

Para verificações gerais de estrutura e uso de ferramentas, veja [Máquinas Multibloco](./multiblocks_index.md).

## Referências

- [Wiki do GTNH: Steam Blender](https://wiki.gtnewhorizons.com/wiki/Steam_Blender)