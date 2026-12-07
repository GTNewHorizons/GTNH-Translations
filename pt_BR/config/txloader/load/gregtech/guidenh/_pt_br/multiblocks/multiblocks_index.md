---
navigation:
  title: "Máquinas Multibloco"
  icon: structurelib:item.structurelib.constructableTrigger
  parent: /index.md
  position: 9
categories:
- Machines
---

# Máquinas Multibloco

**Máquinas multibloco** são máquinas construídas a partir de múltiplos blocos. Seu tamanho varia desde <ItemLink id="gregtech:gt.blockmachines:1169" showIcon="left" />s compactos até enormes <ItemLink id="gregtech:gt.blockmachines:15411" showIcon="left" />s. Multiblocos do GregTech sempre possuem um **bloco controlador**, geralmente servem a um propósito específico e são sempre mais rápidos ou mais eficientes do que a [máquina monobloco](../singleblock/singleblock-index.md) correspondente, caso exista uma. Diferente das [máquinas monobloco](../singleblock/singleblock-index.md), que só podem fazer [overclock](../tierskipping-overcloking-parallels/overclocking.md), os multiblocos também podem usar **[tier skipping](../tierskipping-overcloking-parallels/tierskipping.md)** e **[paralelos](../tierskipping-overcloking-parallels/parallels.md)**.

Embora a maioria dos multiblocos tenha revestimentos (casings) e estruturas exclusivas, sua entrada e saída (I/O) de itens, fluidos e energia é quase universal por meio de **escotilhas funcionais**. Você pode usar o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e construir estruturas multibloco rapidamente.

# Categorias

## Máquinas a Vapor

Existem oito multiblocos a vapor:
<ItemLink id="gregtech:gt.blockmachines:31087" showIcon="left" />,
<ItemLink id="gregtech:gt.blockmachines:31041" showIcon="left" />,
<ItemLink id="gregtech:gt.blockmachines:31078" showIcon="left" />,
<ItemLink id="gregtech:gt.blockmachines:31080" showIcon="left" />,
<ItemLink id="gregtech:gt.blockmachines:31082" showIcon="left" />,
<ItemLink id="gregtech:gt.blockmachines:31083" showIcon="left" />,
<ItemLink id="gregtech:gt.blockmachines:31084" showIcon="left" /> e
<ItemLink id="gregtech:gt.blockmachines:31086" showIcon="left" />.
Eles podem executar receitas de Centrifuge, Mixer e Ore Washing Plant que os monoblocos a vapor não conseguem.

- Usam **Steam Hatches** para aceitar vapor, com 64.000 L de buffer por escotilha.
- Não exigem manutenção.
- Executam receitas a vapor a uma velocidade fixa de 125% e 62,5% do custo de vapor.
- Possuem um máximo fixo de 8 paralelos.

- [Steam Hearth](./steam_hearth.md): Funde itens em lotes, suporta os modos Blasting e Smoking e pode ser atualizado para uma estrutura de alta pressão.
- [Steam Fuser](./steam_alloy_smelter.md): Produz ligas e processa receitas de moldagem em lotes, com oito paralelos e atualização para estrutura de alta pressão.
- [Steam Presser](./steam_presser.md): Produz placas e Long Rods e processa minérios em lotes, com oito paralelos e atualização para estrutura de alta pressão.
- [Steam Blender](./steam_mixer.md): Mistura dusts e fluidos em lotes, com receitas que usam fluidos em vez de células, oito paralelos e atualização para estrutura de alta pressão.
- [Steam Separator](./steam_centrifuge.md): Purifica dusts de minérios e processa Sticky Resin em lotes, com oito paralelos, saídas de fluidos e atualização para estrutura de alta pressão.
- [Steam Grinder](./steam_grinder.md): Mói minérios e materiais em lotes, com oito paralelos e atualização para estrutura de alta pressão; produz apenas a primeira saída de item da receita.
- [Steam Squasher](./steam_compressor.md): Comprime materiais em blocos e produz Compressed Air Cells, com oito paralelos e atualização para estrutura de alta pressão.
- [Steam Purifier](./steam_washer.md): Lava minerais em lotes, com os modos Ore Washer e Simple Washer, oito paralelos e atualização para estrutura de alta pressão.

## Máquinas Elétricas

Multiblocos elétricos existem em muitas formas e usam **Energy Hatches** para receber energia. Eles exigem manutenção, mas você pode atualizá-los substituindo suas Energy Hatches por versões de nível mais alto.

