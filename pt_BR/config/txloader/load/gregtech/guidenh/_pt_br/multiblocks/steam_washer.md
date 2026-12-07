---
item_ids:
- gregtech:gt.blockmachines:31082
navigation:
  title: Steam Purifier
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:31082
  position: 6
quest_ids:
- zorY0c3BQuqLJp7ThOLG-g
---

# Steam Purifier

<GameScene interactive={true} wrap="square" align="right" width="320" height="280">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31082" tier={1} />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:31082" showIcon="left" /> é um multibloco lavador de minérios disponível na Era do Vapor (Steam age). Ele usa vapor e água para processar minerais em lotes e pode processar até oito cópias da mesma receita de uma vez. Seus modos **Ore Washer** e **Simple Washer** permitem escolher entre coletar subprodutos ou lavar rapidamente.

A máquina possui estruturas básicas de bronze e de alta pressão de aço que compartilham o mesmo controlador. Ela torna a lavagem de Crushed Ores disponível na Era do Vapor, enquanto o modo Simple Washer também pode lavar rapidamente Impure Dusts e Purified Dusts elegíveis. Atualizar para a estrutura de alta pressão aumenta a vazão, mas não eleva o nível máximo da receita.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | Steam; a receita do controlador exige Cast Iron Plates, Tin Rotors, uma Tumbaga Frame Box e outros materiais |
| Dimensões | Nove blocos de largura, cinco blocos de profundidade e seis blocos de altura; controlador no centro frontal da segunda camada do cubo menor |
| Energia | Exatamente uma Escotilha de Vapor (Steam Hatch); sem Escotilha de Energia (Energy Hatch) |
| Faixa de receitas | Receitas de Ore Washer ou Simple Dust Washer em LV ou inferior, exigindo no máximo 32 EU/t |
| Entradas e saídas | Barramentos de Entrada a vapor (Steam Input Buses) aceitam itens, Escotilhas de Entrada (Input Hatches) aceitam a água da receita e Barramentos de Saída a vapor (Steam Output Buses) enviam itens para fora |
| Modos de operação | Inicia por padrão no modo Ore Washer; alterne para o modo Simple Washer com uma chave de fenda (screwdriver) ou pela interface (GUI) |
| Paralelos | Até oito cópias da mesma receita; a estrutura de alta pressão não aumenta esse limite |
| Duração do processamento | Aproximadamente 1,6× a duração exibida no NEI para a estrutura básica, ou 0,8× para a estrutura de alta pressão |
| Atualizações e overclocking | A estrutura de alta pressão dobra a velocidade e a taxa de consumo de vapor; sem overclocking de tensão |
| Manutenção e poluição | Sem manutenção, sem poluição e sem necessidade de Escotilha de Silenciador (Muffler Hatch) |

## Fabricação e Construção

As receitas atuais para o controlador, revestimento básico e Steam Hatch são exibidas abaixo. Clique nos itens da tabela para ver as receitas dos outros componentes.

<RecipesFor id="gregtech:gt.blockmachines:31082" />

<RecipesFor id="gregtech:gt.blockcasings:10" />

<RecipesFor id="gregtech:gt.blockmachines:31040" />

### Materiais da Estrutura

A configuração a seguir usa um Steam Hatch, um Input Bus, um Output Bus e um Input Hatch. A estrutura básica usa componentes de bronze, enquanto a estrutura de alta pressão usa seus equivalentes de aço. **Os revestimentos (casings), Gear Box Casings e Pipe Casings em uma mesma máquina devem ser todos do mesmo nível.**

| Componente | Estrutura básica | Estrutura de alta pressão | Quantidade e posição |
| --- | --- | --- | --- |
| Revestimento (Casing) | <ItemLink id="gregtech:gt.blockcasings:10" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:0" showIcon="left" /> | 59 na configuração descrita acima; podem ser substituídos pelas escotilhas ou barramentos abaixo, mas pelo menos 55 revestimentos reais devem permanecer |
| Gear Box Casing | <ItemLink id="gregtech:gt.blockcasings2:2" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:3" showIcon="left" /> | Oito, na base do tanque ao redor do revestimento central |
| Pipe Casing | <ItemLink id="gregtech:gt.blockcasings2:12" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:13" showIcon="left" /> | 12, formando os canos dentro do tanque e os canos de conexão acima |
| Vidro (Glass) | Por exemplo, <ItemLink id="minecraft:glass" showIcon="left" /> | O vidro existente pode ser reutilizado | 24, formando duas camadas das paredes do tanque; use blocos de vidro aceitos pelo holograma |
| Controlador | <ItemLink id="gregtech:gt.blockmachines:31082" showIcon="left" /> | Mesmo controlador | Um, no centro frontal da segunda camada do cubo menor |
| Steam Hatch | <ItemLink id="gregtech:gt.blockmachines:31040" showIcon="left" /> | Mesma escotilha | Exatamente um, substituindo um revestimento |
| Input Bus | <ItemLink id="gregtech:gt.blockmachines:31046" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Output Bus | <ItemLink id="gregtech:gt.blockmachines:31047" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Input Hatch | Por exemplo, <ItemLink id="gregtech:gt.blockmachines:51" showIcon="left" /> | Mesma escotilha | Pelo menos um, substituindo um revestimento, para fornecer água |

