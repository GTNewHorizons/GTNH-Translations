---
item_ids:
- gregtech:gt.blockmachines:31078
bindings:
- {type: "betterquesting", id: "Plg8vg0gS9Ks2Ddc5sIVOg"}
navigation:
  title: Steam Squasher
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:31078
  position: -501
---
# Steam Squasher
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31078" tier={1} />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:31078" showIcon="left" /> é um Compressor multibloco disponível na Era do Vapor (Steam age). Ele usa vapor para comprimir materiais em lotes. Como uma melhoria em relação ao Steam Compressor monobloco, ele pode processar até oito cópias da mesma receita de uma vez, produzindo blocos de materiais, Compressed Fireclay e Compressed Air Cells.

A máquina possui estruturas básicas de bronze e de alta pressão de aço que compartilham o mesmo controlador. Atualizar para a estrutura de alta pressão aumenta a vazão, mas não eleva o nível máximo da receita nem substitui máquinas com níveis especiais de compressão.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | Steam; a receita do controlador exige Pistons, Tumbaga Gears, uma Tumbaga Frame Box e outros materiais |
| Dimensões | Três blocos de largura, sete blocos de profundidade e três blocos de altura; controlador no centro frontal da segunda camada |
| Energia | Exatamente uma Escotilha de Vapor (Steam Hatch); sem Escotilha de Energia (Energy Hatch) |
| Faixa de receitas | Receitas comuns de Compressor em LV ou inferior, exigindo no máximo 32 EU/t |
| Limite especial | Não pode processar receitas que exijam um nível especial de compressão; a estrutura de alta pressão de aço não as desbloqueia |
| Paralelos | Até oito cópias da mesma receita; a estrutura de alta pressão não aumenta esse limite |
| Bônus de processamento | A estrutura básica funciona a 125% da velocidade de um Steam Compressor monobloco de bronze e a 62,5% de sua taxa de consumo de vapor por paralelo |
| Atualizações e overclocking | A estrutura de alta pressão dobra a velocidade e a taxa de consumo de vapor; sem overclocking de tensão |
| Manutenção e poluição | Sem manutenção, sem poluição e sem necessidade de Escotilha de Silenciador (Muffler Hatch) |

## Fabricação e Construção

As receitas atuais para o controlador, revestimento básico e Steam Hatch são exibidas abaixo. Clique nos itens da tabela para ver as receitas dos outros componentes.

<RecipesFor id="gregtech:gt.blockmachines:31078" />

<RecipesFor id="gregtech:gt.blockcasings:10" />

<RecipesFor id="gregtech:gt.blockmachines:31040" />

### Materiais da Estrutura

As quantidades a seguir pressupõem um Steam Hatch, um Input Bus e um Output Bus. A estrutura básica usa Bronze Plated Bricks, Bronze Pipe Casings e Iron Blocks, enquanto a estrutura de alta pressão usa seus equivalentes de aço. **Os revestimentos (casings), Pipe Casings e blocos de metal em uma mesma máquina devem ser todos do mesmo nível.**

| Componente | Estrutura básica | Estrutura de alta pressão | Quantidade e posição |
| --- | --- | --- | --- |
| Revestimento (Casing) | <ItemLink id="gregtech:gt.blockcasings:10" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:0" showIcon="left" /> | 27 na configuração básica; podem ser substituídos pelas escotilhas ou barramentos abaixo, mas pelo menos 14 revestimentos reais devem permanecer |
| Pipe Casing | <ItemLink id="gregtech:gt.blockcasings2:12" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:13" showIcon="left" /> | Dez: oito ao redor do controlador frontal e mais dois ao longo do centro da segunda camada dentro da estrutura |
| Bloco de metal | <ItemLink id="minecraft:iron_block" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmetal6:13" showIcon="left" /> | Seis: três em cada uma das segunda e terceira camadas na quinta fileira contada a partir da frente |
| Controlador | <ItemLink id="gregtech:gt.blockmachines:31078" showIcon="left" /> | Mesmo controlador | Um, no centro frontal da segunda camada |
| Steam Hatch | <ItemLink id="gregtech:gt.blockmachines:31040" showIcon="left" /> | Mesma escotilha | Exatamente um, substituindo um revestimento |
| Input Bus | <ItemLink id="gregtech:gt.blockmachines:31046" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Output Bus | <ItemLink id="gregtech:gt.blockmachines:31047" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Fluid Input Hatch | Por exemplo, <ItemLink id="gregtech:gt.blockmachines:51" showIcon="left" /> | Mesma escotilha | Opcional, substituindo um revestimento; fornece fluidos da receita |

A nova estrutura tem 30 posições para revestimentos ou escotilhas. Instalar as três interfaces exigidas deixa 27 revestimentos; adicionar uma Fluid Input Hatch deixa 26. Pelo menos 14 revestimentos reais devem permanecer ao adicionar mais escotilhas ou barramentos. Escotilhas e barramentos não podem substituir Pipe Casings ou blocos de metal.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O canal mestre tier 1 seleciona a estrutura básica, e o tier 2 seleciona a estrutura de alta pressão. Após a construção assistida, instale as escotilhas e verifique a estrutura.

