---
item_ids:
- gregtech:gt.blockmachines:31041
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKzA"}
navigation:
  title: Steam Grinder
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:31041
  position: -501
---
# Steam Grinder
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31041" tier={1} />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:31041" showIcon="left" /> é um Macerator multibloco disponível na Era do Vapor (Steam age). Ele usa vapor para moer minérios e materiais em lotes. Como uma melhoria em relação ao Steam Macerator monobloco, ele pode processar até oito cópias da mesma receita de uma vez e é útil nas linhas iniciais de processamento de minérios.

A máquina possui estruturas básicas de bronze e de alta pressão de aço que compartilham o mesmo controlador. Atualizar para a estrutura de alta pressão aumenta a vazão, mas não eleva o nível máximo da receita nem fornece subprodutos adicionais de minério.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | Steam; a receita do controlador exige Diamonds, Pistons, uma Tumbaga Frame Box e outros materiais |
| Dimensões | Base de 3×3, quatro blocos de altura; controlador no centro frontal da segunda camada |
| Energia | Exatamente uma Escotilha de Vapor (Steam Hatch); sem Escotilha de Energia (Energy Hatch) |
| Faixa de receitas | Receitas de Macerator em LV ou inferior, exigindo no máximo 32 EU/t |
| Limite de saída | Apenas o primeiro item da lista de saídas da receita; a estrutura de alta pressão não adiciona tipos de saída |
| Paralelos | Até oito cópias da mesma receita; menor energia da receita não aumenta esse limite |
| Bônus de processamento | A estrutura básica funciona a 125% da velocidade de um Steam Macerator monobloco de bronze e a 62,5% de sua taxa de consumo de vapor por paralelo |
| Atualizações e overclocking | A estrutura de alta pressão dobra a velocidade e a taxa de consumo de vapor; sem overclocking de tensão |
| Manutenção e poluição | Sem manutenção, sem poluição e sem necessidade de Escotilha de Silenciador (Muffler Hatch) |

## Fabricação e Construção

As receitas atuais para o controlador, revestimento básico e Steam Hatch são exibidas abaixo. Clique nos itens da tabela para ver as receitas dos outros componentes.

<RecipesFor id="gregtech:gt.blockmachines:31041" />

<RecipesFor id="gregtech:gt.blockcasings:10" />

<RecipesFor id="gregtech:gt.blockmachines:31040" />

### Materiais da Estrutura

As quantidades a seguir pressupõem um Steam Hatch, um Input Bus e um Output Bus. A estrutura básica usa componentes de bronze, enquanto a estrutura de alta pressão usa seus equivalentes de aço. **Os revestimentos (casings), Frame Boxes e Gear Box Casings em uma mesma máquina devem ser todos do mesmo nível.**

| Componente | Estrutura básica | Estrutura de alta pressão | Quantidade e posição |
| --- | --- | --- | --- |
| Revestimento (Casing) | <ItemLink id="gregtech:gt.blockcasings:10" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:0" showIcon="left" /> | 17 na configuração básica; podem ser substituídos pelas escotilhas ou barramentos abaixo, mas pelo menos 14 revestimentos reais devem permanecer |
| Frame Box | <ItemLink id="gregtech:gt.blockframes:300" showIcon="left" /> | <ItemLink id="gregtech:gt.blockframes:305" showIcon="left" /> | Oito, nos quatro cantos da segunda e da terceira camadas |
| Gear Box Casing | <ItemLink id="gregtech:gt.blockcasings2:2" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:3" showIcon="left" /> | Um, no centro da quarta camada |
| Controlador | <ItemLink id="gregtech:gt.blockmachines:31041" showIcon="left" /> | Mesmo controlador | Um, no centro frontal da segunda camada |
| Steam Hatch | <ItemLink id="gregtech:gt.blockmachines:31040" showIcon="left" /> | Mesma escotilha | Exatamente um, substituindo um revestimento |
| Input Bus | <ItemLink id="gregtech:gt.blockmachines:31046" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Output Bus | <ItemLink id="gregtech:gt.blockmachines:31047" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |

