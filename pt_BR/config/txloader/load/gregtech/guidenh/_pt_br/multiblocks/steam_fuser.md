---
item_ids:
- gregtech:gt.blockmachines:31086
bindings:
- {type: "betterquesting", id: "WGhhKERfRTiJXKZEPoRf1Q"}
navigation:
  title: Steam Fuser
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:31086
  position: -501
---
# Steam Fuser
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31086" tier={1} />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:31086" showIcon="left" /> é um Alloy Smelter multibloco disponível na Era do Vapor (Steam age). Ele usa vapor para produzir ligas em lotes e processar receitas elegíveis de moldagem. Como uma melhoria em relação ao Steam Alloy Smelter monobloco, ele pode processar até oito cópias da mesma receita de uma vez, produzindo Bronze, Red Alloy, Brass e outros materiais.

A máquina possui estruturas básicas de bronze e de alta pressão de aço que compartilham o mesmo controlador. Atualizar para a estrutura de alta pressão aumenta a vazão, mas não eleva o nível máximo da receita. A máquina funciona a vapor e não precisa de carvão ou outro combustível, bobinas de aquecimento (heating coils) ou ajuste de temperatura de fornalha.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | Steam; a receita do controlador exige uma Tumbaga Frame Box, Bronze Fluid Pipes, Blast Furnaces e outros materiais |
| Dimensões | Três blocos de largura, quatro blocos de profundidade e três blocos de altura; controlador no centro frontal da segunda camada |
| Energia | Exatamente uma Escotilha de Vapor (Steam Hatch); sem Escotilha de Energia (Energy Hatch) |
| Faixa de receitas | Receitas de Alloy Smelter em LV ou inferior, exigindo no máximo 32 EU/t |
| Interfaces de itens | Pelo menos um Barramento de Entrada a vapor (Steam Input Bus) e um Barramento de Saída a vapor (Steam Output Bus); barramentos de itens de máquinas elétricas comuns não podem substituí-los |
| Interfaces de fluidos | Apenas uma Steam Hatch é necessária para energia; Escotilhas de Entrada e Saída comuns (Input and Output Hatches) não são aceitas |
| Paralelos | Até oito cópias da mesma receita; a estrutura de alta pressão não aumenta esse limite |
| Duração do processamento | Aproximadamente 1,6 vezes a duração exibida no NEI para a estrutura básica, ou 0,8 vezes para alta pressão |
| Atualizações e overclocking | A estrutura de alta pressão dobra a velocidade e a taxa de consumo de vapor; sem overclocking de tensão |
| Manutenção e poluição | Sem manutenção, sem poluição e sem necessidade de Escotilha de Silenciador (Muffler Hatch) |

## Fabricação e Construção

As receitas atuais para o controlador, revestimento básico e Steam Hatch são exibidas abaixo. Clique nos itens da tabela para ver as receitas dos outros componentes.

<RecipesFor id="gregtech:gt.blockmachines:31086" />

<RecipesFor id="gregtech:gt.blockcasings:10" />

<RecipesFor id="gregtech:gt.blockmachines:31040" />

### Materiais da Estrutura

As quantidades a seguir pressupõem um Steam Hatch, um Input Bus e um Output Bus. A estrutura básica usa Bronze Plated Bricks e Bronze Pipe Casings, enquanto a estrutura de alta pressão usa seus equivalentes de aço. **Os revestimentos (casings) e Pipe Casings em uma mesma máquina devem ser todos do mesmo nível.**