A estrutura tem 63 posições para revestimentos ou escotilhas. Instalar as quatro interfaces listadas acima deixa 59 revestimentos. Adicionar Input Hatches ou barramentos reduz a contagem de revestimentos de acordo, mas pelo menos 55 revestimentos reais devem permanecer. Escotilhas e barramentos não podem substituir Gear Box Casings, Pipe Casings ou vidro.

Conte as camadas de baixo para cima a partir da base. A estrutura consiste em um cubo menor, um tanque de vidro ao lado dele e canos acima. O controlador não fica no centro de toda a estrutura, que tem nove blocos de largura. Siga a estrutura interativa ou o holograma. O controlador só pode ficar voltado horizontalmente, e a estrutura não pode ser girada em torno de sua face frontal; posições vazias no holograma não precisam ser preenchidas.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O canal mestre tier 1 seleciona a estrutura básica, e o tier 2 seleciona a estrutura de alta pressão. Após a construção assistida, instale as escotilhas e verifique a estrutura.

### Água do Tanque e Água da Receita

Vapor, água no tanque da estrutura e água da receita têm finalidades diferentes:

| Localização | Finalidade |
| --- | --- |
| Steam Hatch | Recebe o vapor produzido por uma caldeira externa para alimentar a máquina |
| Input Hatch | Recebe Water comum ou a Distilled Water exigida pela receita; cada receita consome sua água daqui |
| Tanque da estrutura | Oito posições de água ao redor do Pipe Casing central na segunda camada; coloque fontes de água manualmente ou deixe a máquina preenchê-las |

Mantenha o Pipe Casing no centro do tanque. As oito posições ao redor podem inicialmente ser deixadas vazias. Ao verificar o tanque, a máquina pega **1.000 L de Water comum** por vez das Input Hatches para posicionar um bloco de fonte de água. Se todas as oito posições estiverem vazias, o preenchimento inicial consome até **8.000 L adicionais de Water comum**. Isso é separado da água da receita do ciclo atual, portanto forneça buffer suficiente antes de iniciar.

Você também pode usar baldes de água para preencher todas as oito posições manualmente. **A água colocada no tanque não substitui a água da receita nas Input Hatches.** Continue abastecendo as Input Hatches depois que o tanque estiver preenchido. A água do tanque não é consumida a cada receita, mas se uma fonte for removida, a máquina tentará reabastecê-la durante uma verificação posterior. A verificação da estrutura aceita fontes de água ou ar; água corrente não pode substituir blocos de fonte.

O modo Ore Washer inclui receitas com Distilled Water, mas o preenchimento automático de um tanque vazio usa apenas **Water comum**. Antes de lavar com Distilled Water, preencha o tanque com baldes ou instale uma Input Hatch extra contendo Water comum para o preenchimento automático.

## Usos da Máquina

### Dois Modos de Lavagem

<kbd>Clique com o botão direito</kbd> no controlador com uma <ItemLink id="gregtech:gt.metatool.01:22" showIcon="left" /> ou clique no botão de modo na interface (GUI) para alternar entre os modos Ore Washer e Simple Washer.

| Propriedade | Modo Ore Washer | Modo Simple Washer |
| --- | --- | --- |
| Mapa de receitas | Receitas de Ore Washer no NEI | Receitas de Simple Dust Washer no NEI |
| Entradas comuns | Crushed Ores e outros intermediários minerais elegíveis | Crushed Ores, Impure Dusts e Purified Dusts elegíveis |
| Saídas principais comuns | Crushed Ores tornam-se Purified Crushed Ores | Crushed Ores tornam-se Purified Crushed Ores; Impure Dusts e Purified Dusts tornam-se dusts comuns |
| Subprodutos | Coleta Stone Dust e subprodutos minerais listados na receita; algumas saídas dependem de chance | Produz apenas o produto principal limpo, sem subprodutos de lavagem de minério ou centrifugação |
| Água típica por receita | 1.000 L de Water comum ou 200 L de Distilled Water; confira a receita correspondente no NEI | 100 L de Water comum |
| Duração típica exibida no NEI | 25 segundos com Water comum ou 15 segundos com Distilled Water; receitas individuais podem variar | Cinco ticks, ou 0,25 segundos a 20 TPS normais |

