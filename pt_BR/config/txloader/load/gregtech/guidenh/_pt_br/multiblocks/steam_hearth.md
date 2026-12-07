---
item_ids:
- gregtech:gt.blockmachines:31087
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAADZg=="}
navigation:
  title: Steam Hearth
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:31087
  position: -501
---
# Steam Hearth
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31087" tier={1} />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:31087" showIcon="left" /> é uma fornalha multibloco disponível na Era do Vapor (Steam age). Ele usa vapor para fundir itens em lotes, processando até oito cópias da mesma receita de uma vez. Os modos Blasting e Smoking podem acelerar ainda mais receitas elegíveis de metais e alimentos, respectivamente.

O Steam Hearth possui estruturas básicas de bronze e de alta pressão de aço que compartilham o mesmo controlador. Ele não consome energia elétrica, mas a caldeira deve fornecer um suprimento contínuo de vapor.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | Steam; a receita do controlador exige uma High Pressure Steam Furnace e outros materiais |
| Dimensões | 3×3×3, com o controlador no centro frontal da segunda camada |
| Energia | Exatamente uma Escotilha de Vapor (Steam Hatch); sem Escotilha de Energia (Energy Hatch) |
| Modos de processamento | Furnace, Blasting e Smoking; os itens aceitos dependem do mapa de receitas selecionado |
| Paralelos | Até oito cópias da mesma receita; a estrutura de alta pressão não aumenta esse limite |
| Bônus de processamento | No modo Furnace, a estrutura básica funciona a 125% da velocidade de uma Steam Furnace monobloco de bronze e a 62,5% de sua taxa de consumo de vapor por paralelo |
| Atualizações e overclocking | A estrutura de alta pressão dobra a velocidade e a taxa de consumo de vapor; sem overclocking de tensão |
| Manutenção e poluição | Sem manutenção, sem poluição e sem necessidade de Escotilha de Silenciador (Muffler Hatch) |

## Fabricação e Construção

As receitas atuais para o controlador, revestimento básico e Steam Hatch são exibidas abaixo. Clique nos itens da tabela para ver as receitas dos outros componentes.

<RecipesFor id="gregtech:gt.blockmachines:31087" />

<RecipesFor id="gregtech:gt.blockcasings:10" />

<RecipesFor id="gregtech:gt.blockmachines:31040" />

### Materiais da Estrutura

As quantidades a seguir pressupõem um Steam Hatch, um Input Bus e um Output Bus. A estrutura básica usa componentes de bronze, enquanto a estrutura de alta pressão usa seus equivalentes de aço. **Todos os quatro tipos de componentes estruturais devem ser do mesmo nível.**

| Componente | Estrutura básica | Estrutura de alta pressão | Quantidade e posição |
| --- | --- | --- | --- |
| Revestimento (Casing) | <ItemLink id="gregtech:gt.blockcasings:10" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:0" showIcon="left" /> | Seis na configuração básica; posições de revestimento nas camadas inferior e intermediária podem ser substituídas pelas escotilhas ou barramentos abaixo, mas pelo menos dois revestimentos reais devem permanecer |
| Gear Box | <ItemLink id="gregtech:gt.blockcasings2:2" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:3" showIcon="left" /> | Quatro, no centro de cada borda da camada superior |
| Pipe Casing | <ItemLink id="gregtech:gt.blockcasings2:12" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:13" showIcon="left" /> | Quatro, no centro de cada borda da camada inferior |
| Firebox | <ItemLink id="gregtech:gt.blockcasings3:13" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings3:14" showIcon="left" /> | Três, no centro dos lados esquerdo, direito e traseiro da camada intermediária |
| Controlador | <ItemLink id="gregtech:gt.blockmachines:31087" showIcon="left" /> | Mesmo controlador | Um, no centro frontal da segunda camada |
| Steam Hatch | <ItemLink id="gregtech:gt.blockmachines:31040" showIcon="left" /> | Mesma escotilha | Exatamente um, substituindo um revestimento |
| Input Bus | <ItemLink id="gregtech:gt.blockmachines:31046" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Output Bus | <ItemLink id="gregtech:gt.blockmachines:31047" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |

Há nove posições para revestimentos ou escotilhas. Instalar as três interfaces exigidas deixa seis revestimentos. Cada barramento adicional substitui outro revestimento. Escotilhas não podem substituir Gear Boxes, Pipe Casings ou Fireboxes.

### Construção por Camada

Construa primeiro a camada inferior, depois a camada intermediária contendo o controlador e, por fim, as quatro Gear Boxes no topo. Posições vazias na pré-visualização não precisam ser preenchidas com revestimentos. A estrutura não exige vidro nem Heating Coils.

