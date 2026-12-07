---
item_ids:
- gregtech:gt.blockmachines:1000
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAATQ=="}
navigation:
  title: Electric Blast Furnace
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:1000
  position: -1001
---
# Electric Blast Furnace
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:1000" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" /> (Electric Blast Furnace, abreviado como EBF) é um multibloco de processamento disponível em LV. Eletricidade e Heating Coils permitem que ele atinja temperaturas que uma Bricked Blast Furnace não consegue. Seu primeiro grande uso costuma ser a produção de alumínio; depois, ele lida com vários metais e outros materiais que exigem processamento em alta temperatura.

O EBF costuma ser o primeiro **multibloco elétrico do GT** de um novo jogador e um passo importante rumo aos materiais de MV. Construí-lo reúne requisitos de estrutura, interfaces de itens e fluidos, manutenção e energia contínua. A experiência de fazer o primeiro EBF funcionar de forma confiável se aplica a muitos multiblocos posteriores.

O nível em que você obtém o controlador é separado da energia exigida por suas receitas. Embora suas primeiras Energy Hatches sejam LV, receitas comuns de alumínio exigem energia MV. Duas LV Energy Hatches e uma fonte de energia suficiente permitem que um EBF inicial execute essas receitas.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | LV; duas LV Energy Hatches costumam fornecer a energia para receitas iniciais de MV |
| Tamanho da estrutura | 3×3×4; o centro de cada uma das duas camadas intermediárias é ar |
| Energia | Suporta múltiplas Energy Hatches normais; não suporta Multi-Amp Energy Hatches nem Laser Target Hatches |
| Overclocking e paralelos | Normalmente usa overclocks comuns; calor excedente suficiente converte alguns em overclocks perfeitos; sem bônus adicional de paralelo |
| Bônus de processamento | A cada 900 K acima do requisito da receita, multiplica o consumo de energia por 95%; a cada 1800 K, permite um overclock perfeito |
| Manutenção e poluição | Exige manutenção e uma Muffler Hatch; a poluição base é 400 gibbl/s, com emissões reais reduzidas pelo nível da Muffler Hatch |

Para uma primeira construção, comece com **Cupronickel Coils, duas LV Energy Hatches, cabos curtos e um pequeno lote de ingredientes de alumínio**. Formar a estrutura é apenas o primeiro passo: receita, temperatura, espaço de saída e fornecimento contínuo de energia precisam estar adequados antes que o processamento possa terminar com sucesso.

## Fabricação e Construção

### Entendendo o Controlador e as Interfaces

O controlador exibe o status da máquina, verifica a estrutura e fornece controles. Itens, fluidos e energia entram pelos componentes abaixo. Barramentos (buses) e escotilhas (hatches) só passam a fazer parte do EBF quando instalados em posições válidas da estrutura.

| Componente | Finalidade |
| --- | --- |
| Input Bus | Armazena ingredientes de itens, como poeiras (dusts) e Programmed Circuits |
| Output Bus | Recebe produtos de itens, como lingotes (ingots) e lingotes quentes (hot ingots) |
| Input Hatch | Fornece fluidos exigidos pela receita, como nitrogênio |
| Output Hatch | Recebe produtos fluidos listados na receita |
| Energy Hatch | Recebe EU da rede externa de energia e alimenta o multibloco |
| Maintenance Hatch | Permite que ferramentas reparem problemas de manutenção |
| Muffler Hatch | Libera poluição; sua face de exaustão deve permanecer livre |

Um Input Bus e uma Input Hatch têm finalidades diferentes. Colocar poeira no slot do controlador ou conectar um cano de fluido a um Input Bus não substitui as interfaces exigidas.

### Preparando os Componentes

As receitas atuais para o controlador e para os Heat Proof Machine Casings são exibidas abaixo. Heating Coils existem em vários níveis; confira o NEI para ver seus materiais e receitas antes de fabricá-las.

<RecipesFor id="gregtech:gt.blockmachines:1000" />

<RecipesFor id="gregtech:gt.blockcasings:11" />

<RecipesFor id="gregtech:gt.blockcasings5:0" />