Escolha o modo Ore Washer quando precisar de subprodutos minerais e deixe espaço de saída para cada produto. Escolha o modo Simple Washer quando precisar apenas do produto principal rapidamente. A lavagem simples é rápida e usa pouca água, tornando-a adequada para processar em massa materiais cujos subprodutos você decidiu ignorar.

Para Impure Dusts e Purified Dusts, confira também as receitas do [Steam Separator](./steam_centrifuge.md). A centrifugação frequentemente consegue recuperar subprodutos correspondentes enquanto produz dust comum, enquanto a lavagem simples ignora esses subprodutos. Escolha a rota de processamento usando as receitas do mineral específico no NEI.

> [!WARNING]
> O modo Simple Washer não produz os subprodutos da lavagem normal de minérios ou da centrifugação. Voltar para o modo Ore Washer não recupera esses subprodutos de itens já processados no modo Simple Washer. Verifique o modo atual antes de processar minerais cujos subprodutos você precisa.

### Rotas de Processamento de Minerais

Lavar Crushed Ore geralmente produz **Purified Crushed Ore**, em vez de dust comum pronto para toda receita de fabricação. Escolha as etapas seguintes de moagem, centrifugação ou outro processamento no NEI e roteie os itens pelo nome e pela forma.

- **Manter subprodutos:** Envie Crushed Ore para o modo Ore Washer, colete Purified Crushed Ore, Stone Dust e subprodutos minerais separadamente e então organize o processamento seguinte.
- **Lavar rapidamente:** Envie Crushed Ore elegível para o modo Simple Washer e colete apenas Purified Crushed Ore.
- **Purificar rapidamente dusts de minério:** Envie Impure Dust ou Purified Dust elegível para o modo Simple Washer para obter dust comum. Use centrifugação em vez disso se precisar dos subprodutos correspondentes.

Nem todo material ou forma de mineral tem uma receita de Simple Dust Washer. Purified Crushed Ore e Purified Dust são itens diferentes. Um item ter "Purified" no nome não significa que ele possa ser processado novamente no modo Simple Washer.

### Primeira Inicialização

1. Verifique a estrutura e confirme que o Steam Hatch, o Steam Input Bus, o Steam Output Bus e a Input Hatch estão instalados.
2. Use linhas separadas para fornecer vapor ao Steam Hatch e água à Input Hatch. Se o tanque estiver vazio, forneça primeiro Water comum suficiente para o preenchimento automático.
3. Selecione o modo desejado e confira o mapa de receitas correspondente, a forma de entrada, o tipo de água e todas as saídas no NEI.
4. Deixe espaço para cada saída, comece com uma pequena quantidade de material e observe o tanque, as saídas, o buffer de vapor e o conteúdo da Input Hatch.
5. Aumente as quantidades de entrada e os paralelos após confirmar o fornecimento contínuo de vapor e água e a coleta das saídas.

> [!NOTE]
> Na versão atual, a máquina pode exibir brevemente "No Water" durante sua primeira inicialização ou em uma verificação periódica do tanque. Após a verificação, ela tentará novamente na próxima checagem de receita. Confirme a água na Input Hatch e os blocos de fonte no tanque, depois aguarde e observe. Se ainda não conseguir funcionar, use a seção de solução de problemas abaixo.

## Fornecimento de Vapor, Fornecimento de Água e Vazão

O Steam Purifier pode processar até oito cópias de **uma mesma receita** de uma vez. Isso não significa que ele possa processar oito minerais diferentes em um ciclo. Os paralelos reais também dependem das quantidades de entrada, da água da receita, do espaço de saída e do limite de paralelos definido na interface (GUI).

A estrutura básica leva aproximadamente 1,6× a duração da receita exibida no NEI, enquanto a estrutura de alta pressão leva aproximadamente 0,8×. Uma receita típica de lavagem com Water comum exibida como 25 segundos leva cerca de 40 segundos na estrutura básica ou 20 segundos na estrutura de alta pressão. Uma receita de Simple Dust Washer exibida como cinco ticks leva cerca de oito ticks na estrutura básica ou quatro ticks na estrutura de alta pressão. A vazão contínua real também depende das checagens de receita, do fornecimento de entrada e do tratamento das saídas.