## Usos da Máquina

O Steam Squasher usa o mapa de receitas de Compressor. Ao verificar o NEI, primeiro confirme se o item tem uma receita de Compressor e, em seguida, verifique seu nível, quantidade de entrada, saídas e requisitos especiais.

| Uso | Receitas comuns e considerações |
| --- | --- |
| Fabricação de blocos de materiais | Metais elegíveis geralmente usam nove barras (ingots) para fazer um bloco de metal; algumas dusts também têm receitas de compressão em bloco. Verifique o NEI para o material e o nível da receita. |
| Fabricação de blocos de construção | Comprime Clay Balls, Bricks, Nether Bricks, Glowstone Dust e outros materiais em seus blocos correspondentes; por exemplo, quatro itens de tijolo fazem um bloco de tijolo |
| Fabricação de Compressed Fireclay | Comprime Fireclay Dust em Compressed Fireclay para queima posterior; o Compressor não realiza a etapa de queima por si só |
| Produção de Compressed Air Cells | Comprime Empty Cells em Compressed Air Cells para processamento posterior de ar |
| Outras receitas comuns de compressão | Processa Alloy Plates e outros materiais com receitas elegíveis; verifique a receita de Compressor no NEI para confirmar a compatibilidade |

### Air Cells e Produção Posterior de Oxigênio

Uma receita comum de compressão transforma **uma Empty Cell em uma Compressed Air Cell**. As Empty Cells entram pelo Steam Input Bus e as Compressed Air Cells saem pelo Steam Output Bus. Essa receita precisa apenas de vapor para energia; ela não precisa de fornecimento adicional de água, ar fornecido por uma Input Hatch ou um dispositivo especial de coleta de ar.

As Compressed Air Cells podem ser usadas na produção posterior de oxigênio e nitrogênio, mas esta máquina produz apenas Compressed Air Cells. **Ela não produz Oxigênio ou Nitrogênio diretamente.** Antes de prosseguir com o processamento, verifique os usos das Compressed Air Cells e do fluido Air no NEI e forneça os fluidos, células e interfaces de saída exigidos pela receita da próxima máquina.

Para automação, envie Empty Cells para o Compressor e Compressed Air Cells para a próxima máquina. As Empty Cells devolvidas pelo processo podem ser roteadas de volta para a entrada. Deixe buffer suficiente para a circulação das células, de modo que todas as Empty Cells não fiquem presas em outras máquinas.

> [!NOTE]
> A máquina está disponível na Era do Vapor, mas aceita apenas receitas até LV. A estrutura de alta pressão de aço eleva o nível estrutural da máquina. Ela não habilita receitas de nível MV ou superior, nem receitas que exijam um nível especial de compressão.

### Primeira Inicialização

1. Verifique a estrutura e confirme que o Steam Hatch, o Steam Input Bus e o Steam Output Bus estão instalados.
2. Conecte o cano de vapor ao Steam Hatch e confirme que o vapor realmente entra nele.
3. Verifique a receita e a quantidade de entrada no NEI e deixe espaço no Output Bus.
4. Inicie a máquina com uma pequena quantidade de material e observe a rota de saída e o buffer de vapor.
5. Aumente as quantidades de entrada e os paralelos após confirmar um fornecimento contínuo de vapor.

## Fornecimento de Vapor e Vazão

O Steam Squasher pode processar até oito cópias de **uma mesma receita** de uma vez. Isso não significa que ele possa processar oito itens diferentes em um ciclo. Os paralelos reais também dependem das quantidades de entrada, do espaço de saída e do limite de paralelos definido na interface (GUI).

Por exemplo, se uma receita de compressão de bloco usa nove barras para fazer um bloco de metal, oito paralelos exigem 72 barras e produzem oito blocos de metal em um ciclo.

A estrutura básica funciona a 125% da velocidade de um Steam Compressor monobloco de bronze, levando cerca de 80% do tempo. Sua taxa de consumo de vapor por paralelo é de 62,5% da taxa da máquina monobloco. Combinar ambos os bônus resulta em cerca de 50% do consumo total de vapor para a mesma quantidade de material. No entanto, executar mais paralelos ainda aumenta a demanda instantânea de vapor de toda a máquina.

| Propriedade | Estrutura básica | Estrutura de alta pressão |
| --- | --- | --- |
| Níveis de receita aceitos | Receitas comuns de Compressor em LV e inferiores | Receitas comuns de Compressor em LV e inferiores |
| Máximo de paralelos | 8 | 8 |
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
  <ImportStructureLib controller="gregtech:gt.blockmachines:31078" tier={2} />
</GameScene>