A camada inferior abriga o controlador e a maioria das interfaces. Cada uma das duas camadas intermediárias é um anel de oito Heating Coils do mesmo nível, com ar no centro. O centro superior deve conter a Muffler Hatch. Preencha as posições restantes da camada inferior e do anel superior com Heat Proof Machine Casings ou com interfaces permitidas nessas posições.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" /> | Um, no centro frontal da camada inferior |
| <ItemLink id="gregtech:gt.blockcasings5:0" showIcon="left" /> ou outras Heating Coils | Dezesseis, nas duas camadas intermediárias; todas devem ser do mesmo nível |
| <ItemLink id="gregtech:gt.blockcasings:11" showIcon="left" /> | 0–12, preenchendo posições não utilizadas na camada inferior e no anel superior |
| Normal Energy Hatch | Pelo menos uma, na camada inferior; duas <ItemLink id="gregtech:gt.blockmachines:41" showIcon="left" />s são comumente usadas para receitas iniciais de MV |
| <ItemLink id="gregtech:gt.blockmachines:90" showIcon="left" /> | Uma, na camada inferior |
| <ItemLink id="gregtech:gt.blockmachines:91" showIcon="left" /> | Uma, no centro superior; mantenha sua face de exaustão desobstruída |
| Input Bus ou Input Hatch | Pelo menos uma interface de entrada, na camada inferior; forneça entradas de itens e fluidos conforme exigido pela receita |
| Output Bus ou Output Hatch | Pelo menos uma interface de saída; Output Buses vão na camada inferior, enquanto Output Hatches também podem ocupar o anel superior |

São exigidas pelo menos uma interface de entrada e uma de saída. Com apenas duas LV Energy Hatches, uma Maintenance Hatch, um Input Bus e um Output Bus, você precisa de **11 Heat Proof Machine Casings** para as posições restantes. Escotilhas de fluido ou barramentos adicionais podem substituir revestimentos em posições permitidas; eles não podem substituir coils nem a Muffler Hatch.

A animação abaixo também inclui uma <ItemLink id="gregtech:gt.blockmachines:51" showIcon="left" /> para receitas que usam gás, por isso usa **10 Heat Proof Machine Casings**. Se sua primeira receita não tiver entrada de fluido, você pode inicialmente deixar um revestimento ali e substituí-lo por uma Input Hatch depois.

### Construindo Camada por Camada

Pressione play para ver a sequência de construção ou arraste a linha do tempo para rever uma etapa. A animação começa com o controlador e, em seguida, adiciona as interfaces da camada inferior, os dois anéis de coils, a camada superior e um telhado para proteção contra chuva.

<GameScene interactive={true} width="480" height="340">
  <ImportStructure src="/assets/structures/ebf_ponder.snbt" />
  <ImportPonder src="/assets/ponders/ebf_build.json" />
</GameScene>

1. **Escolha a frente e posicione o controlador.** Reserve uma base 3×3 e coloque o controlador no centro frontal dela, voltado para fora. Deixe acesso para manutenção, interfaces de itens e fluidos e conexões de cabos.
2. **Complete a base.** As outras oito posições da camada inferior aceitam Energy Hatches, uma Maintenance Hatch e interfaces de entrada/saída. Preencha as posições não utilizadas com Heat Proof Machine Casings. O centro inferior também faz parte da estrutura e não deve ficar vazio.
3. **Posicione o primeiro anel de coils.** Construa um anel 3×3 de oito Cupronickel Coils acima da base, deixando ar no centro.
4. **Posicione o segundo anel de coils.** Adicione outro anel das mesmas coils, totalizando dezesseis. Todas as coils devem ser do mesmo nível; não misture camadas de Cupronickel e Kanthal.
5. **Finalize o topo e instale a Muffler Hatch.** Coloque a Muffler Hatch no centro da quarta camada, normalmente ventilando para cima. Preencha as oito posições externas com revestimentos ou substitua por fluid Output Hatches onde necessário.
6. **Verifique a estrutura.** Mantenha os blocos centrais das duas camadas intermediárias livres de tochas, cabos, canos e outros blocos. Se o EBF não se formar, verifique novamente a estrutura na interface (GUI) do controlador e procure componentes faltando ou mal posicionados.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. O subcanal `coil` seleciona o nível das coils. Após a construção, verifique a estrutura no controlador e repare os problemas de manutenção na Maintenance Hatch.