| Propriedade | Estrutura básica | Estrutura de alta pressão |
| --- | --- | --- |
| Níveis de receita aceitos | LV e inferiores | LV e inferiores |
| Máximo de paralelos | 8 | 8 |
| Duração do processamento em relação ao NEI | Aproximadamente 1,6× | Aproximadamente 0,8× |
| Taxa de consumo de vapor para a mesma receita e contagem de paralelos | 1× | 2× |
| Consumo total de vapor por receita | Base | Aproximadamente o mesmo da estrutura básica |
| Água por receita | Conforme especificado na receita do NEI | Igual à estrutura básica |

Os paralelos aumentam o número de receitas processadas em um ciclo sem dividir a duração do ciclo pela contagem de paralelos. Em oito paralelos, um ciclo típico de lavagem com Water comum exige **8.000 L de Water**, um ciclo com Distilled Water exige **1.600 L de Distilled Water** e um ciclo de lavagem simples exige **800 L de Water**. Se o tanque ainda precisar de preenchimento automático na inicialização, forneça Water comum adicional separadamente para isso.

O modo Simple Washer usa pouca água por receita, mas processa rápido, então o buffer da Input Hatch e os canos de água ainda podem se tornar gargalos. A atualização para alta pressão não reduz a água por receita. Com a velocidade dobrada, a produção contínua também exige uma taxa maior de fornecimento de água.

O Steam Hatch armazena em buffer 64.000 L de vapor, mas isso cobre apenas faltas temporárias e não substitui a produção contínua das caldeiras. Dimensione as caldeiras e os canos para a **taxa de consumo de vapor durante o processamento** e observe também se o fornecimento de água da Input Hatch acompanha.

Use o Waila para verificar a taxa de consumo de vapor em operação e observe se o buffer continua caindo durante o processamento contínuo. Se um valor for exibido em L/t, multiplique por 20 para obter L/s a 20 TPS normais. Use unidades compatíveis ao comparar a vazão dos canos. Se o fornecimento de vapor ou água for insuficiente, reduza o limite de paralelos na interface (GUI) e depois aumente a produção das caldeiras ou melhore a tubulação.

> [!WARNING]
> Ficar sem vapor durante o processamento aborta a operação atual, e os materiais já consumidos não são devolvidos. Verifique a produção de vapor e a vazão dos canos antes de atualizar para alta pressão ou aumentar o limite de paralelos.

## Atualizando para Alta Pressão

<GameScene interactive={true} wrap="square" align="right" width="320" height="280">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31082" tier={2} />
</GameScene>

A estrutura de alta pressão mantém as mesmas dimensões, posições de escotilha e controlador. Substitua **todos** os Bronze Plated Bricks, Bronze Gear Box Casings e Bronze Pipe Casings pelos Solid Steel Machine Casings, Steel Gear Box Casings e Steel Pipe Casings listados na tabela. O vidro não participa da verificação de nível entre bronze e aço, então o vidro comum existente pode ser reutilizado.

Interrompa o processamento e a entrada de materiais antes de atualizar. Após substituir os componentes, verifique a estrutura novamente e confirme se a máquina exibe o nível de alta pressão antes de restaurar o vapor, a água e a produção.

Alta pressão é o nível estrutural da máquina. Ela ainda usa vapor comum, e o Steam Hatch, os barramentos a vapor e as Input Hatches existentes podem ser reutilizados. A atualização dobra a velocidade e a taxa de consumo de vapor, mas o máximo continua sendo oito paralelos, e receitas de nível MV ou superior continuam indisponíveis.

## Automação e Roteamento de Saídas

Os Steam Input e Output Buses possuem quatro slots de itens cada. Eles não puxam automaticamente de baús adjacentes nem empurram produtos para eles; colocar um baú ao lado de um barramento não é suficiente para automação.

- **Entrada:** Use funis (hoppers), canos de itens do GT, esteiras (conveyors) ou conduítes de itens para enviar minerais para a face frontal do Input Bus. Filtre por formas como Crushed Ore, Impure Dust e Purified Dust.
- **Saída:** Extraia ativamente da face frontal do Output Bus com canos, conduítes ou esteiras e então roteie os produtos para o armazenamento principal, armazenamento de subprodutos ou próxima máquina.
- **Vapor e água:** Use linhas separadas, conectando vapor ao Steam Hatch e água às Input Hatches. Organize buffers e interfaces separadas para lavar com Distilled Water e preencher o tanque com Water comum.
- **Subprodutos:** No modo Ore Washer, trate Stone Dust e os subprodutos minerais além da saída principal. Filtrar apenas a saída principal fará outros itens acumularem no barramento.
- **Trocas de modo:** Interrompa a entrada de materiais e aguarde a operação atual terminar. Verifique o modo e as entradas restantes antes de retomar a transferência, para que os materiais seguintes não sejam processados pela outra rota sem intenção.