A estrutura de alta pressão mantém as mesmas dimensões, posições de escotilha e controlador. Substitua **todos** os Bronze Plated Bricks, Bronze Pipe Casings e Iron Blocks pelos Solid Steel Machine Casings, Steel Pipe Casings e Steel Blocks listados na tabela.

Interrompa o processamento e a entrada de materiais antes de atualizar. Após substituir os componentes, verifique a estrutura novamente e confirme se a máquina exibe o nível de alta pressão antes de restaurar o vapor e a produção.

Alta pressão é o nível estrutural da máquina. Ela ainda usa vapor comum, e o Steam Hatch e os barramentos a vapor existentes podem ser reutilizados. A atualização dobra a velocidade e a taxa de consumo de vapor, mas o máximo continua sendo oito paralelos.

## Automação e Roteamento de Itens

Os Steam Input e Output Buses possuem quatro slots de itens cada. Eles não puxam automaticamente de baús adjacentes nem empurram produtos para eles; colocar um baú ao lado de um barramento não é suficiente para automação.

- **Entrada:** Use funis (hoppers), canos de itens do GT, esteiras (conveyors) ou conduítes de itens para enviar itens para a face frontal do Input Bus.
- **Saída:** Extraia ativamente da face frontal do Output Bus com canos, conduítes ou esteiras e então roteie os produtos para o armazenamento ou próxima máquina.
- **Vapor:** Conecte canos de fluidos da caldeira ao Steam Hatch. Uma Input Hatch comum não pode substituir o Steam Hatch para energia.
- **Fluidos da receita:** Instale uma Input Hatch comum adicional e forneça o fluido correspondente apenas quando a receita do NEI exigir uma entrada de fluido. Produzir Compressed Air Cells não precisa dessa interface.
- **Roteamento:** Defina filtros para blocos de materiais, Compressed Fireclay, Compressed Air Cells e outros produtos para que as células de ar não entrem no armazenamento de materiais e os intermediários que precisam de queima não permaneçam na saída.

Receitas de compressão de blocos frequentemente consomem vários itens de uma vez. Dimensione o buffer de entrada para "entradas por receita × paralelos alvo". Evite encher os slots de entrada com pequenas quantidades de muitos materiais diferentes, deixando quantidade insuficiente de cada um até mesmo para uma única receita.

Input Buses adicionais ampliam o buffer de itens, enquanto Output Buses adicionais ajudam a evitar o congestionamento da saída. Nenhum dos dois aumenta o limite de paralelos. Mantenha pelo menos 14 revestimentos reais ao expandir e não instale um segundo Steam Hatch.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Nova estrutura incompleta | A estrutura tem três blocos de largura, sete blocos de profundidade e três blocos de altura? O controlador está no centro frontal da segunda camada? Os dez Pipe Casings e os seis blocos de metal estão posicionados corretamente? |
| Incompatibilidade de nível da estrutura | Os revestimentos, Pipe Casings e blocos de metal são todos do mesmo nível? Apenas alguns componentes de bronze foram substituídos, ou sobrou algum Iron Block? |
| Steam Hatch ou barramentos ausentes | Há exatamente um Steam Hatch e pelo menos um Steam Input Bus e um Steam Output Bus? Barramentos de itens de máquinas elétricas comuns foram usados por engano? |
| A estrutura falha após adicionar escotilhas | Restam pelo menos 14 revestimentos reais? Algum Pipe Casing ou bloco de metal foi substituído por escotilhas ou barramentos? |
| Entradas presentes, mas nenhuma receita encontrada | O item tem uma receita de Compressor? Há entradas suficientes para uma receita? A receita exige um nível de compressão? Há espaço de saída suficiente? |
| Nível de receita alto demais | A receita exibida no NEI ultrapassa LV? A estrutura de alta pressão também não consegue processar receitas de nível MV ou superior. |
| Empty Cells não se tornam Oxygen Cells | O Compressor produz Compressed Air Cells. Oxigênio e Nitrogênio exigem processamento posterior em outras máquinas. |
| A máquina para apesar de haver vapor na escotilha | O fornecimento contínuo acompanha? Os canos estão restritos ou dividindo vapor com outras máquinas? A contagem atual de paralelos e o nível de alta pressão excedem a capacidade da caldeira? |
| Baú ao lado de um barramento não transfere itens | Barramentos a vapor não puxam nem empurram itens automaticamente. Verifique o equipamento de transferência ativo, a face de conexão, a direção e os filtros. |
| Menos de oito receitas processadas de uma vez | Há entradas suficientes para oito cópias da mesma receita? O limite de paralelos está definido mais baixo? Os slots de saída comportam todos os produtos? |

Para verificações gerais de estrutura e uso de ferramentas, veja [Máquinas Multibloco](./multiblocks_index.md).

## Páginas Relacionadas

- [Wiki do GTNH: Steam Squasher](https://wiki.gtnewhorizons.com/wiki/Steam_Squasher)