| Componente | Estrutura básica | Estrutura de alta pressão | Quantidade e posição |
| --- | --- | --- | --- |
| Revestimento (Casing) | <ItemLink id="gregtech:gt.blockcasings:10" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:0" showIcon="left" /> | 26 na configuração básica; podem ser substituídos pela escotilha ou barramentos abaixo, mas pelo menos 25 revestimentos reais devem permanecer |
| Pipe Casing | <ItemLink id="gregtech:gt.blockcasings2:12" showIcon="left" /> | <ItemLink id="gregtech:gt.blockcasings2:13" showIcon="left" /> | Dois, ao longo do centro da segunda camada, diretamente atrás do controlador |
| Vidro (Glass) | <ItemLink id="minecraft:glass" showIcon="left" /> ou outro vidro suportado | O vidro existente pode ser reutilizado | Quatro: um à esquerda e um à direita de cada Pipe Casing |
| Controlador | <ItemLink id="gregtech:gt.blockmachines:31086" showIcon="left" /> | Mesmo controlador | Um, no centro frontal da segunda camada |
| Steam Hatch | <ItemLink id="gregtech:gt.blockmachines:31040" showIcon="left" /> | Mesma escotilha | Exatamente um, substituindo um revestimento |
| Input Bus | <ItemLink id="gregtech:gt.blockmachines:31046" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |
| Output Bus | <ItemLink id="gregtech:gt.blockmachines:31047" showIcon="left" /> | Mesmo barramento | Pelo menos um, substituindo um revestimento |

A estrutura tem 29 posições para revestimentos ou escotilhas. Instalar as três interfaces exigidas deixa 26 revestimentos. No máximo mais um revestimento pode ser substituído por um Steam Input ou Output Bus adicional; adicionar mais interfaces deixaria menos de 25 revestimentos. Escotilhas e barramentos não podem substituir vidro ou Pipe Casings.

As camadas inferior e superior são planos completos de 3×4. Da frente para trás, a segunda camada consiste em "revestimento, controlador, revestimento", "vidro, cano, vidro", "vidro, cano, vidro" e uma fileira de três revestimentos. Posicione a escotilha e os barramentos nas posições de revestimento.

> [!NOTE]
> Vidro comum (Glass) funciona nesta máquina. Você não precisa obter Boron só porque a projeção mostra Borosilicate Glass. O vidro não precisa corresponder ao nível de bronze ou aço da estrutura e pode ser mantido ao atualizar para alta pressão.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O canal mestre tier 1 seleciona a estrutura básica, e o tier 2 seleciona a estrutura de alta pressão. Após a construção assistida, instale as escotilhas e verifique a estrutura.

## Usos da Máquina

O Steam Fuser usa o **mapa de receitas de Alloy Smelter**, exibido como **Alloy Smelter** no NEI em inglês. Ao verificar o NEI, confirme se a receita pertence ao Alloy Smelter e, em seguida, verifique as formas de entrada, proporções, nível da receita e molde exigido.

| Uso | Receitas comuns e considerações |
| --- | --- |
| Ligas comuns | Copper e Tin fazem Bronze; Copper e Zinc fazem Brass. Use a barra (ingot), dust ou outras formas de entrada exibidas no NEI. |
| Materiais de circuitos e fios | Copper e Redstone fazem Red Alloy; Silver e Electrotine fazem Blue Alloy |
| Outras ligas de baixa tensão | Gold e Silver fazem Electrum, Lead e Antimony fazem Battery Alloy, e Tin e Antimony fazem Soldering Alloy; verifique o NEI para as proporções exatas |
| Processamento de borracha | Raw Rubber Dust e Sulfur Dust fazem Rubber Bars para produtos posteriores de borracha |
| Moldagem | Usa o molde correspondente em receitas elegíveis para fabricar pepitas (nuggets) de metal, barras, engrenagens, revestimentos de itens (item casings) e outras peças; verifique o NEI para o molde e as quantidades de material |

As receitas de ligas produzem diretamente barras de liga, sem misturar primeiro a dust da liga para depois fundi-la. No entanto, a máquina não aceita todas as receitas de Furnace ou Electric Blast Furnace. Use o [Steam Hearth](./steam_hearth.md) para fundição comum e a máquina apropriada para receitas que exijam temperatura de alto-forno ou tensão mais alta.

