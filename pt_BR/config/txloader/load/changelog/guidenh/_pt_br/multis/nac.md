---
item_ids:
- gregtech:gt.blockmachines:9500
navigation:
  title: Complexo de Montagem de Nanochips
  parent: multis.md
  icon: gregtech:gt.blockmachines:9500
categories:
- New Multiblocks
author: Skorched
date: 2026-05-26
---

# Complexo de Montagem de Nanochips
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9500" />
</GameScene>
O <Color id="GREEN">Complexo de Montagem de Nanochips (Nanochip Assembly Complex - NAC)</Color> é um multiblock de nível UEV para montagem de circuitos em massa. O <Color id="GREEN">NAC</Color> é uma melhoria direta em relação ao <ItemLink id="gregtech:gt.blockmachines:12735"/> <ItemImage id="gregtech:gt.blockmachines:12735"/> para circuitos cristalinos, wetware, bioware, ópticos, pico e quânticos, pois oferece <Color id="RED">paralelos ilimitados</Color>, executa <Color id="BLUE">overclocks perfeitos 2/2</Color> e não inicia o processamento a menos que haja energia suficiente disponível para a duração completa da receita. O <Color id="GREEN">NAC</Color> também suporta <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> para uma vazão incrivelmente alta.

Todo o processamento e a montagem de circuitos são feitos pelos módulos que cercam a sala de controle no centro da estrutura. Há 11 módulos exclusivos para escolher e 12 espaços de módulos (module slots). Alguns dos módulos têm seus próprios desafios ou custos específicos, mas a maioria é relativamente direta. Itens e componentes de circuito (CCs) são encaminhados entre os módulos com escotilhas de esteira a vácuo (vacuum conveyor hatches) e tubos de esteira a vácuo (vacuum conveyor pipes), que têm capacidade de armazenamento e vazão ilimitadas. Fabricar o suficiente do mesmo tipo de circuito calibra o <Color id="GREEN">NAC</Color> para aquela linha de circuitos específica e concede bônus adicionais. 
<br clear="all"/>

## Construção:
O <Color id="GREEN">NAC</Color> consiste em uma grande sala de controle cercada por 12 espaços de módulos. A sala de controle serve tanto para as entradas quanto para as saídas da máquina, enquanto os módulos servem para processar componentes de circuito (CCs). Escotilhas de energia multi-ampere e a laser são suportadas, mas só pode haver uma e ela deve ficar dentro ou embaixo da sala de controle. A energia é distribuída automaticamente da sala de controle para todos os módulos na ordem em que é solicitada, de forma semelhante ao <ItemLink id="gregtech:gt.blockmachines:14003"/><ItemImage id="gregtech:gt.blockmachines:14003"/>. A única exceção é a <ItemLink id="gregtech:gt.blockmachines:9504"/><ItemImage id="gregtech:gt.blockmachines:9504"/>, que tem prioridade menor que todos os outros módulos para preencher seu buffer de energia. Não há escotilha de manutenção (maintenance hatch). Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.

Os módulos são multiblocks próprios com seu próprio controlador e requisitos de construção. Substitua uma das <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/> na borda superior de qualquer espaço de módulo e use o Projetor de Holograma de Estrutura Multiblock (Multiblock Structure Hologram Projector) para visualizá-los/construí-los. Eles podem ficar voltados para qualquer direção, mas não podem ser construídos de cabeça para baixo. Se feito corretamente, o controlador do módulo deve exibir "Connected to Main Complex" assim que o <Color id="GREEN">NAC</Color> for ativado. 
### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9500"/><ItemImage id="gregtech:gt.blockmachines:9500"/>
- 3,956 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 2,226 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 1,708-1,720 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 721 <ItemLink id="gregtech:gt.blockcasings12:3"/><ItemImage id="gregtech:gt.blockcasings12:3"/>
- 53 <ItemLink id="gregtech:gt.blockframes:324"/><ItemImage id="gregtech:gt.blockframes:324"/>
- 32 <ItemLink id="gregtech:gt.blockcasings12:4"/><ItemImage id="gregtech:gt.blockcasings12:4"/>
- 1 Escotilha de Energia (qualquer interface lateral na sala de controle) <ItemImage id="gregtech:gt.blockmachines:15065"/>
- 0+ Barramento de Entrada (qualquer interface lateral na sala de controle) <ItemImage id="gregtech:gt.blockmachines:70"/>
- 0+ Barramento de Saída (qualquer interface lateral na sala de controle) <ItemImage id="gregtech:gt.blockmachines:80"/>