A nova estrutura tem 20 posições para revestimentos ou escotilhas. Instalar as três interfaces exigidas deixa 17 revestimentos; adicionar barramentos reduz a contagem de revestimentos de acordo. Escotilhas e barramentos não podem substituir Frame Boxes ou Gear Box Casings.

### Construção por Camada

Conte as camadas de baixo para cima a partir da base. Escolha primeiro a orientação do controlador e então siga a estrutura interativa ou o holograma camada por camada.

| Camada | O que posicionar |
| --- | --- |
| Primeira | Uma base 3×3 completa, totalizando nove posições de revestimento |
| Segunda | Frame Boxes nos quatro cantos, o controlador no centro frontal e uma posição de revestimento no centro dos lados esquerdo, direito e traseiro |
| Terceira | Frame Boxes nos quatro cantos e uma posição de revestimento no centro de cada um dos quatro lados |
| Quarta | Um Gear Box Casing no centro e uma posição de revestimento no centro de cada um dos quatro lados; os quatro cantos não precisam de blocos |

As posições centrais vazias na segunda e na terceira camadas não precisam ser preenchidas com revestimentos. Posicione o Steam Hatch e os Steam Input e Output Buses em posições adequadas de revestimento para facilitar as conexões de canos. Barramentos de itens de máquinas elétricas comuns não podem substituir as versões a vapor.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O canal mestre tier 1 seleciona a estrutura básica, e o tier 2 seleciona a estrutura de alta pressão. Após a construção assistida, instale as escotilhas e verifique a estrutura.

> [!NOTE]
> Esta página descreve a nova estrutura na 2.9.0. O RC-2 atual também aceita a antiga estrutura oca 3×3×3, mas o holograma e a construção assistida usam a nova estrutura. A explicação da página antiga sobre paralelos baseados na energia da receita não se aplica à versão atual; o máximo da máquina é fixado em oito paralelos.

## Usos e Saídas da Máquina

O Steam Grinder usa o mapa de receitas de Macerator. Ao verificar o NEI, primeiro confirme se o item tem uma receita de Macerator e, em seguida, verifique seu nível, quantidade de entrada e **primeira saída de item**.

| Uso | Receitas comuns e considerações |
| --- | --- |
| Britagem inicial de minérios | Transforma minérios elegíveis em Crushed Ore; esta etapa aumenta a quantidade da saída principal para muitos minérios comuns, com rendimentos exatos exibidos no NEI |
| Moagem de intermediários de minérios | Transforma Crushed Ore elegível em Impure Dust e Centrifuged Ore em dust; a máquina não executa automaticamente as etapas posteriores de lavagem, centrifugação ou fundição |
| Moagem de materiais | Transforma barras (ingots), gemas e outros materiais com receitas correspondentes em dust para ligas e processamento adicional |
| Reciclagem de itens | Processa componentes ou itens com receitas de reciclagem no Macerator; verifique as saídas antes de enviar itens de que você ainda precise |

### Por Que Não Há Subprodutos

A máquina produz apenas a **primeira saída de item** na lista de saídas da receita de Macerator. Itens na segunda posição e seguintes no NEI não são produzidos, mesmo que tenham uma chance de saída. Isso é uma limitação da máquina, e não uma falta de slots no Output Bus.

Por exemplo, se uma receita listar um mineral principal, um subproduto de minério e Stone Dust como três saídas, o Steam Grinder usa apenas a quantidade e a chance da primeira saída. Adicionar Output Buses, aumentar os paralelos ou atualizar para a estrutura de alta pressão não desbloqueia as saídas restantes.

Se você precisar de subprodutos de minérios da etapa de moagem, considere máquinas com mais saídas, como o <ItemLink id="gregtech:gt.blockmachines:303" showIcon="left" />. A lavagem de minérios e a centrifugação também têm suas próprias saídas; planeje cada etapa de acordo com sua máquina e receita no NEI.

> [!NOTE]
> A máquina está disponível na Era do Vapor, mas aceita apenas receitas até LV. Atualizar para a estrutura de alta pressão de aço não habilita receitas de nível MV ou superior e não altera o limite de apenas a primeira saída de item.

### Primeira Inicialização