> [!NOTE]
> A máquina está disponível na Era do Vapor, mas aceita apenas receitas até LV. A estrutura de alta pressão de aço eleva o nível estrutural da máquina. Ela não habilita receitas de MV ou superiores. Verifique o EU/t da receita específica em vez de julgar a compatibilidade apenas pelo nome do material.

### Proporções de Entrada e Produção de Bronze

Uma receita comum de Bronze usa **três Copper Ingots e um Tin Ingot para produzir quatro Bronze Ingots**. Receitas que usam as dusts correspondentes ou uma mistura de barras e dusts também estão disponíveis. Escolha as formas de entrada de acordo com o NEI; não substitua por Tiny Piles of Dust, Small Piles of Dust ou pepitas de metal usando as quantidades de barras.

Nem todas as ligas usam a mesma proporção de entrada. Por exemplo, Red Alloy usa Copper e Redstone, enquanto Soldering Alloy usa Tin e Antimony. Verifique o NEI novamente ao trocar de materiais em vez de reutilizar a proporção do Bronze.

### Moldes e Modelagem de Materiais

Algumas receitas de Alloy Smelter exigem um molde. Coloque o molde especificado no NEI e o material juntos no Steam Input Bus. Moldes marcados como não consumidos pela receita permanecem disponíveis para reutilização; oito paralelos não exigem oito moldes.

Moldes de Alloy Smelter e Extruder Shapes são itens diferentes. Mesmo que seus ícones ou formatos de destino pareçam semelhantes, use o molde especificado pela receita do Alloy Smelter. Um molde apenas modela os materiais aceitos por aquela receita; ele não permite que a máquina processe receitas de tensão mais alta.

Para produção contínua de uma peça, reserve um slot de entrada para o molde e configure o equipamento de transferência para reabastecer apenas os materiais consumidos. Antes de trocar de molde, interrompa o fornecimento de materiais, aguarde a operação atual terminar e limpe as entradas restantes para evitar executar outra receita de moldagem.

### Primeira Inicialização

1. Verifique a estrutura e confirme que o Steam Hatch, o Steam Input Bus e o Steam Output Bus estão instalados.
2. Conecte o cano de vapor ao Steam Hatch e confirme que o vapor realmente entra nele.
3. Verifique as formas de entrada, proporções e nível da receita no NEI; insira o molde correspondente, se exigido.
4. Deixe espaço para a saída e inicie a máquina com uma pequena quantidade de material.
5. Observe as proporções de entrada, o buffer de vapor e a rota de saída. Aumente os paralelos após confirmar um fornecimento contínuo de vapor.

## Fornecimento de Vapor e Vazão

O Steam Fuser pode processar até oito cópias de **uma mesma receita** de uma vez. Isso não significa que ele possa executar oito receitas de ligas diferentes em um ciclo, nem que um ciclo consuma apenas oito itens. Os paralelos reais também dependem da quantidade de cada entrada, do espaço de saída e do limite de paralelos definido na interface (GUI).

A estrutura básica leva aproximadamente 1,6 vezes a duração da receita exibida no NEI, enquanto a estrutura de alta pressão leva aproximadamente 0,8 vezes. Por exemplo, uma receita de Bronze exibida como dez segundos leva cerca de 16 segundos na estrutura básica ou oito segundos em alta pressão. Com oito paralelos, esse ciclo produz 32 Bronze Ingots; sua duração não é dividida por oito novamente.

| Propriedade | Estrutura básica | Estrutura de alta pressão |
| --- | --- | --- |
| Níveis de receita aceitos | LV e inferiores | LV e inferiores |
| Máximo de paralelos | 8 | 8 |
| Duração do processamento em relação ao NEI | Aproximadamente 1,6× | Aproximadamente 0,8× |
| Taxa de consumo de vapor para a mesma receita e contagem de paralelos | 1× | 2× |
| Consumo total de vapor por receita | Base | Aproximadamente o mesmo da estrutura básica |
| Entradas e saídas por receita | Conforme exibido no NEI | Igual à estrutura básica |