## Sistema de Esteira a Vácuo
Exclusivas do <Color id="GREEN">NAC</Color> são as escotilhas <ItemLink id="gregtech:gt.blockmachines:9501"/> (VCI) <ItemImage id="gregtech:gt.blockmachines:9501"/> e <ItemLink id="gregtech:gt.blockmachines:9502"/> (VCO) <ItemImage id="gregtech:gt.blockmachines:9502"/>, que movem itens ou CCs entre os módulos. Elas são semelhantes às escotilhas de transmissão e recepção óptica porque precisam ser coloridas para funcionar e as conexões devem ser 1 para 1. As escotilhas são específicas da máquina, então não podem transferir CCs entre <Color id="GREEN">NACs</Color>. Os tubos de esteira a vácuo que unem as escotilhas também precisam ser coloridos e podem fazer curvas livremente. É altamente recomendável usar o <ItemLink id="gregtech:gt.metaitem.01:32468"/><ItemImage id="gregtech:gt.metaitem.01:32468"/> para colorir tudo.

Ambas as escotilhas podem comportar até 16 pilhas de itens exclusivas por vez, sem limite máximo de capacidade e sem limite de transferência entre conexões. Isso permite uma vazão incrivelmente alta que escala facilmente até o fim do jogo (end game). Não é possível interagir diretamente com os itens armazenados dentro das escotilhas, mas há uma opção para esvaziar/desempacotar os itens armazenados para uma célula de armazenamento do AE2 ou simplesmente apagar todos os itens armazenados. Fluidos não entram no sistema de esteira a vácuo e devem ser encaminhados diretamente para os módulos que os utilizam.

Há duas maneiras de filtrar ou dividir os itens corretamente para garantir que sejam encaminhados ao módulo certo. A primeira é filtrar tudo antes de entrar no NAC e a segunda é usar o módulo <ItemLink id="gregtech:gt.blockmachines:9510"/><ItemImage id="gregtech:gt.blockmachines:9510"/>. Esta última ocupa um espaço de módulo, mas permite o roteamento personalizado com base na cor de entrada, cor de saída, tipo de item e/ou nível de redstone fornecido. 

----------

## Módulos:
O <Color id="GREEN">NAC</Color> apenas empacota e desempacota componentes de circuito (CCs) em um ciclo fixo de 5 segundos. Os módulos são o que realmente processam e montam os circuitos. Há 11 módulos exclusivos para escolher e 12 espaços de módulos ao redor da sala de controle, mas nem todos os módulos são obrigatórios e não há limite para a quantidade de cada um. Apesar do processamento adicional, os módulos são uma melhoria direta em relação à Linha de Montagem de Circuitos (Circuit Assembly Line), pois têm paralelos ilimitados, executam overclocks perfeitos 2/2 até 5 segundos para cada nível de tensão (voltage tier) acima do nível da receita e não iniciam o processamento a menos que seu buffer de energia seja grande o suficiente para a criação. Isso significa que eles têm vazão incrivelmente alta e não podem sofrer falhas de energia (powerfail) ou apagar itens (void items). Note que os overclocks são calculados antes dos paralelos para aumentar a velocidade de receitas mais longas.

O fluxo de trabalho geral do <Color id="GREEN">NAC</Color> está listado abaixo. A imagem também é fornecida como referência, embora seja uma leve simplificação, já que nem tudo (ex.: frameboxes emendados) é encaminhado para a Matriz de Montagem de Nanochips. Veja a seção de calibração abaixo para um guia mais detalhado das configurações. 
1. Insira os itens por meio de um barramento de entrada (regular ou de estoque) <u>colorido</u> na sala de controle
2. O <Color id="GREEN">NAC</Color> empacota os itens em CCs e os transfere para uma escotilha VCO da mesma cor
3. Filtre os CCs empacotados com um módulo Divisor de Nanopartículas (Nanopart Splitter) caso não tenha feito isso antes para encaminhá-los ao módulo correto.
4. Os módulos transformam os CCs empacotados em componentes processados (PCs), que não podem ser desempacotados nem sair do <Color id="GREEN">NAC</Color>
5. Junte os PCs na Matriz de Montagem de Nanochips para criar CCs de circuito e encaminhá-los de volta à sala de controle
6. O <Color id="GREEN">NAC</Color> desempacota os CCs de circuito e os transfere para um barramento de saída para coleta
<FloatingImage src="../assets/multis/nac_overview.png" displayWidth="384">
  <ImageAnnotation>
    Uma visão geral do Complexo de Montagem de Nanochips por Fox
  </ImageAnnotation>