1. Verifique a estrutura e confirme que o Steam Hatch, o Steam Input Bus e o Steam Output Bus estão instalados.
2. Conecte o cano de vapor ao Steam Hatch e confirme que o vapor realmente entra nele.
3. Verifique o nível da receita e a primeira saída de item no NEI e deixe espaço no Output Bus.
4. Inicie a máquina com uma pequena quantidade de material e observe a rota de saída e o buffer de vapor.
5. Aumente as quantidades de entrada e os paralelos após confirmar um fornecimento contínuo de vapor.

## Fornecimento de Vapor e Vazão

O Steam Grinder pode processar até oito cópias de **uma mesma receita** de uma vez. Isso não significa que ele possa processar oito itens diferentes em um ciclo. Os paralelos reais também dependem das quantidades de entrada, do espaço de saída e do limite de paralelos definido na interface (GUI). Receitas de menor energia não elevam o máximo acima de oito.

A estrutura básica funciona a 125% da velocidade de um Steam Macerator monobloco de bronze, levando cerca de 80% do tempo. Sua taxa de consumo de vapor por paralelo é de 62,5% da taxa da máquina monobloco. Combinar ambos os bônus resulta em cerca de 50% do consumo total de vapor para a mesma quantidade de material. No entanto, executar mais paralelos ainda aumenta a demanda instantânea de vapor de toda a máquina.

| Propriedade | Estrutura básica | Estrutura de alta pressão |
| --- | --- | --- |
| Níveis de receita aceitos | LV e inferiores | LV e inferiores |
| Máximo de paralelos | 8 | 8 |
| Tipos de saída de item | Apenas a primeira saída de item da receita | Apenas a primeira saída de item da receita |
| Velocidade em relação à estrutura básica | 1× | 2× |
| Taxa de consumo de vapor para a mesma receita e contagem de paralelos | 1× | 2× |
| Consumo total de vapor por receita | Base | Aproximadamente o mesmo da estrutura básica |

A atualização para alta pressão aumenta a velocidade e a taxa de consumo de vapor em conjunto. Ela melhora principalmente a vazão, sem reduzir novamente pela metade o custo total de vapor por item. A duração real e o consumo de vapor também são afetados pelo arredondamento de ticks e números inteiros.

O Steam Hatch armazena em buffer 64.000 L de vapor, mas isso cobre apenas faltas temporárias e não substitui a produção contínua das caldeiras. Dimensione as caldeiras e os canos para a **taxa de consumo de vapor durante o processamento**.

Use o Waila para verificar a taxa de consumo de vapor em operação e observe se o buffer continua caindo durante o processamento contínuo. Se um valor for exibido em L/t, multiplique por 20 para obter L/s a 20 TPS normais. Use unidades compatíveis ao comparar a vazão dos canos. Se o fornecimento de vapor for insuficiente, reduza o limite de paralelos na interface (GUI) e depois aumente a produção das caldeiras ou melhore a tubulação.

> [!WARNING]
> Ficar sem vapor durante o processamento aborta a operação atual, e os materiais já consumidos não são devolvidos. Verifique a produção de vapor e a vazão dos canos antes de atualizar para alta pressão ou aumentar o limite de paralelos.

## Atualizando para Alta Pressão

<GameScene interactive={true} wrap="square" align="right" width="320" height="280">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31041" tier={2} />
</GameScene>

A estrutura de alta pressão mantém as mesmas dimensões, posições de escotilha e controlador. Substitua **todos** os Bronze Plated Bricks, Bronze Frame Boxes e Bronze Gear Box Casings pelos Solid Steel Machine Casings, Steel Frame Boxes e Steel Gear Box Casings listados na tabela. Substituir apenas os revestimentos, ou deixar alguns frames ou gearboxes de bronze, faz a verificação de nível da nova estrutura falhar.

Interrompa o processamento e a entrada de materiais antes de atualizar. Após substituir os componentes, verifique a estrutura novamente e confirme se a máquina exibe o nível de alta pressão antes de restaurar o vapor e a produção.