- [Electric Blast Furnace](./electric_blast_furnace.md): Usa Heating Coils para processar alumínio e materiais de alta temperatura, introduzindo o tier skipping inicial com duas escotilhas.
- [Vacuum Freezer](./vacuum_freezer.md): Resfria barras quentes (hot ingots) e processa certos fluidos e células de refrigerante.
- [Distillation Tower](./distillation_tower.md): Separa um fluido em todas as suas frações de uma só vez e expele cada uma em uma camada dedicada.
- [Cleanroom](./cleanroom.md): Fornece um ambiente limpo para que máquinas internas executem certas receitas de circuitos e outros itens; atinja 100% de limpeza antes de processar.

# Estrutura

## Bloco Controlador

Multiblocos do GregTech sempre possuem um bloco controlador, e a face frontal do controlador determina a orientação de toda a estrutura.

- <ItemLink id="gregtech:gt.metatool.01:16" showIcon="left" /><kbd>Clique direito</kbd> na face frontal -> gira a estrutura.
- <ItemLink id="gregtech:gt.metatool.01:16" showIcon="left" /><kbd>Clique direito</kbd> em outra face (usando as regras de chave 3x3 do GT) -> muda a orientação do controlador.
- <ItemLink id="gregtech:gt.metatool.01:16" showIcon="left" /> <kbd>Shift</kbd> + <kbd>Clique direito</kbd> -> espelha a estrutura.

Alguns controladores podem ficar voltados para cima ou para baixo. Poucas máquinas, como o <ItemLink id="gregtech:gt.blockmachines:1126" showIcon="left" />, só podem ficar voltadas na horizontal.

## Pré-visualização e Construção

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" />:

- <kbd>Clique direito</kbd> no controlador -> pré-visualiza o holograma.
- <kbd>Shift</kbd> + segurar <kbd>Clique direito</kbd> no controlador -> posiciona automaticamente os blocos correspondentes do seu inventário.
- <kbd>Clique direito</kbd> no ar -> configura o subcanal.

## Escotilhas (Hatches)

A maioria dos multiblocos usa escotilhas funcionais comuns para entrada e saída (I/O). As escotilhas vêm em níveis (de ULV a UHV+), e cada nível oferece capacidade ou vazão diferente.

| Tipo de Escotilha | Finalidade |
|------------|---------|
| Input Bus / Output Bus | Itens |
| Input Hatch / Output Hatch | Fluidos |
| Energy Hatch / Dynamo Hatch | Energia |
| Steam Hatch | Vapor (apenas multiblocos a vapor) |
| Maintenance Hatch | Corrigir problemas de manutenção |
| Muffler Hatch | Liberar poluição |

Desde que a estrutura ainda atenda à contagem mínima de revestimentos (casings), você geralmente pode colocar quantas escotilhas quiser, embora Maintenance Hatches sejam normalmente limitadas a uma. Escotilhas baratas muitas vezes podem substituir blocos estruturais caros.

## Compartilhamento

Multiblocos do GregTech geralmente permitem **compartilhamento de paredes (wallsharing)**: duas máquinas podem compartilhar blocos estruturais e escotilhas na mesma parede.

- **Maintenance Hatches**, **Input Buses**, **Input Hatches** e **Muffler Hatches** podem ser compartilhadas.
- Tenha cuidado ao compartilhar **Output Buses** ou **Output Hatches**, pois o transbordamento pode descartar (void) as saídas.
- Tenha cuidado ao compartilhar **Energy Hatches** também: normalmente uma Energy Hatch não deve ser compartilhada por mais de duas máquinas, e Energy Hatches usadas para tier skipping com duas escotilhas não devem ser compartilhadas.

## Verificações de Estrutura

Multiblocos não verificam continuamente se sua estrutura está completa:

- Quando o controlador é colocado pela primeira vez -> a estrutura é verificada após 100 ticks.
- Quando um bloco próximo é atualizado -> inicia-se uma contagem regressiva de 50 ticks, e cada nova atualização reinicia essa contagem.
- Quando você pressiona o botão "Update Structure Check" na interface (GUI) -> a estrutura é verificada após 1 tick.

Quebrar e restaurar a estrutura dentro dessa janela de atraso permite **troca a quente (hot-swapping)**. Um Matter Manipulator (MK I ou superior) consegue concluir essas trocas a quente em 1 tick.

# Interface Gráfica do Usuário (GUI)

Dê <kbd>Clique direito</kbd> no bloco controlador para abrir a GUI. A maioria das máquinas usa a GUI padrão do GregTech. Algumas máquinas de fim de jogo, de ZPM em diante, usam a GUI no estilo TecTech.

## GUI no Estilo GregTech

Os botões do lado direito fornecem as alternâncias principais:

| Botão | Função |
|--------|----------|
| Painel de energia (Power panel) | Abre a configuração de paralelos e as opções de evento de falha de energia (powerfail) |
| Atualizar verificação de estrutura (Update structure check) | Força uma verificação de estrutura |
| Interruptor de energia (Power switch) | Liga ou desliga a máquina; se desligada, a receita atual pode terminar |