</FloatingImage>
<br clear="all"/>

## Matriz de Montagem de Nanochips <ItemImage id="gregtech:gt.blockmachines:9504"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9504" />
</GameScene>
A <Color id="GREEN">Matriz de Montagem de Nanochips (Nanochip Assembly Matrix)</Color> monta CCs de circuito a partir de componentes processados (PCs). Este módulo é sempre a etapa final antes de enviar os CCs de circuito para a sala de controle para serem desempacotados em circuitos reais. A <Color id="GREEN">Matriz de Montagem de Nanochips</Color> tem a menor prioridade entre todos os módulos para preencher seu buffer de energia, e os overclocks perfeitos 2/2 até 5 segundos são baseados no nível de carcaça da receita (recipe casing tier) em vez do nível de tensão da receita (recipe voltage tier). Ambos são exibidos no NEI e costumam ser diferentes entre si.
<br clear="all"/>
<Latex formula="\text{Máx. de Overclocks} = \text{Nível da Escotilha de Energia} - \text{Nível da Carcaça da Receita}"/>

As entradas para a <Color id="GREEN">Matriz de Montagem de Nanochips</Color> podem ficar em VCIs separadas e não precisam ter todas a mesma cor. Também não há restrição na ordem dos componentes, apesar de as receitas parecerem idênticas às receitas da Linha de Montagem (Assembly Line). A cor de saída é baseada no primeiro ingrediente, que geralmente é a placa de circuito ou o PC de revestimento (encasement). 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9504"/><ItemImage id="gregtech:gt.blockmachines:9504"/>
- 25 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 24 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 20 Carcaça de Linha de Montagem de Componentes (Por Nível) <ItemImage id="GoodGenerator:componentAssemblylineCasing"/>
- 12 <ItemLink id="gregtech:gt.blockframes:325"/><ItemImage id="gregtech:gt.blockframes:325"/>
- 8 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 3 <ItemLink id="gregtech:gt.sheetmetal:325"/><ItemImage id="gregtech:gt.sheetmetal:325"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>


| Linha de Circuitos   | Nível da Carcaça    |
|--------------- | --------------- |
| Cristalino (Crystal) | LuV |
| Wetware | ZPM |
| Bioware | UV  |
| Óptico (Optical) | UHV |
| Pico | UEV   |
| Quântico (Quantum) | UIV |
| Planck  | UMV |


## Divisor de Nanopartículas <ItemImage id="gregtech:gt.blockmachines:9510"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9510" />
</GameScene>
O <Color id="GREEN">Divisor de Nanopartículas (Nanopart Splitter)</Color> filtra e organiza todos os CCs. Abra o gerenciador de regras pela interface do controlador para definir regras de roteamento personalizadas com base na cor de entrada, cor de saída, tipo de item e/ou nível de redstone fornecido. No mínimo, deve haver uma ou mais cores de entrada selecionadas e uma ou mais cores de saída selecionadas. O <Color id="GREEN">Divisor de Nanopartículas</Color> não consegue filtrar puramente com base no tipo de item ou mesmo nas versões desempacotadas dos CCs. Se houver vários filtros válidos para um único tipo de item, ele é dividido igualmente entre eles.

A Entrada de Redstone do Divisor (Splitter Redstone Input) é uma escotilha opcional que substitui qualquer interface de malha de nanochip (nanochip mesh interface casing) no topo da estrutura e atua como um receptor externo de redstone. A intensidade do sinal de redstone recebido é associada ao canal configurado na interface da escotilha para gerenciar regras. 
<br clear="all"/>

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9510"/><ItemImage id="gregtech:gt.blockmachines:9510"/>
- 37 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 18 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 10 <ItemLink id="gregtech:gt.blockframes:765"/><ItemImage id="gregtech:gt.blockframes:765"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9515"/> (qualquer interface superior) <ItemImage id="gregtech:gt.blockmachines:9515"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>