> [!WARNING]
> Proteja Energy Hatches, geradores e Battery Buffers da chuva. Deixe pelo menos um bloco de ar na frente da exaustão da Muffler Hatch e construa o telhado mais acima. Não coloque um telhado diretamente sobre uma Muffler Hatch voltada para cima nem bloqueie sua exaustão com cabos ou canos.

Guias antigos podem exigir gas Output Hatches no anel superior para recuperar gases de exaustão. Esse sistema especial de recuperação de exaustão foi removido na versão atual. Se uma receita produzir fluidos, forneça Output Hatches para as saídas mostradas no NEI; Output Hatches na camada inferior também podem receber gases. O anel superior continua sendo um local válido para Output Hatches.

### Concluindo a Manutenção

Um EBF recém-posicionado geralmente tem problemas de manutenção. Abra a Maintenance Hatch, segure a ferramenta GT correspondente no cursor e clique no botão de manutenção para reparar o problema. O Soldering Iron também precisa de carga e solda. Volte ao controlador depois e confirme que cada problema foi reparado.

| Mensagem do controlador | Ferramenta |
| --- | --- |
| Pipe is loose | Wrench |
| Screws are loose | Screwdriver |
| Something is stuck | Soft Mallet |
| Platings are dented | Hard Hammer |
| Circuitry is burned out | Soldering Iron |
| Something does not belong here | Crowbar |

Em LV, você também pode colocar as ferramentas em uma Toolbox e clicar com o botão direito na Maintenance Hatch com ela para reparar vários problemas de uma vez. Problemas de manutenção podem voltar a ocorrer ocasionalmente enquanto a máquina funciona, então mantenha a escotilha acessível após a automação.

A manutenção afeta o consumo real de energia. Um problema reduz a eficiência do EBF para 90%, elevando uma receita de 120 EU/t para cerca de **133 EU/t**. Isso excede a saída nominal de 128 EU/t de quatro geradores LV. Concluir toda a manutenção é especialmente importante para um EBF inicial alimentado por duas LV Energy Hatches.

## Capacidades

O EBF executa receitas listadas em Electric Blast Furnace no NEI. Os usos comuns incluem alumínio, aço, ligas de alta temperatura e poeiras (dusts) que exigem uma temperatura específica. Algumas receitas também exigem um Programmed Circuit ou uma entrada de gás. Um material pode ter várias receitas assistidas por gás com tempos e custos diferentes.

Ao projetar uma linha de produção, verifique itens, fluidos, EU/t, temperatura e tipo de saída da receita. Algumas receitas produzem **lingotes quentes (hot ingots)**, que precisam de uma [Vacuum Freezer](./vacuum_freezer.md) antes de passarem por processamento adicional. Lingotes comuns não precisam de resfriamento.

Input Buses armazenam poeiras e Programmed Circuits; Input Hatches fornecem os gases ou outros fluidos exigidos pela receita. Output Buses coletam itens, e Output Hatches coletam fluidos. Você pode instalar múltiplas interfaces de entrada, mas não presuma que toda receita de alto-forno precise de gás.

### Produzindo Seu Primeiro Alumínio

Confira as receitas de Electric Blast Furnace para <ItemLink id="gregtech:gt.metaitem.01:11019" showIcon="left" /> no NEI. Escolha uma para a qual você consiga obter todos os ingredientes, fluidos e circuitos. Diferentes fontes de alumínio e opções de gás podem ter tempos de processamento diferentes; não aplique os requisitos de uma receita a todas as receitas de alumínio.

Para seu primeiro teste, siga este checklist:

1. **Leia os requisitos da receita.** Verifique os ingredientes, a configuração do circuito, a quantidade de fluido, o EU/t e a temperatura. Uma construção inicial normalmente usa uma receita de 120 EU/t que duas LV Energy Hatches conseguem suportar.
2. **Verifique estrutura e manutenção.** O controlador deve indicar que não há problemas de estrutura ou manutenção, a Muffler Hatch deve conseguir ventilar e a máquina deve estar ativada.
3. **Prepare as saídas.** Deixe espaço suficiente no Output Bus e na Output Hatch adequados. Mantenha a proteção de saída ativada durante os primeiros testes para que produtos úteis não sejam descartados (voided) por transbordamento.
4. **Prepare a energia primeiro.** Deixe a caldeira e os geradores estabilizarem ou carregue as baterias antes. Certifique-se de que ambas as Energy Hatches recebam energia continuamente.
5. **Insira apenas um pequeno lote.** Coloque as poeiras e o circuito exigido em um Input Bus e forneça fluidos a uma Input Hatch. Acompanhe uma receita completa terminar.
6. **Adicione a automação depois.** Confirme que os produtos chegam às interfaces de saída corretas e que a energia armazenada não diminui continuamente antes de aumentar a quantidade de entrada.

Se a máquina perder energia durante o teste, investigue a fonte de alimentação primeiro. Inserir mais ingredientes repetidamente não vai resolver. O aço é outro uso inicial importante para o EBF; compare diferentes ingredientes e opções de gás antes de transferir parte da produção de aço para longe da Bricked Blast Furnace.

## Energia e Overclocking

### Por Que Usar Duas LV Energy Hatches?

O EBF usa Energy Hatches normais. Com apenas uma Energy Hatch normal, os cálculos da receita usam 1 A de energia disponível. Com duas escotilhas do mesmo nível, a amperagem combinada delas pode suportar receitas de um nível acima. Cada LV Energy Hatch aceita no máximo 2 A LV, dando um máximo combinado de **4 A × 32 EU = 128 EU/t**. Isso suporta receitas comuns de 120 EU/t de MV.

Essa forma de tier skipping descreve as receitas de nível mais alto que a máquina consegue executar. **Os cabos externos ainda transportam energia LV de 32 V.** Forneça mais amperagem LV; não envie tensão MV diretamente para LV Energy Hatches. Capacidade dos cabos, quantidade de geradores e quantidade de escotilhas precisam atender ao requisito de energia.

| Configuração | Energia disponível e uso |
| --- | --- |
| Uma LV Energy Hatch | Os cálculos da receita usam 1 A LV, ou 32 EU/t; não consegue iniciar receitas comuns de 120 EU/t |
| Duas LV Energy Hatches | Aceitam até 4 A LV combinados, nominalmente 128 EU/t; adequadas para receitas iniciais de MV |
| Uma MV Energy Hatch | Os cálculos da receita usam 1 A MV, ou 128 EU/t; exige fonte de energia e cabos MV adequados |

Há apenas **8 EU/t de margem** entre 128 EU/t e uma receita de 120 EU/t. O cálculo a seguir pressupõe que todos os quatro pacotes LV percorram caminhos com a mesma perda e sem outras cargas:

| Perda por pacote antes de chegar a uma escotilha | Energia máxima recebida pelo EBF | Margem para uma receita de 120 EU/t |
| --- | --- | --- |
| 0 EU | 4 × 32 = 128 EU/t | 8 EU/t |
| 1 EU | 4 × 31 = 124 EU/t | 4 EU/t |
| 2 EU | 4 × 30 = 120 EU/t | 0 EU/t |
| 3 EU | 4 × 29 = 116 EU/t | Energia insuficiente |

Caminhos reais podem ter comprimentos de cabo e perdas diferentes, então calcule cada um separadamente. Os buffers das Energy Hatches podem sustentar a máquina temporariamente, mas um buffer caindo continuamente significa que a entrada média é insuficiente. Iniciar com sucesso não garante que a receita completa vá terminar. Veja [Local Energy Networks](/power/enet.md) e [Cable Loss](/power/cable_loss.md) para detalhes.

> [!WARNING]
> Perder energia durante o processamento aborta a receita atual e pode destruir ingredientes já consumidos. Confirme energia contínua suficiente antes do seu primeiro lote. Inclua as perdas nos cabos em vez de depender apenas da saída nominal dos geradores.

### Opção 1: Energia Direta por Cabos Curtos

