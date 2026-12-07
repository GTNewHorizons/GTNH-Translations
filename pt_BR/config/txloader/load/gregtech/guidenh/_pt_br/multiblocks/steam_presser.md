---
item_ids:
- gregtech:gt.blockmachines:31083
bindings:
- {type: "betterquesting", id: "s6AEHSKiQe2XveT_oDZbZg"}
navigation:
  title: Steam Presser
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:31083
  position: -501
---
# Steam Presser
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31083" tier={1} />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:31083" showIcon="left" /> é um Forge Hammer multibloco disponível na Era do Vapor (Steam age). Ele usa vapor para processar minérios e materiais em lotes, substituindo um Steam Forge Hammer monobloco para tarefas como fabricar placas (plates) e Long Rods. Ele pode processar até oito cópias da mesma receita de uma vez.

A máquina possui estruturas básicas de bronze e de alta pressão de aço que compartilham o mesmo controlador. Atualizar para a estrutura de alta pressão aumenta a vazão, mas não eleva o nível máximo da receita.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | Steam; a receita do controlador exige Cast Iron Plates, um Anvil, uma Tumbaga Frame Box e outros materiais |
| Dimensões | Base de 5×5, sete blocos de altura; controlador no centro frontal da segunda camada |
| Energia | Exatamente uma Escotilha de Vapor (Steam Hatch); sem Escotilha de Energia (Energy Hatch) |
| Faixa de receitas | Receitas de Forge Hammer em LV ou inferior, exigindo no máximo 32 EU/t |
| Paralelos | Até oito cópias da mesma receita; a estrutura de alta pressão não aumenta esse limite |
| Bônus de processamento | A estrutura básica funciona a 125% da velocidade de um Steam Forge Hammer monobloco de bronze e a 62,5% de sua taxa de consumo de vapor por paralelo |
| Atualizações e overclocking | A estrutura de alta pressão dobra a velocidade e a taxa de consumo de vapor; sem overclocking de tensão |
| Manutenção e poluição | Sem manutenção, sem poluição e sem necessidade de Escotilha de Silenciador (Muffler Hatch) |

## Fabricação e Construção

As receitas atuais para o controlador, revestimento básico e Steam Hatch são exibidas abaixo. Clique nos itens da tabela para ver as receitas dos outros componentes.

<RecipesFor id="gregtech:gt.blockmachines:31083" />

<RecipesFor id="gregtech:gt.blockcasings:10" />

<RecipesFor id="gregtech:gt.blockmachines:31040" />

### Materiais da Estrutura

As quantidades a seguir pressupõem um Steam Hatch, um Input Bus e um Output Bus. A estrutura básica usa Bronze Plated Bricks, Bronze Pipe Casings e Iron Blocks, enquanto a estrutura de alta pressão usa seus equivalentes de aço. **Todos os três tipos de componentes estruturais devem ser do mesmo nível.**

| Componente | Estrutura básica | Estrutura de alta pressão | Quantidade e posição |
| --- | --- | --- | --- |
| Revestimento (Casing) | <ItemLink id="gregtech:gt.blockcasings:10" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:0" showIcon="left" /> | 39 na configuração básica; podem ser substituídos pelas escotilhas ou barramentos abaixo, mas pelo menos 35 revestimentos reais devem permanecer |
| Pipe Casing | <ItemLink id="gregtech:gt.blockcasings2:12" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:13" showIcon="left" /> | Dois, no centro da sexta e da sétima camadas |
| Bloco de metal | <ItemLink id="minecraft:iron_block" showIcon="left" /> | <ItemLink id="gregtech:gt.blockmetal6:13" showIcon="left" /> | Dois, no centro da quarta e da quinta camadas |
| Controlador | <ItemLink id="gregtech:gt.blockmachines:31083" showIcon="left" /> | Mesmo controlador | Um, no centro frontal da segunda camada |
| Steam Hatch | <ItemLink id="gregtech:gt.blockmachines:31040" showIcon="left" /> | Mesma escotilha | Exatamente um, substituindo um revestimento |
| Input Bus | <ItemLink id="gregtech:gt.blockmachines:31046" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Output Bus | <ItemLink id="gregtech:gt.blockmachines:31047" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Fluid Input Hatch | Por exemplo, <ItemLink id="gregtech:gt.blockmachines:51" showIcon="left" /> | Mesma escotilha | Opcional, substituindo um revestimento; fornece fluidos da receita, como ácidos usados para processar produtos de plantações minerais |