Receitas de lavagem de minério podem produzir vários itens diferentes ao mesmo tempo. Um único Output Bus com quatro slots pode não comportar todos os produtos durante o processamento contínuo. Output Buses adicionais ampliam o espaço de saída, mas não aumentam o limite de paralelos. Mantenha pelo menos 55 revestimentos reais ao adicionar escotilhas ou barramentos e não instale um segundo Steam Hatch.

> [!WARNING]
> Para coletar todos os subprodutos, defina o modo de descarte (voiding mode) na interface (GUI) como "Do Not Void" e forneça espaço para cada saída. Se o descarte de itens estiver ativado, produtos principais ou subprodutos podem ser descartados quando a saída estiver bloqueada.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | A estrutura tem nove blocos de largura, cinco de profundidade e seis de altura? O controlador está no centro frontal da segunda camada do cubo menor? Os canos, Gear Box Casings, vidro e posições de água estão dispostos como no holograma? |
| Incompatibilidade de nível da estrutura | Os revestimentos, Gear Box Casings e Pipe Casings são todos do mesmo nível? Apenas alguns componentes de bronze foram substituídos? |
| Escotilha ou barramento ausente | Há exatamente um Steam Hatch e pelo menos um Steam Input Bus, Steam Output Bus e Input Hatch? Barramentos de itens de máquinas elétricas comuns foram usados por engano? |
| A estrutura falha após adicionar escotilhas | Restam pelo menos 55 revestimentos reais? Vidro, Gear Box Casings ou Pipe Casings foram substituídos por escotilhas? |
| O tanque não preenche automaticamente | Há Water comum na Input Hatch? Cada posição de água vazia exige 1.000 L. Distilled Water sozinha não preenche o tanque automaticamente; você também pode posicionar blocos de fonte com baldes. |
| O tanque tem água, mas o processamento não inicia | A Input Hatch ainda contém a água exigida pela receita? A água do tanque não substitui a água da receita. Existem apenas blocos de água corrente em vez de fontes? |
| Mensagem breve de "No Water" | A máquina pode estar realizando sua verificação inicial ou periódica do tanque. Confirme as quantidades de água e aguarde a próxima checagem de receita. Se ainda não funcionar, verifique o modo, a receita e a estrutura. |
| Minerais presentes, mas nenhuma receita encontrada | O modo Ore Washer ou Simple Washer correto está selecionado? Existe uma receita correspondente? Purified Crushed Ore e Purified Dust foram confundidos? O tipo de água de entrada está correto? |
| Nível de receita alto demais | A receita exibida no NEI ultrapassa LV? A estrutura de alta pressão também não consegue processar receitas de nível MV ou superior. |
| Sem Stone Dust ou subprodutos minerais | O modo Simple Washer está selecionado? Os subprodutos dependem de chance? O descarte de itens (item voiding) está ativado? Os canos já os extraíram? |
| Espaço de saída insuficiente | Há espaço para cada saída? Um único Output Bus de quatro slots é insuficiente? Stone Dust ou subprodutos ficaram no barramento? |
| Apenas paralelos baixos ou esperas frequentes | As quantidades de entrada, a água da Input Hatch e o espaço de saída são suficientes? O fornecimento de água acompanha o modo Simple Washer? O limite de paralelos na GUI está baixo demais? |
| A máquina para apesar de haver vapor na escotilha | O fornecimento contínuo acompanha? Os canos estão restritos ou dividindo vapor com outras máquinas? A contagem atual de paralelos e o nível de alta pressão excedem a capacidade da caldeira? |
| Baú ao lado de um barramento não transfere itens | Barramentos a vapor não puxam nem empurram itens automaticamente. Verifique o equipamento de transferência ativo, a face de conexão, a direção e os filtros. |

Para verificações gerais de estrutura e uso de ferramentas, veja [Máquinas Multibloco](./multiblocks_index.md).

## Páginas Relacionadas

- [Wiki Chinesa do GTNH: Steam Purifier](https://gtnh.huijiwiki.com/wiki/大型蒸汽洗矿厂)