Quatro <ItemLink id="gregtech:gt.blockmachines:1120" showIcon="left" />s podem alimentar um EBF inicial, cada um fornecendo no máximo 1 A LV. O exemplo abaixo atribui duas turbinas a cada Energy Hatch e mantém ambos os ramais curtos.

<GameScene interactive={true} width="480" height="340" zoom="1.2">
  <ImportStructure src="/assets/structures/powering_ebf_1.snbt" />
  <RemoveBlocks id="Railcraft:residual.heat" />
  <ImportPonder src="/assets/ponders/ebf_power_direct.json" />
</GameScene>

- Cada escotilha recebe energia de duas turbinas; seu ramal precisa de pelo menos 2 A de capacidade em LV. Se todas as quatro turbinas compartilharem um tronco de alimentação, esse tronco precisa de pelo menos 4 A de capacidade.
- Use uma Wrench para orientar as saídas de energia das turbinas em direção aos cabos. O vapor deve entrar por faces de entrada de fluido válidas; apenas encostar uma turbina em uma Energy Hatch não garante conexão.
- A saída contínua da turbina exige vapor contínuo. Uma caldeira fria, falta de combustível ou distribuição insuficiente por canos podem impedir uma turbina de gerar energia.
- Essa configuração tem pouquíssima margem e é adequada para uma alimentação dedicada de um EBF inicial. Recalcule a carga se conectar outras máquinas.

Ao adicionar telhados sobre as turbinas e Energy Hatches, mantenha a exaustão da Muffler Hatch livre. As setas da animação mostram as direções de conexão; a energia real ainda depende de cabos, geradores e um fornecimento constante de combustível e vapor.

### Opção 2: Um Battery Buffer Próximo ao EBF

Você pode colocar um <ItemLink id="gregtech:gt.blockmachines:171" showIcon="left" /> próximo ao EBF, instalar quatro baterias LV utilizáveis e conectar ambas as Energy Hatches por cabos curtos. A amperagem máxima de saída do buffer depende do número de baterias utilizáveis: **um buffer de quatro slots com apenas uma bateria não consegue fornecer 4 A**.

<GameScene interactive={true} width="480" height="340" zoom="1.1">
  <ImportStructure src="/assets/structures/powering_ebf_2.snbt" />
  <ImportPonder src="/assets/ponders/ebf_power_buffer.json" />
</GameScene>

Este exemplo usa oito LV Steam Turbines e também alimenta outras máquinas LV. Ajuste a quantidade de geradores à sua carga real. Além dos 120 EU/t do EBF, considere perdas nos cabos, perdas associadas ao Battery Buffer e outras máquinas.

Aponte a face de saída do buffer em direção ao ramal do EBF e conecte os geradores às outras faces de entrada válidas dele. O tronco de saída precisa de pelo menos 4 A de capacidade em LV, e cada ramal de Energy Hatch precisa de pelo menos 2 A. Dimensione também os cabos do lado dos geradores para a corrente combinada que pode passar por eles.

O buffer suaviza oscilações dos geradores e permite cabos mais curtos perto do EBF. Ele ainda precisa de geração média suficiente. Carregue as baterias e, em seguida, execute vários lotes consecutivos. Se a carga cair após cada lote, aumente a geração, reduza a perda nos cabos ou reduza outras cargas. Adicionar capacidade de bateria apenas adia o momento em que as baterias acabam.

> [!WARNING]
> Os limites de tensão das Energy Hatches ainda se aplicam. Não conecte energia MV diretamente a LV Energy Hatches. Ao atualizar para energia MV, substitua as escotilhas e verifique os cabos também. Os cabos precisam atender aos limites de tensão e amperagem, ou podem queimar.

### Atualizando Energia e Overclocking

Energy Hatches normais de nível mais alto ou adicionais podem suportar receitas de maior potência e encurtar o processamento por meio de [tier skipping](/tierskipping_overcloking_parallels/tierskipping.md) e [overclocking](/tierskipping_overcloking_parallels/overclocking.md). Cada overclock comum multiplica o EU/t por quatro e reduz a duração pela metade. A energia disponível e a temperatura ainda limitam o número de overclocks.