Há 42 posições para revestimentos ou escotilhas. Instalar as três interfaces exigidas deixa 39 revestimentos; adicionar uma Fluid Input Hatch deixa 38. Pelo menos 35 revestimentos reais devem permanecer ao adicionar escotilhas ou barramentos. Escotilhas e barramentos não podem substituir Pipe Casings ou blocos de metal.

### Construção por Camada

Conte as camadas de baixo para cima a partir da base. Escolha primeiro a orientação do controlador e então siga a estrutura interativa ou o holograma camada por camada. **A frente da base se estende um bloco à frente do controlador**, portanto não coloque o controlador na borda mais frontal da base.

| Camada | O que posicionar |
| --- | --- |
| Primeira | Uma base 5×5 com os quatro cantos omitidos, totalizando 21 posições de revestimento |
| Segunda | O controlador e as nove posições de revestimento ao redor mostradas no holograma |
| Terceira | Uma posição de revestimento em cada lado para iniciar os pilares esquerdo e direito |
| Quarta e quinta | Continue ambos os pilares e posicione um Iron Block no centro de cada camada; use Steel Blocks para a estrutura de alta pressão |
| Sexta | Seis posições de revestimento conforme mostrado no holograma, com o primeiro Pipe Casing no centro |
| Sétima | O segundo Pipe Casing diretamente acima do primeiro |

Posições vazias na pré-visualização não precisam ser preenchidas com revestimentos. Posicione o Steam Hatch e os Steam Input e Output Buses em posições inferiores de revestimento para facilitar as conexões de canos. Barramentos de itens de máquinas elétricas comuns não podem substituir as versões a vapor.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O canal mestre tier 1 seleciona a estrutura básica, e o tier 2 seleciona a estrutura de alta pressão. Após a construção assistida, instale as escotilhas e verifique a estrutura.

## Usos da Máquina

O Steam Presser usa o mapa de receitas de Forge Hammer. Ao verificar o NEI, primeiro confirme se o item tem uma receita de Forge Hammer e, em seguida, verifique seu nível, quantidade de entrada e saídas.

| Uso | Receitas comuns e considerações |
| --- | --- |
| Fabricação de placas de metal | Muitos metais iniciais usam três barras (ingots) para fazer duas placas; os paralelos aumentam o número de receitas processadas de uma vez sem alterar a proporção de materiais |
| Fabricação de Long Rods | Materiais elegíveis usam duas Rods para fazer uma Long Rod; verifique o NEI para o material e o nível da receita |
| Britagem de minérios | Processa minérios com receitas correspondentes em Crushed Ore ou gemas; as saídas variam conforme o minério em vez de sempre produzirem o mesmo tipo de item intermediário |
| Finalização do processamento de minérios | Processa Centrifuged Ore elegível em dust; a rota do macerator pode fornecer subprodutos adicionais, então compare primeiro as listas completas de saídas no NEI |
| Processamento de plantações minerais | Usa uma Fluid Input Hatch para processar produtos de colheita do CropsNH com receitas de Forge Hammer em LV ou inferior, produzindo Purified Crushed Ore ou Impure Dust |

A máquina executa apenas a etapa de Forge Hammer. Ela não lava, centrifuga nem funde automaticamente as saídas. Roteie os itens de acordo com seus produtos reais ao montar uma linha de processamento de minérios, para que intermediários que precisem de processamento adicional não sejam enviados direto para uma fornalha.

> [!NOTE]
> O nível de desbloqueio da máquina e seu nível máximo de receita são limites separados. Ela sempre funciona a vapor. Atualizar para a estrutura de alta pressão de aço não habilita receitas de Forge Hammer de nível MV ou superior.