A estrutura básica funciona a 125% da velocidade de um Steam Alloy Smelter monobloco de bronze e a 62,5% de sua taxa de consumo de vapor por paralelo. Seu consumo total de vapor para a mesma receita é de aproximadamente 50% do consumo da máquina monobloco. No entanto, executar mais paralelos ainda aumenta a taxa de consumo de vapor de toda a máquina, portanto um suprimento dimensionado para uma máquina monobloco não é suficiente para produção com paralelos máximos.

A atualização para alta pressão aumenta a velocidade e a taxa de consumo de vapor em conjunto. Ela melhora principalmente a vazão, com aproximadamente o mesmo consumo total de vapor por receita que a estrutura básica. A duração real e o consumo de vapor também são afetados pelo arredondamento de ticks e números inteiros.

O Steam Hatch armazena em buffer 64.000 L de vapor, mas isso cobre apenas faltas temporárias e não substitui a produção contínuas das caldeiras. Dimensione as caldeiras e os canos para a **taxa de consumo de vapor durante o processamento**. Quando várias máquinas compartilham um cano, considere também a vazão real que chega a cada máquina.

Use o Waila para verificar a taxa de consumo de vapor em operação e observe se o buffer continua caindo durante o processamento contínuo. Se um valor for exibido em L/t, multiplique por 20 para obter L/s a 20 TPS normais. Use unidades compatíveis ao comparar a vazão dos canos. Se o fornecimento de vapor for insuficiente, reduza o limite de paralelos na interface (GUI) e depois aumente a produção das caldeiras ou melhore a tubulação.

> [!WARNING]
> Ficar sem vapor durante o processamento aborta a operação atual, e os materiais já consumidos não são devolvidos. Verifique a produção de vapor e a vazão dos canos antes de atualizar para alta pressão ou aumentar o limite de paralelos.

## Atualizando para Alta Pressão

<GameScene interactive={true} wrap="square" align="right" width="320" height="280">
  <ImportStructureLib controller="gregtech:gt.blockmachines:31086" tier={2} />
</GameScene>

A estrutura de alta pressão mantém as mesmas dimensões, posições de escotilha e controlador. Substitua **todos** os Bronze Plated Bricks e Bronze Pipe Casings pelos Solid Steel Machine Casings e Steel Pipe Casings listados na tabela. O vidro, o Steam Hatch e os barramentos a vapor existentes podem ser reutilizados.

Interrompa o processamento e a entrada de materiais antes de atualizar. Após substituir os componentes, verifique a estrutura novamente e confirme se a máquina exibe o nível de alta pressão antes de restaurar o vapor, os materiais e a produção.

Alta pressão é o nível estrutural da máquina. Ela ainda usa vapor comum. A atualização dobra a velocidade e a taxa de consumo de vapor, mas o máximo continua sendo oito paralelos, e receitas de MV ou superiores não são desbloqueadas.

## Automação e Roteamento de Itens

Os Steam Input e Output Buses possuem quatro slots de itens cada. Eles não puxam automaticamente de baús adjacentes nem empurram produtos para eles; colocar um baú ao lado de um barramento não é suficiente para automação.

- **Entrada:** Use funis (hoppers), canos de itens do GT, esteiras (conveyors) ou conduítes de itens para enviar materiais para a face frontal do Input Bus. Reserve slots para cada entrada e reabasteça-os de acordo com a proporção da receita.
- **Moldes:** Mantenha o molde correspondente para receitas que o exijam. Impeça que o equipamento de extração remova o molde e use filtros de entrada para evitar inserir o molde errado.
- **Saída:** Extraia ativamente da face frontal do Output Bus com canos, conduítes ou esteiras e então roteie os produtos para o armazenamento de ligas, produção de placas ou outro processamento.
- **Vapor:** Conecte canos de fluidos da caldeira ao Steam Hatch. Uma Input Hatch comum não pode substituir o Steam Hatch para energia.
- **Troca de receitas:** Interrompa o fornecimento de materiais e aguarde a operação atual terminar antes de limpar entradas restantes e moldes. Evite preencher o barramento com pequenas quantidades de materiais para receitas diferentes ou combiná-los em uma liga indesejada.

