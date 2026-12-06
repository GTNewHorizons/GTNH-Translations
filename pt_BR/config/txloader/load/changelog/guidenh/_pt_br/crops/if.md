---
item_ids:
- gregtech:gt.blockmachines:28055
navigation:
  title: Fazenda Industrial
  parent: crops.md
  icon: gregtech:gt.blockmachines:28055
categories:
- Crops
- New Multiblocks
author: Skorched
date: 2026-05-24
---

# Fazenda Industrial
Em certo ponto do jogo, seus antigos gerenciadores de cultivos começam a ter dificuldades se você realmente tentar levá-los ao limite. O CropsNH vem com sua própria solução, a <Color id="GREEN">Fazenda Industrial</Color>

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:28055" />
</GameScene>
A <Color id="GREEN">Fazenda Industrial</Color> é um multibloco de nível MV para o cultivo e colheita em massa de plantações. A <Color id="GREEN">Fazenda Industrial</Color> só pode cultivar um único tipo de planta por vez, mas a capacidade aumenta significativamente com o nível dos canteiros de sementes e o comprimento da máquina. A <Color id="GREEN">Fazenda Industrial</Color> simula o crescimento dos cultivos dentro da máquina como se estivessem colocados fisicamente no mundo. As únicas entradas são água, energia e, potencialmente, fertilizante se houver uma unidade de fertilização presente. As saídas escalam com os atributos médios do cultivo, quaisquer bônus ambientais e bônus das unidades de melhoria. Existem 5 unidades de melhoria exclusivas para escolher e de 1 a 12 slots de melhoria com base no comprimento da máquina, mas elas devem corresponder exatamente ao nível dos canteiros de sementes. 
<br clear="all"/>
## Construção:
O comprimento da <Color id="GREEN">Fazenda Industrial</Color> varia de 3 a 14 blocos de comprimento com base no nível dos canteiros de sementes. As unidades de melhoria são limitadas a qualquer caixa de estrutura de madeira na camada superior da estrutura e devem corresponder exatamente ao nível dos canteiros de sementes. Barramentos/escotilhas são limitados às carcaças agrícolas de tijolos no centro de qualquer uma das extremidades da estrutura. O vidro determina o nível máximo da escotilha de energia. Escotilhas de energia a laser não são suportadas, mas pode haver várias escotilhas de energia multi-amp se houver uma unidade de aceleração de crescimento com overclock presente. Caso contrário, pode haver várias escotilhas de energia comuns conforme necessário. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura com os subcanais "if_tier" e "glass" para especificar o nível da máquina e o nível do vidro, respectivamente. As unidades de melhoria não são colocadas automaticamente, a menos que o subcanal "if_upgrade" esteja definido como 1.

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:28055" /> <ItemImage id="gregtech:gt.blockmachines:28055" />
- 26-48 <ItemLink id="cropsnh:cropsnh.casings1" /> <ItemImage id="cropsnh:cropsnh.casings1" />
- 4-48 Vidro por Nível <ItemImage id="bartworks:BW_GlasBlocks:15" />
- 3-36 Canteiro de Sementes (por Nível) <ItemImage id="cropsnh:cropsnh.seedBed:2" />
- 1-12 <ItemLink id="gregtech:gt.blockframes:809" /> <ItemImage id="gregtech:gt.blockframes:809" />
- 0-12 Unidade de Melhoria (qualquer caixa de estrutura de madeira) <ItemImage id="cropsnh:cropsnh.environmentalEnhancementUnit:2" />
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 1+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 1+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes:
A <Color id="GREEN">Fazenda Industrial</Color> pode compartilhar cada um de seus lados para economizar carcaças, vidro e barramentos/escotilhas. Sobrepor a camada superior com outra diretamente acima e de cabeça para baixo é o método mais eficaz e altamente recomendado, pois compartilha um conjunto inteiro de unidades de melhoria. 

## Uso:
> [!WARNING]
> Esta seção é relativamente pesada em matemática, mas o texto pode ser usado para dar uma ideia geral de como cada coisa é medida se você não precisar do cálculo direto