### Produtos de Plantações Minerais

Instalar uma Fluid Input Hatch permite que a máquina processe colheitas de plantações minerais do CropsNH. Por exemplo, Coppon Fiber, Tine Twig e Ferrofern Leaf têm receitas de Forge Hammer em LV que exigem Sulfuric Acid, fornecendo uma fonte contínua de seus respectivos minerais. Outras plantações podem exigir fluidos ou níveis de receita diferentes; verifique cada receita no NEI.

Essas receitas comuns usam um Circuito Programado (Programmed Circuit) para selecionar a saída: a configuração 1 produz Purified Crushed Ore, enquanto a configuração 2 produz Impure Dust. Envie os produtos da colheita para um Steam Input Bus, configure o circuito conforme mostrado no NEI e forneça fluido de receita suficiente através de uma Fluid Input Hatch comum.

O vapor continua entrando pelo Steam Hatch para alimentar a máquina. Ácidos e outros fluidos de receita entram por uma Fluid Input Hatch separada. Ambas as escotilhas são necessárias; uma Input Hatch não pode substituir o Steam Hatch. As exigências de colheita e de fluido de receita aumentam conforme o número de paralelos.

### Primeira Inicialização

1. Verifique a estrutura e confirme que o Steam Hatch, o Steam Input Bus e o Steam Output Bus estão instalados.
2. Conecte o cano de vapor ao Steam Hatch e confirme que o vapor realmente entra nele.
3. Deixe espaço no Output Bus e insira uma pequena quantidade de material, suficiente para pelo menos uma receita. Forneça também quaisquer fluidos exigidos e a configuração de circuito.
4. Inicie a máquina e observe a rota de saída e o buffer de vapor.
5. Aumente as quantidades de entrada e os paralelos após confirmar um fornecimento contínuo de vapor.

## Fornecimento de Vapor e Vazão

O Steam Presser pode processar até oito cópias de **uma mesma receita** de uma vez. Isso não significa que ele possa processar oito itens diferentes em um ciclo. Os paralelos reais também dependem das quantidades de entrada, do espaço de saída e do limite de paralelos definido na interface (GUI).

Por exemplo, se uma receita de placa usa três barras para fazer duas placas, oito paralelos exigem 24 barras e produzem 16 placas em um ciclo. Inserir apenas oito barras não é suficiente para oito paralelos.

A estrutura básica funciona a 125% da velocidade de um Steam Forge Hammer monobloco de bronze, levando cerca de 80% do tempo. Sua taxa de consumo de vapor por paralelo é de 62,5% da taxa da máquina monobloco. Combinar ambos os bônus resulta em cerca de 50% do consumo total de vapor para a mesma quantidade de material. No entanto, executar mais paralelos ainda aumenta a demanda instantânea de vapor de toda a máquina.

| Propriedade | Estrutura básica | Estrutura de alta pressão |
| --- | --- | --- |
| Níveis de receita aceitos | LV e inferiores | LV e inferiores |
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
  <ImportStructureLib controller="gregtech:gt.blockmachines:31083" tier={2} />
</GameScene>

A estrutura de alta pressão mantém as mesmas dimensões, posições de escotilha e controlador. Substitua **todos** os Bronze Plated Bricks, Bronze Pipe Casings e Iron Blocks pelos Solid Steel Machine Casings, Steel Pipe Casings e Steel Blocks listados na tabela. Substituir apenas os revestimentos ou deixar sequer um Iron Block faz a verificação de nível falhar.

Interrompa o processamento e a entrada de materiais antes de atualizar. Após substituir os componentes, verifique a estrutura novamente e confirme se a máquina exibe o nível de alta pressão antes de restaurar o vapor e a produção.

Alta pressão é um nível estrutural, e não um fluido de vapor separado. A máquina ainda usa vapor comum, e o Steam Hatch e os barramentos a vapor existentes podem ser reutilizados. Nenhuma Escotilha de Energia (Energy Hatch) é necessária. A atualização dobra a velocidade e a taxa de consumo de vapor, mas o máximo continua sendo oito paralelos e o limite de nível de receita continua sendo LV.