## Aparelho de Preparação de Peças <ItemImage id="gregtech:gt.blockmachines:9505"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9505" />
</GameScene>
O <Color id="GREEN">Aparelho de Preparação de Peças (Part Preparation Apparatus)</Color> processa CCs de SMD. Este módulo é obrigatório para todas as linhas de circuitos.
<br clear="all"/>

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9505"/><ItemImage id="gregtech:gt.blockmachines:9505"/>
- 44 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 20 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 17 <ItemLink id="gregtech:gt.blockframes:979"/><ItemImage id="gregtech:gt.blockframes:979"/>
- 8 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 4 <ItemLink id="gregtech:gt.blockcasingsNH:10"/><ItemImage id="gregtech:gt.blockcasingsNH:10"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>

## Traçador de Fios de Nanoprecisão <ItemImage id="gregtech:gt.blockmachines:9509"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9509" />
</GameScene>
O <Color id="GREEN">Traçador de Fios de Nanoprecisão (Nanoprecision Wire Tracer)</Color> processa CCs de fios (wire). Este módulo é obrigatório para todas as linhas de circuitos
<br clear="all"/>

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9509"/><ItemImage id="gregtech:gt.blockmachines:9509"/>
- 46 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 28 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 25 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 20 <ItemLink id="gregtech:gt.blockframes:985"/><ItemImage id="gregtech:gt.blockframes:985"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>