A <Color id="GREEN">Fazenda Industrial</Color> funciona em um ciclo fixo de 5 segundos, independentemente do nível ou comprimento. No início de cada ciclo, a <Color id="GREEN">Fazenda Industrial</Color> consome água da escotilha de entrada e, potencialmente, fertilizante do barramento de entrada se houver uma unidade de fertilização presente. A quantidade consumida depende da capacidade total de sementes da máquina, conforme visto nas equações a seguir. Não importa quantas sementes estejam realmente dentro da máquina. 
<Latex formula="\text{Água/Ciclo (L) = \lceil \text{Capacidade de Sementes} \times 2^{\text{OC}} \times \frac{100}{256} \rceil" />
<Latex formula="\text{Fertilizante/Ciclo (L)} = \lceil \text{Capacidade de Sementes} \times 2^{\text{OC}} \times \frac{100}{256} \rceil "/>

A <Color id="GREEN">Fazenda Industrial</Color> simula o crescimento dos cultivos dentro dela e escala o resultado médio. Ela usa todas as mesmas equações dos cultivos no mundo físico, exceto que o bônus de hidratação e o bônus de céu são ambos maximizados automaticamente. Ela não exige acesso direto ao céu nem se importa com o clima. Comece somando todos os vários bônus ambientais para encontrar o valor de nutrientes do cultivo. 
<Latex scale="0.8" formula="\text{Bônus de Umidade} = \text{Max} \Bigg( 0,\text{ Min} \Bigg( 1,\frac{\text{Umidade do Bioma\%} - 0.5}{0.3 }\Bigg)\Bigg) \times 14"/>

<Latex scale="0.8" formula="\text{Bônus de Bioma} = \text{Min}(2\text{, Preferências de Bioma Atendidas}) \times 14"/>
<Latex scale="0.8" formula="\text{Nutrientes} = 17.9 + \text{Bônus de Fertilização} + \text{Max}(\text{Bônus de Umidade, Bônus de Bioma})" />

> [!NOTE]
> <Color id="GREEN">Bônus de Fertilização </Color> é 1 se não for fertilizado, ou 1,5 se for fertilizado

Em seguida, calcule a porcentagem geral de crescimento dos cultivos a partir de sua velocidade de crescimento e multiplicador de crescimento. Eles dependem principalmente do valor de nutrientes e dos atributos médios do cultivo, conforme visto nas equações a seguir. Observe que a unidade de fertilização aumenta o multiplicador de crescimento em 50%, além do bônus de fertilização acima. O crescimento máximo por ciclo é de 100%, mesmo que os cultivos pudessem teoricamente crescer mais em menos de 5 segundos. 
<Latex scale="0.65" formula="\text{Velocidade de Crescimento} (\text{Nutrientes} \geq \text{Nível do Cultivo} \times 2) = \frac{(6 + \text{Crescimento do Cultivo}) \times (100 + \text{Nutrientes} - 10 \times \text{Nível do Cultivo})}{100}" />
<Latex scale="0.65" formula="\text{Velocidade de Crescimento} (\text{Nutrientes}< \text{Nível do Cultivo} \times 2) = \text{Max}\Biggl(0,\frac{(6 + \text{Crescimento do Cultivo}) \times (100 + 4 \times (\text{Nutrientes} - 10 \times \text{Nível do Cultivo}))}{100}\Biggr)" />
<Latex scale="0.65" formula="\text{Mult. de Crescimento} = (1 + \text{Unidades de Aceleração de Crescimento}) \times {\text{Bônus de Fertilização}} \times 2^{\text{OC}}" />

> [!NOTE]
> $$\text{OC}$$ aqui refere-se à quantidade de overclocks

<Latex scale="0.65" formula="\text{Crescimento\%} = \text{Min} \Bigg( 1, \frac{1}{\lceil \text{Pontos de Crescimento do Cultivo} \div (\text{Velocidade de Crescimento} \times \text{Mult. de Crescimento} \times (100 \div 256)) \rceil} \Bigg)" />

Por fim, calcule a saída geral a partir do bônus aditivo e do bônus multiplicativo. Eles dependem principalmente dos atributos médios do cultivo e são impulsionados mais uma vez pela unidade de fertilização. É aqui também que são aplicados o bônus do canteiro de sementes e os bônus da unidade de colheita avançada.