## Automação e Roteamento de Itens

Os Steam Input e Output Buses possuem quatro slots de itens cada. Eles não puxam automaticamente de baús adjacentes nem empurram produtos para eles; colocar um baú ao lado de um barramento não é suficiente para automação.

- **Entrada:** Use funis (hoppers), canos de itens do GT, esteiras (conveyors) ou conduítes de itens para enviar itens para a face frontal do Input Bus.
- **Saída:** Extraia ativamente da face frontal do Output Bus com canos, conduítes ou esteiras e então roteie os produtos para o armazenamento ou próxima máquina.
- **Vapor:** Conecte canos de fluidos da caldeira ao Steam Hatch. Barramentos de itens não podem receber vapor.
- **Fluidos da receita:** Ao processar plantações minerais ou outras receitas com entradas de fluidos, conecte um cano de fluido separado a uma Input Hatch comum para fornecer os ácidos ou outros fluidos exigidos pelo NEI.
- **Roteamento:** Defina filtros de entrada para produção de placas, produção de Long Rods e processamento de minérios conforme necessário, para que diferentes materiais não preencham todos os quatro slots de entrada. Roteie os produtos minerais para máquinas posteriores de acordo com seus tipos reais de item.

Input Buses adicionais ampliam o buffer de itens, enquanto Output Buses adicionais ajudam a evitar o congestionamento da saída. Nenhum dos dois aumenta o limite de oito paralelos. Mantenha pelo menos 35 revestimentos reais ao adicionar Fluid Input Hatches ou barramentos e não instale um segundo Steam Hatch.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | A base tem 5×5 e a altura é de sete blocos? O controlador está na segunda camada, um bloco atrás da borda mais frontal da base? Os dois Pipe Casings superiores e os dois blocos de metal centrais estão posicionados corretamente? |
| Incompatibilidade de nível da estrutura | Os revestimentos, Pipe Casings e blocos de metal são todos do mesmo nível? Sobrou algum Iron Block ou componente de bronze após a atualização? |
| Steam Hatch ou barramentos ausentes | Há exatamente um Steam Hatch e pelo menos um Steam Input Bus e um Steam Output Bus? Barramentos de itens de máquinas elétricas comuns foram usados por engano? |
| A estrutura falha após adicionar barramentos | Restam pelo menos 35 revestimentos reais? Algum Pipe Casing ou bloco de metal foi substituído por barramentos? |
| Entradas presentes, mas nenhuma receita encontrada | O item tem uma receita de Forge Hammer? Há entradas suficientes para uma receita? Os fluidos exigidos e a configuração de circuito estão fornecidos? Há espaço de saída suficiente? |
| Produtos de plantações minerais não processam | Há uma Fluid Input Hatch comum instalada e abastecida com o ácido ou outro fluido exigido? A configuração de circuito está correta? A receita está em LV ou inferior? |
| Nível de receita alto demais | A receita exibida no NEI ultrapassa LV? A estrutura de alta pressão também não consegue processar receitas de nível MV ou superior. |
| A máquina para apesar de haver vapor na escotilha | O fornecimento contínuo acompanha? Os canos estão restritos ou dividindo vapor com outras máquinas? A contagem atual de paralelos e o nível de alta pressão excedem a capacidade da caldeira? |
| Baú ao lado de um barramento não transfere itens | Barramentos a vapor não puxam nem empurram itens automaticamente. Verifique o equipamento de transferência ativo, a face de conexão, a direção e os filtros. |
| Menos de oito receitas processadas de uma vez | Há materiais suficientes para cópias da mesma receita? O limite de paralelos está definido mais baixo? Os slots de saída comportam todos os produtos? |

Para verificações gerais de estrutura e uso de ferramentas, veja [Máquinas Multibloco](./multiblocks_index.md).

## Referências

- [Wiki do GTNH: Steam Presser](https://wiki.gtnewhorizons.com/wiki/Steam_Presser)