A configuração básica permite no máximo um Steam Input ou Output Bus adicional. Escolha entre mais buffer de entrada ou de saída conforme o local onde ocorre congestionamento. Barramentos adicionais não aumentam o limite de paralelos, pelo menos 25 revestimentos reais devem permanecer e um segundo Steam Hatch não pode ser instalado.

> [!WARNING]
> Defina o descarte (voiding) como "Void Nothing" na interface (GUI) quando todos os produtos precisarem ser coletados. Desobstrua o congestionamento na saída quando o Output Bus ou o armazenamento estiver cheio para evitar perder ligas e peças moldadas devido ao descarte ativado.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | A estrutura tem três blocos de largura, quatro blocos de profundidade e três blocos de altura? O controlador está no centro frontal da segunda camada? Os dois Pipe Casings e os quatro blocos de vidro estão posicionados corretamente? |
| Incompatibilidade de nível da estrutura | Os revestimentos e Pipe Casings são todos do mesmo nível? Apenas alguns componentes de bronze foram substituídos? |
| Posições de vidro falham na verificação | Blocos de vidro suportados, como Glass comum, estão sendo usados? Vidraças (Glass Panes) ou blocos decorativos não suportados foram usados por engano? |
| Steam Hatch ou barramentos ausentes | Há exatamente um Steam Hatch e pelo menos um Steam Input Bus e Output Bus? Barramentos de itens de máquinas elétricas comuns foram usados por engano? |
| A estrutura falha após adicionar interfaces | Restam pelo menos 25 revestimentos reais? Algum vidro ou Pipe Casing foi substituído por escotilhas? Input ou Output Hatches comuns foram adicionadas por engano? |
| Entradas presentes, mas nenhuma receita encontrada | A receita é de Alloy Smelter? As formas e proporções de entrada correspondem ao NEI? O molde está correto? Há espaço de saída suficiente? |
| Cobre presente, mas a produção de Bronze para | Há Tin suficiente, ou o Copper está preenchendo todos os slots de entrada e bloqueando o Tin? Copper Nuggets, Tiny Piles of Copper Dust ou outras formas de entrada foram usadas por engano? |
| Molde inserido, mas nenhuma modelagem ocorre | Uma Extruder Shape foi usada por engano? O NEI mostra uma receita de moldagem para aquele material? Os requisitos de quantidade de material e nível da receita são atendidos? |
| Nível de receita alto demais | A receita exibida no NEI ultrapassa LV? A estrutura de alta pressão também não consegue processar receitas de MV ou superiores. |
| A máquina para apesar de haver vapor na escotilha | O fornecimento contínuo acompanha? Os canos estão restritos ou dividindo vapor com outras máquinas? A contagem atual de paralelos e o nível de alta pressão excedem a capacidade da caldeira? |
| Baú ao lado de um barramento não transfere itens | Barramentos a vapor não puxam nem empurram itens automaticamente. Verifique o equipamento de transferência ativo, a face de conexão, a direção e os filtros. |
| Menos de oito receitas processadas de uma vez | Há quantidade suficiente de cada entrada para oito cópias da mesma receita? O limite de paralelos está definido mais baixo? O Output Bus comporta todos os produtos? |

Para verificações gerais de estrutura e uso de ferramentas, veja [Máquinas Multibloco](./multiblocks_index.md).

## Páginas Relacionadas

- [Wiki do GTNH: Steam Fuser](https://wiki.gtnewhorizons.com/wiki/Steam_Fuser)