Posicione o Steam Hatch e os Steam Input e Output Buses em posições adequadas de revestimento para facilitar as conexões de canos. Barramentos de Entrada e Saída de máquinas elétricas comuns não podem substituir as versões a vapor. Escotilhas de Manutenção e de Silenciador não são necessárias.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O canal mestre tier 1 seleciona a estrutura básica, e o tier 2 seleciona a estrutura de alta pressão. Após a construção assistida, instale as escotilhas e verifique a estrutura.

## Usos e Modos de Processamento

O Steam Hearth pode processar receitas de fornalha em massa, produzindo itens como pedra, vidro, materiais fundidos diretamente e alimentos cozidos. Entradas diferentes podem gerar produtos diferentes. Verifique o NEI antes de fundir, especialmente antes de usar produtos intermediários de uma cadeia de processamento de minérios.

Clique com o botão direito no controlador com uma <ItemLink id="gregtech:gt.metatool.01:22" showIcon="left" /> para alternar entre **Furnace → Blasting → Smoking → Furnace**. Você também pode usar o botão de modo na interface (GUI). O Waila e a interface do controlador exibem o modo atual.

| Modo | Receitas aceitas | Alteração em relação ao modo Furnace no mesmo nível estrutural |
| --- | --- | --- |
| Furnace | Receitas comuns de fornalha | Velocidade e taxa de consumo de vapor base |
| Blasting | Receitas de metais aceitas pela Blast Furnace do Et Futurum | Dobra a velocidade e a taxa de consumo de vapor |
| Smoking | Receitas de alimentos aceitas pelo Smoker do Et Futurum | Dobra a velocidade e a taxa de consumo de vapor |

Blasting e Smoking processam apenas itens em seus respectivos mapas de receitas; eles não retornam automaticamente ao modo Furnace. Se um item com receita de fornalha não for processado, verifique primeiro o modo selecionado. Ser um item de metal ou alimento por si só não garante uma receita no modo especializado.

> [!NOTE]
> Blasting aqui corresponde ao processamento da Blast Furnace introduzido no Minecraft 1.14+. Ele não pode substituir uma [Electric Blast Furnace](./electric_blast_furnace.md) ou Bricked Blast Furnace. Ele não possui mecânica de calor ou Heating Coil, e selecionar Blasting não habilita receitas da Electric Blast Furnace.

### Primeira Inicialização

1. Verifique a estrutura e confirme que o Steam Hatch, o Steam Input Bus e o Steam Output Bus estão instalados.
2. Conecte o cano de vapor ao Steam Hatch e confirme que o vapor realmente entra nele.
3. Selecione o modo apropriado para a entrada e deixe espaço no Output Bus.
4. Ative a máquina e forneça uma pequena quantidade de ingredientes. Observe os produtos e o vapor armazenado.
5. Confirme um fornecimento contínuo de vapor antes de aumentar a entrada de ingredientes e a contagem de paralelos.

## Fornecimento de Vapor e Vazão

O Steam Hearth processa até oito cópias de **uma mesma receita** de uma vez. Ele não processa oito itens diferentes juntos em um ciclo. Os paralelos reais também dependem das quantidades de ingredientes, do espaço de saída e do limite de paralelos definido na interface (GUI).

No modo Furnace, a estrutura básica funciona a 125% da velocidade de uma Steam Furnace monobloco de bronze, levando aproximadamente 80% do seu tempo. Sua taxa de consumo de vapor por paralelo é de 62,5% da taxa dessa fornalha. Combinar esses bônus resulta em aproximadamente 50% do consumo total de vapor para o mesmo item. Executar múltiplos paralelos ainda aumenta a demanda instantânea de vapor da máquina.

A comparação a seguir usa **a estrutura básica no modo Furnace, com a mesma contagem de paralelos**, como referência base:

| Estrutura e modo | Velocidade de processamento | Taxa de consumo de vapor |
| --- | --- | --- |
| Estrutura básica, Furnace | 1× | 1× |
| Estrutura básica, Blasting ou Smoking | 2× | 2× |
| Estrutura de alta pressão, Furnace | 2× | 2× |
| Estrutura de alta pressão, Blasting ou Smoking | 4× | 4× |

Os bônus de modo e de alta pressão se acumulam. Ambos aumentam a velocidade e a taxa de consumo de vapor em conjunto, melhorando principalmente a vazão. Eles não reduzem novamente pela metade o vapor total consumido por item. O tempo real e o consumo também são afetados pelo arredondamento de ticks e números inteiros.

Dimensione as caldeiras e os canos para a **taxa de consumo de vapor durante a operação**, em vez de depender apenas da capacidade de 64.000 L do Steam Hatch.