## Câmara de Corte de Nanoprecisão <ItemImage id="gregtech:gt.blockmachines:9508"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9508" />
</GameScene>
A <Color id="GREEN">Câmara de Corte de Nanoprecisão (Nanoprecision Cutting Chamber)</Color> processa CCs de parafusos (bolt), caixas de estrutura (frame box), chips de memória (memory chip) e wafers. Este módulo é obrigatório para todas as linhas de circuitos.
<br clear="all"/>

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9508"/><ItemImage id="gregtech:gt.blockmachines:9508"/>
- 31 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 28 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 24 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 21 <ItemLink id="gregtech:gt.blockframes:129"/><ItemImage id="gregtech:gt.blockframes:129"/>
- 16 <ItemLink id="gregtech:gt.blockcasings9:12"/><ItemImage id="gregtech:gt.blockcasings9:12"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>
- 1+ Escotilha de Entrada (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:50"/>

## Dispositivo de Imersão de Placa Inteira <ItemImage id="gregtech:gt.blockmachines:9506"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9506" />
</GameScene>
O <Color id="GREEN">Dispositivo de Imersão de Placa Inteira (Full-Board Immersion Device)</Color> processa CCs de placas de circuito limpando-os em seu fluido de imersão correspondente. As receitas não consomem nada do fluido de imersão, mas sim aumentam a impureza em até 100%. Uma impureza maior aumenta o consumo de energia do módulo em até 300% até que ele seja drenado, seja manualmente pela interface do controlador ou acionando a descarga automática (auto-flush) em um nível percentual configurado. A descarga automática deve ficar entre 1-100%, então o tanque eventualmente precisará ser reabastecido.

Há quatro fluidos de imersão disponíveis, mas o tanque interno só consegue armazenar um por vez. Forneça entre 500,000L e 1,000,000L de fluido de imersão por meio de uma escotilha de entrada comum para começar. O excesso de fluido de imersão NÃO é consumido e ter qualquer quantidade abaixo do máximo aumenta a taxa na qual a impureza aumenta, como visto na equação a seguir. A contagem total de itens é acumulada entre as iterações, então a impureza é adicionada uma vez a cada 1,000 itens, independentemente da receita ou do tamanho do lote. 
<br clear="all"/>

<Latex formula="+\text{Impureza}\% = \frac{10,000,000,000,000 \times \lfloor \text{Itens} \div 1,000 \rfloor}{\text{Fluido de Imersão}^{2.5}}"/>

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9506"/><ItemImage id="gregtech:gt.blockmachines:9506"/>
- 52 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 27 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 19 <ItemLink id="miscutils:blockFrameGtOctiron"/><ItemImage id="miscutils:blockFrameGtOctiron"/>
- 10 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>
- 1+ Escotilha de Entrada (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:50"/>

| Placa de Circuito   | Fluido de Imersão    |
|--------------- | --------------- |
| Elite (Cristalino / Crystal)   | Cloreto de Ferro III (Iron III Chloride)   |
| Wetware   | Meio Catalisador de Crescimento (Growth Catalyst Medium)   |
| Bioware   | Meio Bio Catalisador Esterilizado (Sterilized Bio Catalyst Medium)   |
| Óptico (Optical)   | Ácido Prismático (Prismatic Acid)   |

----------

| Fluido de Imersão | +Impureza% | Vida Útil Máx. |
| --------------- | --------------- | --------------- |
| 500,000L | 0.056% a cada 1k | 1,786,000 Itens |
| 750,000L | 0.021% a cada 1k | 4,872,000 Itens |
| 1,000,000L | 0.010% a cada 1k | 10,000,000 Itens |

----------


| Impureza | EU/t |
| -------------- | --------------- |
| 0-15% | 70% + (2 x Impureza%) |
| 15-65% | 100% |
| 65-100% | 100% + (2 x Impureza%) |

## Encapsulador de Revestimento Nanométrico <ItemImage id="gregtech:gt.blockmachines:9513"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9513" />
</GameScene>

O <Color id="GREEN">Encapsulador de Revestimento Nanométrico (Nanometer Encasement Wrapper)</Color> processa CCs de chapas (sheet) e caixas de estrutura (framebox). Este módulo é o mais difícil de filtrar porque a maioria das receitas tem múltiplas entradas e as saídas costumam ser necessárias em vários locais diferentes. Este módulo é obrigatório para todas as linhas de circuitos. 
<br clear="all"/>

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9513"/><ItemImage id="gregtech:gt.blockmachines:9513"/>
- 47 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 40 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 32 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 32 <ItemLink id="gregtech:gt.blockframes:391"/><ItemImage id="gregtech:gt.blockframes:391"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>

## Divisor de Fios Supercondutores <ItemImage id="gregtech:gt.blockmachines:9511"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9511" />
</GameScene>
O <Color id="GREEN">Divisor de Fios Supercondutores (Superconductive Strand Splitter)</Color> processa CCs de supercondutores (superconductor) ao custo de 1,000 L/s de super refrigerante (super coolant) enquanto ativo. Este módulo não é obrigatório para a linha de circuitos pico/quânticos. 
<br clear="all"/>

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9511"/><ItemImage id="gregtech:gt.blockmachines:9511"/>
- 40 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 29 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 24 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 16 <ItemLink id="gregtech:gt.blockcasings.cyclotron_coils:8"/><ItemImage id="gregtech:gt.blockcasings.cyclotron_coils:8"/>
- 6 <ItemLink id="gregtech:gt.blockcasings.cyclotron_coils:7"/><ItemImage id="gregtech:gt.blockcasings.cyclotron_coils:7"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>
- 1+ Escotilha de Entrada (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:50"/>

## Matriz de Gravação de Altíssima Energia <ItemImage id="gregtech:gt.blockmachines:9507"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9507" />
</GameScene>
A <Color id="GREEN">Matriz de Gravação de Altíssima Energia (Ultra-High Energy Etching Array)</Color> processa CCs cristalinos com sua própria escotilha de fonte de laser (laser source hatch). Em um NAC cristalino totalmente calibrado, o consumo de energia do módulo é dividido por $$\log_4(\text{Amperes})$$ da escotilha de fonte de laser e a duração das receitas é dividida por $$\text{Nível de Tensão} - 9$$. Este módulo não é obrigatório para as linhas de circuitos ópticos ou pico/quânticos. 
<br clear="all"/>

| Amperagem   | EU/t    |
|--------------- | --------------- |
| 256   | 100%   |
| 1,024   | 50.0%   |
| 4,096   | 33.3%   |
| 16,384   | 25.0%   |
| 65,536   | 20.0%   |
| 262,144   | 16.7%   |
| 1,048,576   | 14.3%   |
| 4,194,304   | 12.5%   |
| 16,777,216   | 11.1%   |

| Tensão   | Duração    |
|--------------- | --------------- |
| UEV   | 100%   |
| UIV   | 50%   |
| UMV   | 33%   |
| UXV   | 25%   |


### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9507"/><ItemImage id="gregtech:gt.blockmachines:9507"/>
- 28 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 24 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 17 <ItemLink id="gregtech:gt.blockframes:582"/><ItemImage id="gregtech:gt.blockframes:582"/>
- 13 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 9 <ItemLink id="gtnhlanth:casing.shielded_accelerator"/><ItemImage id="gtnhlanth:casing.shielded_accelerator"/>
- 4 <ItemLink id="gregtech:gt.blockglass1:3"/><ItemImage id="gregtech:gt.blockglass1:3"/>
- 1 Escotilha de Fonte de Laser <ItemImage id="gregtech:gt.blockmachines:15230"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>

## Coordenador Biológico Acelerado <ItemImage id="gregtech:gt.blockmachines:9514"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9514" />
</GameScene>
O <Color id="GREEN">Coordenador Biológico Acelerado (Accelerated Biological Coordinator)</Color> processa CCs vivos (living). Ele não consome nenhum meio catalisador de crescimento (growth catalyst medium) em um NAC wetware totalmente calibrado e não consome nenhum meio bio catalisador esterilizado (sterilized bio catalyst medium) em um NAC bioware totalmente calibrado. Este módulo não é obrigatório para as linhas de circuitos cristalinos, ópticos ou pico/quânticos. 
<br clear="all"/>

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9514"/><ItemImage id="gregtech:gt.blockmachines:9514"/>
- 37 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 36 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 36 <ItemLink id="gregtech:gt.blockframes:329"/><ItemImage id="gregtech:gt.blockframes:329"/>
- 20 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>
- 1+ Escotilha de Entrada (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:50"/>

## Organizador Otimizado Opticamente <ItemImage id="gregtech:gt.blockmachines:9512"/>
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:9512" />
</GameScene>
O <Color id="GREEN">Organizador Otimizado Opticamente (Optically Optimized Organizer)</Color> processa CCs ópticos limpando-os em dois tipos de água purificada entre o grau 3 e o grau 8, inclusive. Cada água purificada concede um bônus ao módulo, conforme visto na tabela a seguir. Efeitos semelhantes acumulam multiplicativamente entre si e todos os efeitos são aplicados duas vezes em um NAC óptico totalmente calibrado. Este módulo não é obrigatório para as linhas de circuitos cristalinos, wetware, bioware ou pico/quânticos. 

| Água | Custo | Bônus |
| --------------- | --------------- | --------------- |
| Grau 3 | 1,000 L/s | x0.8 Custo de Água |
| Grau 4 | 800 L/s | x0.6 Custo de Água |
| Grau 5 | 800 L/s | x0.9 Duração |
| Grau 6 | 600 L/s | x0.7 Duração |
| Grau 7 | 600 L/s | x0.9 EU/t |
| Grau 8 | 400 L/s | x0.7 EU/t |

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:9512"/><ItemImage id="gregtech:gt.blockmachines:9512"/>
- 55 <ItemLink id="gregtech:gt.blockcasings12:2"/><ItemImage id="gregtech:gt.blockcasings12:2"/>
- 49 <ItemLink id="gregtech:gt.blockcasings12:1"/><ItemImage id="gregtech:gt.blockcasings12:1"/>
- 48 <ItemLink id="gregtech:gt.blockframes:976"/><ItemImage id="gregtech:gt.blockframes:976"/>
- 40 <ItemLink id="gregtech:gt.blockglass1:8"/><ItemImage id="gregtech:gt.blockglass1:8"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9501"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9501"/>
- 0+ <ItemLink id="gregtech:gt.blockmachines:9502"/> (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:9502"/>
- 1+ Escotilha de Entrada (qualquer interface base) <ItemImage id="gregtech:gt.blockmachines:50"/>
----------
## Calibração:
O <Color id="GREEN">NAC</Color> registra cada circuito fabricado na Matriz de Montagem de Nanochips (NAM) para rastrear a frequência de cada tipo de circuito dentre os últimos 100,000 circuitos. O histórico de circuitos é atualizado apenas uma vez a cada 1,000 circuitos e substitui as informações mais antigas primeiro. Veja o histórico atual de circuitos e o progresso em direção aos próximos 1,000 circuitos pela interface do controlador.

Assim que uma quantidade suficiente do mesmo tipo de circuito é fabricada, o <Color id="GREEN">NAC</Color> é calibrado para aquela linha de circuitos e ganha até três bônus cumulativos, conforme visto nas tabelas a seguir. Apenas uma calibração pode ficar ativa por vez, e níveis mais altos têm prioridade maior sobre os mais baixos. Cada nível de calibração tem seu próprio prefixo exclusivo que é adicionado ao nome da máquina dentro da interface do controlador para ajudar a identificar o que está ativo no momento. Recomenda-se construir um <Color id="GREEN">NAC</Color> por linha de circuitos para maximizar os bônus de calibração. 

Os detalhes sobre a calibração são muito específicos para cada tipo de circuito e são detalhados demais para explicar aqui, então dê uma olhada na [Página da Wiki do NAC](https://wiki.gtnewhorizons.com/wiki/Nanochip_Assembly_Complex) para mais informações!