Por exemplo, ignorando descontos de calor excedente, um overclock comum eleva uma receita de 120 EU/t para cerca de 480 EU/t e reduz sua duração pela metade. Após atualizar a Energy Hatch, verifique novamente a quantidade de geradores e o suprimento de vapor; o orçamento original de 120 EU/t não é mais suficiente.

## Temperatura e Heating Coils

### Atendendo ao Requisito da Receita

Coils do mesmo nível determinam a temperatura base. Cupronickel Coils com duas LV Energy Hatches fornecem **1801 K**, o suficiente para receitas de alumínio que exigem 1300 K. Ainda assim, confira a receita específica que você escolher.

| Coil | Temperatura com duas LV Energy Hatches ou uma MV Energy Hatch |
| --- | --- |
| <ItemLink id="gregtech:gt.blockcasings5:0" showIcon="left" /> | 1801 K |
| <ItemLink id="gregtech:gt.blockcasings5:1" showIcon="left" /> | 2701 K |
| <ItemLink id="gregtech:gt.blockcasings5:2" showIcon="left" /> | 3601 K |

A máquina também ajusta a temperatura de acordo com **o nível de tensão da soma das tensões nominais de suas Energy Hatches normais**. MV é a linha de base; cada nível acima dele adiciona 100 K. Uma HV Energy Hatch com Cupronickel Coils, portanto, fornece 1901 K. Alterar a quantidade de escotilhas do mesmo nível também pode alterar a temperatura. Com apenas uma LV Energy Hatch, Cupronickel Coils fornecem 1701 K.

Esse cálculo de temperatura é separado da tensão recebida pelos cabos, da amperagem real e da perda nos cabos. Após atualizar coils ou Energy Hatches, use um <ItemLink id="gregtech:gt.metaitem.01:32762" showIcon="left" /> para verificar a temperatura real. Não a deduza pelo EU/t que a máquina está consumindo no momento.

Se a temperatura da máquina estiver abaixo do requisito da receita, mais energia não fará a receita iniciar. Substitua todas as dezesseis coils pelo mesmo nível e verifique também as coils compartilhadas com máquinas adjacentes.

### Benefícios do Calor Excedente

A cada 900 K acima do requisito da receita, há um desconto multiplicativo adicional de 5% na energia. A cada 1800 K, um overclock comum pode se tornar um overclock perfeito. Um overclock perfeito ainda multiplica o EU/t por quatro, mas divide a duração por quatro, de modo que esse overclock não aumenta a energia total por receita.

| Temperatura acima do requisito da receita | Multiplicador de energia | Overclocks que podem se tornar perfeitos |
| --- | --- | --- |
| Menos de 900 K | 100% | 0 |
| 900–1799 K | 95% | 0 |
| 1800–2699 K | 0,95 × 0,95 = 90,25% | 1 |
| 2700–3599 K | 0,95³ ≈ 85,74% | 1 |
| 3600–4499 K | 0,95⁴ ≈ 81,45% | 2 |

Por exemplo, uma HV Energy Hatch e Nichrome Coils fornecem 3701 K. Uma receita de alumínio que exige 1300 K tem 2401 K de calor excedente, concedendo dois descontos de 5% na energia e permitindo um overclock perfeito. Confira o NEI e o visor da máquina para ver a energia e a duração resultantes da receita.

Overclocks perfeitos melhoram os overclocks que sua fonte de energia já suporta. Calor extra não cria energia extra. Primeiro faça a máquina inicial funcionar de forma confiável e, em seguida, compare os custos de coils melhores, mais energia e EBFs adicionais.

## Compartilhamento de Paredes (Wall Sharing) e Automação

<GameScene interactive={true} width="240" height="240" zoom="1.2" wrap="square" align="right">
  <ImportStructure src="/assets/structures/quad_ebf.snbt" />
  <ImportStructure src="/assets/structures/side_qebf.snbt" x="-8" />
  <RemoveBlocks id="Railcraft:residual.heat" />
</GameScene>

Vários EBFs podem compartilhar revestimentos (casings) e coils nas paredes laterais. Quatro em um arranjo 2×2 reduzem a contagem de coils de 64 (para estruturas independentes) para 42. Coils compartilhadas devem atender aos requisitos de nível de cada máquina conectada, então verifique todos os EBFs afetados ao atualizar.