Use o Waila para verificar a taxa de consumo de vapor em operação e observe se o vapor armazenado continua caindo durante o processamento contínuo. Se uma interface usar L/t, multiplique por 20 para obter L/s a 20 TPS normais. Use unidades compatíveis ao comparar a vazão dos canos. Se o fornecimento for insuficiente, reduza o limite de paralelos na interface (GUI) e depois expanda a produção da caldeira ou melhore os canos.

> [!WARNING]
> Ficar sem vapor durante o processamento aborta a operação atual sem devolver os ingredientes consumidos. Antes de atualizar para alta pressão ou selecionar um modo mais rápido, verifique a produção de vapor e a vazão dos canos.

## Atualizando para Alta Pressão

<GameScene interactive={true} wrap="square" align="right" width="320" height="280">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31087" tier={2} />
</GameScene>

A estrutura de alta pressão mantém as mesmas dimensões, posições de escotilha e controlador. No entanto, **todos os Bronze Plated Bricks, Bronze Gear Boxes, Bronze Pipe Casings e Bronze Fireboxes devem ser substituídos por seus equivalentes de aço na tabela**. Substituir apenas os revestimentos ou Fireboxes, ou misturar componentes de ambos os níveis, faz a verificação de nível falhar.

Interrompa o processamento e a entrada de ingredientes antes de atualizar. Após substituir os componentes, verifique a estrutura novamente e confirme se a máquina relata o nível de alta pressão antes de restaurar o vapor e a produção.

Alta pressão é um nível estrutural, e não um fluido de vapor separado. A máquina ainda usa vapor comum, e o Steam Hatch e os barramentos a vapor existentes podem ser reutilizados. Nenhuma Escotilha de Energia elétrica é necessária. A atualização dobra a velocidade e a taxa de consumo de vapor, enquanto o máximo continua sendo oito paralelos.

## Automação e Classificação

Os Steam Input e Output Buses possuem quatro slots de itens cada. Eles não puxam automaticamente ingredientes de baús adjacentes nem empurram produtos para eles. Simplesmente colocar um baú ao lado de um barramento não automatiza o transporte.

- **Entrada:** Use funis (hoppers), GT Item Pipes, Conveyor Modules, Item Conduits ou equipamentos semelhantes para inserir itens pela face frontal do Input Bus.
- **Saída:** Extraia ativamente da face frontal do Output Bus com canos, conduítes ou Conveyor Modules e depois envie os produtos para o armazenamento ou próxima máquina.
- **Vapor:** Use canos de fluidos para levar a produção da caldeira ao Steam Hatch. Barramentos de itens não podem receber vapor.
- **Classificação:** Filtre o equipamento de transporte para os ingredientes pretendidos, de modo que itens que o modo atual não possa processar não preencham os slots de entrada.

Se você precisar frequentemente processar metais, alimentos e outros materiais ao mesmo tempo, use máquinas separadas ou alterne os modos ao trocar os ingredientes. Mais Input Buses aumentam o buffer de itens, mas não elevam o limite de paralelos. Mais Output Buses podem reduzir bloqueios na saída.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | Controlador no centro frontal da segunda camada; posições corretas para quatro Gear Boxes, quatro Pipe Casings e três Fireboxes |
| Incompatibilidade de nível da estrutura | Revestimentos, Gear Boxes, Pipe Casings e Fireboxes devem ser todos do mesmo nível; verifique se sobraram componentes de bronze após a atualização |
| Steam Hatch ou barramento ausente | Exatamente um Steam Hatch e pelo menos um Steam Input e Output Bus; verifique se há tipos incorretos de escotilha |
| A estrutura falha após adicionar barramentos | Pelo menos dois revestimentos reais devem permanecer; barramentos não podem substituir Gear Boxes, Pipe Casings ou Fireboxes |
| Ingredientes presentes, mas nenhuma receita encontrada | Modo correto, uma receita válida para o item nesse modo e espaço de saída suficiente |
| Para após iniciar apesar do vapor armazenado | Suprimento sustentado suficiente, restrições nos canos ou fornecimento compartilhado e se a contagem de paralelos, nível de alta pressão ou modo mais rápido excede a capacidade da caldeira |
| Baú ao lado de um barramento não transfere itens | Barramentos a vapor não puxam nem empurram itens automaticamente; verifique o equipamento de transporte ativo, faces de conexão, direções e filtros |
| Menos de oito receitas processadas | Ingredientes suficientes para a mesma receita, o limite de paralelos na GUI e espaço de saída para todos os produtos |
| O consumo de vapor aumenta após atualizar | A alta pressão dobra a taxa de consumo, e Blasting ou Smoking pode dobrá-la novamente; aumente o fornecimento de vapor de acordo |

Veja [Máquinas Multibloco](./multiblocks_index.md) para verificações gerais de estrutura e controles de ferramentas.

## Referências

- [Wiki do GTNH: Steam Hearth](https://wiki.gtnewhorizons.com/wiki/Steam_Hearth)