Alta pressão é um nível estrutural, e não um fluido de vapor separado. A máquina ainda usa vapor comum, e a Steam Hatch e os barramentos a vapor existentes podem ser reutilizados. Nenhuma Escotilha de Energia (Energy Hatch) é necessária. A atualização dobra a velocidade e a taxa de consumo de vapor, mas o máximo continua sendo oito paralelos.

## Automação e Roteamento de Itens

Os Steam Input e Output Buses possuem quatro slots de itens cada. Eles não puxam automaticamente de baús adjacentes nem empurram produtos para eles; colocar um baú ao lado de um barramento não é suficiente para automação.

- **Entrada:** Use funis (hoppers), canos de itens do GT, esteiras (conveyors) ou conduítes de itens para enviar itens para a face frontal do Input Bus.
- **Saída:** Extraia ativamente da face frontal do Output Bus com canos, conduítes ou esteiras e então roteie os produtos para o armazenamento ou próxima máquina.
- **Vapor:** Conecte canos de fluidos da caldeira ao Steam Hatch. Barramentos de itens não podem receber vapor.
- **Roteamento:** Defina filtros para minérios, Crushed Ore, Impure Dust e outros materiais para que os intermediários não entrem na etapa de processamento errada.

O mesmo grinder pode atender a várias etapas em uma linha de processamento de minérios. Se tanto minérios brutos quanto Crushed Ore recém-produzido forem enviados de volta para o mesmo Input Bus, verifique filtros e prioridades para que uma etapa não preencha continuamente os slots de entrada. Para processamento contínuo por várias etapas, considere máquinas separadas e verifique o suprimento de vapor compartilhado por toda a linha.

Input Buses adicionais ampliam o buffer de itens, enquanto Output Buses adicionais ajudam a evitar o congestionamento da saída. Nenhum dos dois aumenta o limite de paralelos nem desbloqueia subprodutos. Mantenha pelo menos 14 revestimentos reais ao expandir e não instale uma segunda Steam Hatch.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Nova estrutura incompleta | A base tem 3×3 e a altura é de quatro blocos? O controlador está no centro frontal da segunda camada? Os oito Frame Boxes na segunda e terceira camadas e o Gear Box Casing superior estão posicionados corretamente? |
| Incompatibilidade de nível da estrutura | Os revestimentos, Frame Boxes e Gear Box Casing são todos do mesmo nível? Apenas alguns componentes de bronze foram substituídos? |
| Steam Hatch ou barramentos ausentes | Há exatamente uma Steam Hatch e pelo menos um Steam Input Bus e Output Bus? Barramentos de itens de máquinas elétricas comuns foram usados por engano? |
| A estrutura falha após adicionar barramentos | Restam pelo menos 14 revestimentos reais? Algum Frame Box ou o Gear Box Casing foi substituído por barramentos? |
| Entradas presentes, mas nenhuma receita encontrada | O item tem uma receita de Macerator? Há entradas suficientes para uma receita? Há espaço de saída suficiente? |
| Nível de receita alto demais | A receita exibida no NEI ultrapassa LV? A estrutura de alta pressão também não consegue processar receitas de nível MV ou superior. |
| NEI mostra subprodutos que a máquina não produz | A máquina produz apenas a primeira saída de item. Adicionar Output Buses ou atualizar para a estrutura de alta pressão não desbloqueia as saídas restantes. |
| A máquina para apesar de haver vapor na escotilha | O fornecimento contínuo acompanha? Os canos estão restritos ou dividindo vapor com outras máquinas? A contagem atual de paralelos e o nível de alta pressão excedem a capacidade da caldeira? |
| Baú ao lado de um barramento não transfere itens | Barramentos a vapor não puxam nem empurram itens automaticamente. Verifique o equipamento de transferência ativo, a face de conexão, a direção e os filtros. |
| Menos de oito receitas processadas de uma vez | Há materiais suficientes para cópias da mesma receita? O limite de paralelos está definido mais baixo? Os slots de saída comportam todos os produtos? |

Para verificações gerais de estrutura e uso de ferramentas, veja [Máquinas Multibloco](./multiblocks_index.md).

## Páginas Relacionadas

- [Wiki do GTNH: Steam Grinder](https://wiki.gtnewhorizons.com/wiki/Steam_Grinder)