A área centro-esquerda fornece pelo menos quatro opções de configuração, embora nem toda máquina permita todas elas:

- **Modo de Descarte (Void Mode)**: não descartar nada / apenas itens / apenas fluidos / ambos.
- **Separação de Entrada (Input Separation)**: impede que itens de diferentes Input Buses sejam usados na mesma receita.
- **Modo em Lote (Batch Mode)**: combina cópias repetidas da mesma receita para reduzir verificações de receita e o custo de TPS.
- **Travar Receita (Lock Recipe)**: impede que a máquina execute outras receitas.

Atalhos de ferramentas (<kbd>Clique direito</kbd> no controlador, consome durabilidade):

- <ItemLink id="gregtech:gt.metatool.01:16" showIcon="left" /> -> gira a estrutura.
- <ItemLink id="gregtech:gt.metatool.01:22" showIcon="left" /> -> alterna a separação de entrada / muda alguns modos de máquina.
- <ItemLink id="gregtech:gt.metatool.01:26" showIcon="left" /> -> alterna o modo em lote (batch mode).
- <ItemLink id="gregtech:gt.metatool.01:14" showIcon="left" /> -> liga/desliga a energia.
- <ItemLink id="gregtech:gt.metatool.01:12" showIcon="left" /> -> silencia/reativa o som.

## GUI no Estilo TecTech

Apenas algumas máquinas de ZPM em diante a utilizam, como <ItemLink id="gregtech:gt.blockmachines:15300" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:15311" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:14003" showIcon="left" />.

Sua característica marcante é o sistema de luzes indicadoras:
- Azul piscando: parâmetro baixo demais.
- Verde: normal.
- Laranja piscando: parâmetro alto demais.
- Geralmente é possível clicar com o botão esquerdo na luz de um parâmetro-chave para alterar a configuração.

Máquinas TecTech **sempre descartam ao transbordar (void on overflow)**, portanto o botão de descarte seguro não tem efeito prático. Cartões de armazenamento de parâmetros (Parameter storage cards) podem copiar as configurações de uma máquina TecTech para outra.

# Manutenção

## Problemas de Manutenção

Apenas multiblocos cuja estrutura exige uma <ItemLink id="gregtech:gt.blockmachines:90" showIcon="left" /> precisam de manutenção. Quando o controlador é posicionado, todos os seis problemas de manutenção estão presentes por padrão e devem ser corrigidos antes que a máquina possa funcionar.

| Problema | Ferramenta |
|---------|------|
| "A pipe is loose." | Wrench |
| "Some screws are loose." | Screwdriver |
| "Something is stuck." | Soft Mallet |
| "Plates are bent." | Hard Hammer |
| "Something does not belong here." | Crowbar |
| "The circuit has shorted." | Soldering Iron (custa 10k EU + 1 material de solda) |

**Como aparecem**: a cada 1000 ticks de funcionamento contínuo, há uma chance de 1/6000 de gerar um problema aleatório de manutenção. Em média, isso dá cerca de um problema a cada 83,3 horas.

**Penalidade**: cada problema de manutenção aumenta o consumo de energia em 10%. Se todos os seis estiverem presentes, a máquina desliga. Algumas máquinas têm penalidades especiais, como a <ItemLink id="gregtech:gt.blockmachines:32013" showIcon="left" />, que zera imediatamente sua energia cinética quando surge um problema de manutenção.

## Métodos de Reparo

| Estágio | Método |
|-------|--------|
| LV | <kbd>Clique direito</kbd> na Maintenance Hatch com uma Toolbox contendo todas as ferramentas exigidas e solda |
| MV | Repare com FAL-84 Reinforced Duct Tape |
| HV | Wand Focus: Maintenance (consome vis) |
| IV | Drone Downlink Module mais Drone Centre para gerenciamento em massa |
| LuV | Auto Maintenance Hatch (consome materiais) |
| UV | Debug Maintenance Hatch (manutenção automática gratuita) |

Você pode fazer pré-manutenção em uma Maintenance Hatch uma vez. Depois que a máquina lê esse estado, ela limpa o estado de manutenção ativo da escotilha e armazena um estado de manutenção extra em buffer. Mais tarde, quando surge um problema de manutenção, a escotilha consome automaticamente um estado de manutenção em buffer para corrigi-lo.

# Detecção de Receitas

Quando um multibloco é ligado, ele escaneia todas as suas escotilhas em busca de uma receita compatível. O conceito-chave aqui é o **grupo de entrada (input group)**: materiais que não estão no mesmo grupo de entrada nunca serão combinados em uma mesma receita.