Maintenance Hatches e algumas interfaces de entrada/saída também podem ser compartilhadas. A energia precisa cobrir todas as máquinas funcionando simultaneamente. Energy Hatches compartilhadas fazem as máquinas competirem por amperagem, o que tem maior chance de causar falhas de energia ao usar tier skipping com duas escotilhas.

Para a automação, organize entradas de poeira, circuito e fluido e deixe espaço de saída suficiente para lingotes quentes (hot ingots), itens comuns e fluidos. Se um EBF alimentar uma Vacuum Freezer, teste com um pequeno lote e confirme que apenas os lingotes quentes que exigem resfriamento cheguem até ela. Veja o [guia da Vacuum Freezer](./vacuum_freezer.md#hot-ingot-routing) para configurações de filtragem de entrada, transporte de itens e armazenamento.

Com múltiplos Input Buses, verifique a configuração de **separação de entrada (input separation)** no controlador. Quando ativada, os itens de cada barramento são considerados um grupo de receita separado. Mantenha as poeiras e o circuito necessários para uma receita em um barramento que consiga combiná-los juntos. Barramentos e circuitos separados para receitas diferentes podem reduzir correspondências indesejadas de receitas.

Antes de obter uma Vacuum Freezer, priorize receitas que produzam lingotes comuns e cujo processamento subsequente esteja disponível para você. Depois, você pode dedicar EBFs a alumínio, aço e materiais de alta temperatura. Quatro EBFs compartilhando coils economizam materiais estruturais, mas a operação simultânea ainda exige energia suficiente para todos os quatro.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | Todas as dezesseis coils são do mesmo nível; ambos os centros intermediários são ar; a Muffler Hatch está no centro superior; a base tem Energy Hatches, uma Maintenance Hatch e interfaces de entrada/saída |
| Uma máquina nova tem problemas de manutenção | Repare com todas as seis ferramentas na Maintenance Hatch e depois confirme no controlador; formar a estrutura e concluir a manutenção são etapas separadas |
| Temperatura insuficiente | Escaneie a temperatura real e verifique o nível das coils, a configuração de energia e o requisito de temperatura da receita no NEI |
| Ingredientes estão presentes, mas nenhuma receita é encontrada | Verifique tipos e quantidades de ingredientes, configuração do circuito, fluidos e EU/t; com separação de entrada, certifique-se de que os itens exigidos não estejam divididos entre barramentos |
| Tensão ou energia insuficientes | Verifique se há duas LV Energy Hatches em uma construção inicial, ou escotilhas adequadas para receitas atualizadas; o nível do Input Bus não determina a tensão da máquina |
| A máquina para imediatamente após iniciar | Verifique a geração, a capacidade e perda dos cabos e a energia contínua para as escotilhas; não insira ingredientes caros repetidamente para testar |
| A máquina funciona por pouco tempo e depois perde energia | Observe os buffers das baterias e das escotilhas em busca de queda contínua; verifique a saída de vapor da caldeira, a distribuição por canos, outras cargas e a manutenção |
| Um Battery Buffer de quatro slots fornece energia insuficiente | Verifique se há quatro baterias LV utilizáveis e carregadas, a face de saída correta e geração média suficiente |
| Espaço de saída insuficiente | Verifique se os Output Buses e Output Hatches adequados existem, não estão cheios e conseguem comportar a saída completa da receita |
| A poluição não consegue ser liberada | Verifique se a Muffler Hatch ventila para o ar e se uma Muffler Hatch avançada possui algum Air Filter exigido |
| Cabos queimam ou Energy Hatches explodem | Verifique os limites de tensão e amperagem dos cabos, sobretensão nas Energy Hatches e exposição à chuva |

Veja [Máquinas Multibloco](/gtnh_basics/multiblocks.md) para regras gerais. À medida que a demanda por materiais cresce, EBFs adicionais podem dividir a carga de trabalho em vez de depender apenas de repetidos overclocks de uma única máquina.

## Referências

- [Wiki do GTNH: Electric Blast Furnace](https://wiki.gtnewhorizons.com/wiki/Electric_Blast_Furnace)