<Latex scale="0.60" formula="\text{Bônus Aditivo} = 0.01 \times (\text{Ganho do Cultivo} + 1)" />
<Latex scale="0.60" formula="\text{Mult. Bônus} = (\text{Taxa de Drop do Cultivo})^{\text{Nível do Cultivo}} \times 1.03^{\text{Ganho do Cultivo}} \times (1 + \text{Bônus do Canteiro} + 0.5_{\text{fertilizante}}) \times (1 + 0.2 \times \text{Unidades de Colheita})"/>
<Latex scale="0.60" formula="\text{Saída} = (\text{Tamanho da Pilha de Saída} + \text{Bônus Aditivo})\times \text{Chance Base de Saída} \times \text{Mult. Bônus} \times \text{Crescimento}\%" />

## Unidades de Melhoria:
A <Color id="GREEN">Fazenda Industrial</Color> pode ser equipada com várias unidades de melhoria para aprimorar a taxa de crescimento dos cultivos e o desempenho geral da máquina. Existem 5 unidades de melhoria exclusivas para escolher e de 1 a 12 slots de melhoria com base no comprimento da máquina, já que elas são limitadas às caixas de estrutura de madeira na camada superior da estrutura. O nível das unidades de melhoria deve corresponder exatamente ao nível dos canteiros de sementes. 
- <ItemImage id="cropsnh:cropsnh.advancedHarvestingUnit:2" /> __Unidade de Colheita Avançada (MV+)__: Esta unidade aumenta a quantidade de drops em +20% e o consumo de energia em +50% por unidade. Unidades de nível superior oferecem exatamente os mesmos benefícios. Só pode haver 2 unidades de colheita avançada por estrutura
- <ItemImage id="cropsnh:cropsnh.fertilizerUnit:2" /> __Unidade de Fertilização (MV+)__: Esta unidade exige que a <Color id="GREEN">Fazenda Industrial</Color> sempre consuma <Color id="GREEN">Fertilizante Enriquecido</Color> no início de cada ciclo para impulsionar a produção de saída. Ela também impede que fertilizantes em item sejam usados na máquina. Isso aumenta a velocidade de crescimento em x1,5, o número de drops em +50% e o consumo de energia em +50%, mas interrompe o processamento se acabar. Unidades de nível superior oferecem exatamente os mesmos benefícios, mas exigem mais fertilizante enriquecido por ciclo. Só pode haver 1 unidade de fertilização por estrutura
- <ItemImage id="cropsnh:cropsnh.environmentalEnhancementUnit:2" /> __Unidade de Aprimoramento Ambiental (MV+)__: Esta unidade desbloqueia um slot de módulo ambiental na GUI do controlador e aumenta o consumo de energia em +50% por unidade. Os módulos ambientais alteram a temperatura simulada e/ou o bioma dentro da máquina para fornecer aos cultivos condições ideais de crescimento. Unidades de nível superior oferecem exatamente os mesmos benefícios. Só pode haver 2 unidades de aprimoramento ambiental por estrutura
- <ItemImage id="cropsnh:cropsnh.growthAccelerationUnit:2" /> __Unidade de Aceleração de Crescimento (MV+)__: Esta unidade aumenta a velocidade de crescimento dos cultivos em +100% e o consumo de energia em +125% por unidade. Esta unidade é incompatível com a unidade de aceleração de crescimento com overclock e unidades de nível superior oferecem exatamente os mesmos benefícios. Não há limite para a quantidade de unidades de aceleração de crescimento por estrutura
- <ItemImage id="cropsnh:cropsnh.overclockedGrowthAccelerationUnit:7" /> __Unidade de Aceleração de Crescimento com Overclock (ZPM+)__: Esta unidade desbloqueia a capacidade de usar <Color id="RED">Escotilhas de Energia Multi-Amp</Color> e permite que a <Color id="GREEN">Fazenda Industrial</Color> receba overclock com energia suficiente, de forma semelhante a outros multiblocos. A tensão base depende do nível dos canteiros de sementes. Cada overclock dobra a produção de saída, o consumo de água e o consumo de fertilizante sem afetar a duração base do ciclo. Esta unidade é incompatível com a unidade de aceleração de crescimento e unidades de nível superior oferecem exatamente os mesmos benefícios. Só pode haver 1 unidade de aceleração de crescimento com overclock por