## Separação de Entrada

Quando a separação de entrada está ativada, cada Input Bus junto com todas as Input Hatches e os slots de inventário do controlador forma um grupo de entrada independente. Isso é muito útil para evitar que materiais em barramentos diferentes se misturem acidentalmente em uma receita indesejada.

## Prioridade de Receitas

As verificações de receita entre diferentes grupos de entrada seguem uma ordem de prioridade controlável.
1. **Escotilhas/barramentos de entrada de padrão (Pattern input hatches/buses)** (<ItemLink id="gregtech:gt.blockmachines:2715" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:2714" showIcon="left" />) têm prioridade sobre escotilhas normais.
2. Escotilhas e barramentos de entrada normais que foram **pintados**. Seguindo a ordem exibida na GUI do <ItemLink id="gregtech:gt.metaitem.01:32468" showIcon="left" />, a prioridade diminui do preto para o branco.
3. Input Buses têm prioridade sobre Input Hatches.
4. Posição física: da frente para trás, de cima para baixo, da esquerda para a direita.

> [!TIP]
> Pintar escotilhas é uma forma de controlar a ordem de execução das receitas.

# Execução de Receitas

## Tier Skipping

Veja **[Tier Skipping](../tierskipping-overcloking-parallels/tierskipping.md)**.

Usar duas Energy Hatches do mesmo nível para fornecer 4A permite que a máquina atinja a potência nominal esperada para o seu nível de tensão e execute receitas de um nível acima. Isso é chamado de **tier skipping com duas escotilhas (dual-hatch tier skipping)**. A primeira vez que você provavelmente usará isso será com o <ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" />.

A partir de IV, algumas máquinas não conseguem mais fazer tier skip, como o <ItemLink id="gregtech:gt.blockmachines:810" showIcon="left" />.

## Paralelos

Veja **[Parallels](../tierskipping-overcloking-parallels/parallels.md)**.

Paralelos são a capacidade da máquina de processar múltiplas cópias da mesma receita durante o mesmo intervalo de tempo. [Máquinas monobloco](../singleblock/singleblock-index.md) não conseguem fazer isso.

Em geral, cada $$4^n$$ de paralelos máximos equivale aproximadamente a $$n$$ overclocks perfeitos na prática. Paralelos aplicam-se apenas à mesma receita.

## Overclocking

Veja **[Overclocking](../tierskipping-overcloking-parallels/overclocking.md)**.

Além dos overclocks imperfeitos padrão 4/2, alguns multiblocos também suportam overclocks perfeitos 4/4, e alguns usam regras especiais de overclock. Multiblocos também podem fazer overclock além de 1 tick (1tOC).

Ordem de cálculo: paralelos primeiro, depois overclocks (perfeitos primeiro, imperfeitos em segundo).

## Modo em Lote (Batch Mode)

O modo em lote combina cópias repetidas da mesma receita em uma única receita grande. Ele **não oferece desconto de tempo e não adiciona paralelos**. Seu único propósito é reduzir a frequência de verificações de receita e diminuir o custo de TPS.

Quando o modo em lote está ativado, a máquina tenta estender a duração da receita para 128 ticks. Isso não altera a produção por unidade de tempo. Multiblocos a vapor não podem usar o modo em lote.

# Falhas

Diferente das [máquinas monobloco](../singleblock/singleblock-index.md), quando um multibloco falha, ele **aborta completamente a receita e não devolve as entradas**.

| Falha | Solução |
|---------|-----|
| "Structure is incomplete." | Verifique se há blocos estruturais faltando |
| "Missing Muffler Hatch, Maintenance Hatch, or similar." | Adicione a escotilha exigida |
| "Shut down due to machine damage." | Corrija todos os problemas de manutenção |
| "Recipe requires more power." | Verifique o número de Energy Hatches e a amperagem disponível |
| "Recipe requires higher voltage to start." | Verifique se o nível de tensão é alto o suficiente |
| "Not enough room for item/fluid output." | Adicione mais Output Buses ou Output Hatches |
| "Shut down due to lack of energy." | Verifique o fornecimento de energia |

Quando ocorre uma falha, você pode usar `/powerfails clear` para remover os ícones de aviso de falha de energia na dimensão, ou `/sp invite <playerID>` para compartilhar informações de falha de energia.

# Explosões

Assim como nas [máquinas monobloco](../singleblock/singleblock-index.md#explosions), qualquer **escotilha energizada com buffer interno de EU** em um multibloco pode explodir na chuva ou na neve. Blocos controladores, blocos estruturais e escotilhas que não armazenam energia em buffer não explodem na chuva ou na neve. Aplicar sobretensão em uma Energy Hatch também pode causar uma explosão.