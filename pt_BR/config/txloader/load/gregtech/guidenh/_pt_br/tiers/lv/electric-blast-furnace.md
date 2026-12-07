---
item_ids:
    gregtech:gt.blockmachines:1000
navigation:
    title: Alto-Forno Elétrico
    parent: ./tier-lv-index.md
    icon: gregtech:gt.blockmachines:1000
quest_ids:
- AAAAAAAAAAAAAAAAAAAATQ
---

# Alto-Forno Elétrico

<GameScene interactive={true} wrap="square" align="right" width="380" height="300" >
  <ImportStructure src="/assets/structures/ebf_ponder.snbt" />
  <ImportPonder src="/assets/ponders/ebf_ponder.json" />
</GameScene>

## <ItemImage id="gregtech:gt.blockmachines:1000"/> Alto-Forno Elétrico

```filetree
|-- **Fonte**:              [GregTech5u](https://github.com/GTNewHorizons/GT5-Unofficial/blob/master/src/main/java/gregtech/common/tileentities/machines/multi/MTEElectricBlastFurnace.java)
|-- **Tipo de Máquina**:    Alto-Forno
|-- **Nível**:              [LV](./tier-lv-index.md)
|-- **Detalhes**
|   |-- **Tamanho**:                3x3x4
|   |-- **Válvulas de Energia**:    Padrão
|   |-- **[Overclocks](../../tierskipping-overcloking-parallels/overclocking.md)**: Imperfeito
|   \-- **Poluição**:               400 gibbl/s
|-- [Página da Wiki](https://wiki.gtnewhorizons.com/wiki/Electric_Blast_Furnace)
\-- Missão: <QuestLink id="AAAAAAAAAAAAAAAAAAAATQ=="/>
```

O <ItemImage id="gregtech:gt.blockmachines:1000" /> **Alto-Forno Elétrico** (**EBF**) é um [multibloco](/gtnh-basics/multiblocks.md) de nível [LV](./tier-lv-index.md)
para fundir pós em lingotes a uma temperatura mais alta do que fornalhas padrão. 

O EBF é uma melhoria direta do <ItemImage id="gregtech:gt.blockmachines:140" /> Bricked Blast Furnace, pois funciona com eletricidade em vez de combustíveis queimáveis e pode processar materiais de níveis mais altos. 

As bobinas de aquecimento na estrutura determinam a capacidade de calor da máquina e a(s) válvula(s) de energia determinam a 
tensão. Melhore ambas para desbloquear novas receitas e fazer [overclock](../../tierskipping-overcloking-parallels/overclocking.md) na máquina. 

O EBF segue os comportamentos padrão de multiblocos, como liberar poluição por uma válvula silenciadora, 
exigir manutenção ocasionalmente e descartar ingredientes em caso de falha de energia. 
Itens e fluidos são inseridos/extraídos através de barramentos e válvulas, respectivamente.

<RecipesFor id="gregtech:gt.blockmachines:1000" input="gregtech:gt.blockcasings:11" />

# Construção
O EBF é construído com <ItemImage id="gregtech:gt.blockcasings:11" /> **Heat Proof Machine Casings** nas camadas superior e inferior e bobinas de aquecimento nas duas camadas do meio. 

As bobinas de aquecimento determinam a capacidade de calor da máquina e devem ser todas do mesmo nível para que a estrutura se forme.

Barramentos/válvulas só podem substituir os revestimentos na camada inferior, exceto pela válvula silenciadora, que é restrita ao revestimento central superior. 
Outra exceção é a válvula de saída, que coleta fluidos quando está na camada inferior e gases quando está na camada superior. A quantidade de gás recuperada depende do nível da válvula silenciadora. 

O EBF opera no [nível de tensão](../../power/voltage-tiers.md) da válvula de energia, mas pode fazer overclock para o próximo nível de tensão com duas delas. 

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "coil" para especificar o nível das bobinas de aquecimento. 

| Requer                                                                                          |
|:------------------------------------------------------------------------------------------------|
| 1 <ItemImage id="gregtech:gt.blockmachines:1000" /> **Alto-Forno Elétrico** (controlador)       |
| 16 <ItemImage id="gregtech:gt.blockcasings5" /> **Bobina de Aquecimento**[^one]                 |
| 0-15 <ItemImage id="gregtech:gt.blockcasings:11" /> **Heat Proof Machine Casing**               |
| 1+ <ItemImage id="gregtech:gt.blockmachines:41" /> **Válvula de Energia** (qualquer base)       |
| 1 <ItemImage id="gregtech:gt.blockmachines:90" /> **Válvula de Manutenção** (qualquer base)     |
| 1 <ItemImage id="gregtech:gt.blockmachines:91" /> **Válvula Silenciadora** (centro do topo)     |
| 0+ <ItemImage id="gregtech:gt.blockmachines:71" /> **Barramento de Entrada** (qualquer base)    |
| 0+ <ItemImage id="gregtech:gt.blockmachines:51" /> **Válvula de Entrada** (qualquer base)       |
| 0+ <ItemImage id="gregtech:gt.blockmachines:81" /> **Barramento de Saída** (qualquer base)      |
| 0+ <ItemImage id="gregtech:gt.blockmachines:61" /> **Válvula de Saída** (qualquer topo/base)    |
[^one]: Este é um componente **POR NÍVEL**.

> [!WARNING]
> Válvulas de energia multi-amp e laser não são suportadas.

## Compartilhamento de Paredes (Wallsharing)

<GameScene interactive={true} width="240" height="240" zoom="1.2" wrap="square" align="right" >
  <ImportStructure src="/assets/structures/quad_ebf.snbt" />
  <ImportStructure src="/assets/structures/side_qebf.snbt" x="-8" />
  <RemoveBlocks id="Railcraft:residual.heat" />
</GameScene>

EBFs podem compartilhar cada um de seus lados para economizar em revestimentos, bobinas de aquecimento e barramentos/válvulas. 
Sobrepor EBFs lado a lado é o mais eficaz e altamente recomendado, pois economiza uma quantidade significativa de 
bobinas de aquecimento e reduz o custo de EBFs adicionais.

Por exemplo, um EBF quádruplo compartilhado requer apenas 42 bobinas de aquecimento para construir, em vez de todas as 64. 
A única desvantagem é a dificuldade em melhorar as bobinas de aquecimento, pois todas precisam ser do mesmo nível para que a(s) estrutura(s) se forme(m). 

Compartilhar uma válvula de manutenção, um barramento de saída e uma válvula de entrada também é bastante útil, mas NÃO compartilhe válvulas de energia, pois o EBF frequentemente precisa fazer overclock para um nível de tensão mais alto, o que usa o máximo de 4A de duas válvulas de energia. Dividir isso entre duas máquinas simplesmente não é possível e faz com que uma delas sofra falha de energia. 

Para alcançar facilmente os barramentos e válvulas sem ter que passar sua logística por baixo da máquina, você pode optar por girar o bloco controlador em 90 graus com uma chave inglesa e construir o EBF quádruplo de lado.

> [!CAUTION]
> Existem alguns perigos potenciais para multiblocos do GregTech que podem fazê-los sofrer falha de energia ou até ++**explodir**++. 
> * Não exponha o EBF à chuva. 
> * Não bloqueie a válvula silenciadora com nenhum tipo de bloco, cabo ou tubo. 
> * Não exceda o nível de tensão das válvulas de energia. 
> * Forneça energia consistente durante toda a receita. 
> * Certifique-se de que haja espaço para todas as saídas se a proteção contra descarte (void protection) estiver ativada.

# Uso
O EBF está finalmente pronto para uso assim que a estrutura for formada e todos os problemas de manutenção forem reparados. No entanto, não há receitas LV, apesar de o jogador ter acesso apenas a válvulas de energia LV; processar <ItemImage id="gregtech:gt.metaitem.01:11305" /> aço e <ItemImage id="gregtech:gt.metaitem.01:11019" /> alumínio requer pelo menos energia MV. 

A solução é construir duas válvulas de energia na estrutura para fazer [overclock](../../tierskipping-overcloking-parallels/overclocking.md) na máquina para o próximo nível de tensão. Válvulas de energia normalmente puxam apenas 1A de energia, mas são capazes de puxar até 2A para cenários como este. Isso significa que duas válvulas de energia podem puxar 4A de energia, ou o equivalente a 1A do próximo nível de tensão.

Fornecer 4A contínuos de energia requer pelo menos quatro turbinas a vapor de [bloco único](../../singleblock/singleblock-index.md) <ItemImage id="gregtech:gt.blockmachines:1115" /> por perto. As receitas de aço e alumínio consomem apenas 120 EU/t, então pode haver alguma perda de cabo, mas não muita. 

A seguir estão os dois métodos para atender a esses requisitos de energia e operar o EBF. Ambos assumem que o jogador **NÃO** está usando fios supercondutores, que têm perda de cabo zero independentemente da amperagem ou distância.

## Método 1: Minimizar a Perda de Cabo
<GameScene interactive={true} width="240" height="240" zoom="1.5">
  <ImportStructure src="/assets/structures/powering_ebf_1.snbt" />
  <RemoveBlocks id="Railcraft:residual.heat" />
</GameScene>

Coloque <u>quatro</u> turbinas a vapor perto das válvulas de energia para manter as perdas no mínimo.
- Apenas quatro turbinas a vapor necessárias.
- Não pode alimentar mais nada.
- Menor perda de cabo.

## Método 2: Compensar a Perda de Cabo com Buffer
<GameScene interactive={true} width="240" height="240" zoom="1.5">
  <ImportStructure src="/assets/structures/powering_ebf_2.snbt" />
  <RemoveBlocks id="Railcraft:residual.heat" />
</GameScene>

Coloque um <ItemImage id="gregtech:gt.blockmachines:171" /> Battery Buffer com 4+ slots perto das válvulas de energia para cobrir qualquer perda com turbinas extras.
- Cinco ou mais turbinas a vapor necessárias.
- Baterias e cabos de alta amperagem necessários.
- Pode alimentar outras máquinas.
- Maior perda de cabo.

## Capacidade de Calor
As bobinas de aquecimento construídas na estrutura determinam a capacidade de calor do EBF e, portanto, quais receitas ele pode executar. Use um <ItemImage id="gregtech:gt.metaitem.01:32762" /> Portable Scanner no controlador para ver sua capacidade de calor atual e o [NEI](/introduction/introduction-index.md) para ver a capacidade mínima de calor de uma receita. 

Por exemplo, um EBF de cuproníquel tem uma capacidade de calor de 1.801K, o que é mais do que suficiente para fundir aço (1.000K) e alumínio (1.300K), mas **NÃO** <ItemImage id="gregtech:gt.metaitem.01:11856" /> silício de grau solar (2.273K). Há também um bônus de calor de +100K para cada nível de tensão acima de MV, conforme visto no gráfico a seguir:

<LineChart title="Bônus de Calor" categories="LV,MV,HV,EV,IV,LuV,ZPM,UV,UHV,UEV,UIV,UMV,UXV,MAX,MAX+" yAxisUnit="K" width="600">
  <Series name="Calor" data="0,0,100,200,300,400,500,600,700,800,900,1000,1100,1200,1300" color="#E15759"/>
</LineChart>

Exceder a capacidade mínima de calor de uma receita concede dois bônus separados. O primeiro é um desconto de energia de 5% (**multiplicativo**) para cada 900K acima. O segundo é um [overclock perfeito](../../tierskipping-overcloking-parallels/overclocking.md#perfect-overclocking-44) para cada 1.800K acima. Este último é particularmente forte porque o EBF normalmente executa overclocks imperfeitos, que têm metade da eficácia pela mesma quantidade de energia.

> [!NOTE]
> *Overclock Imperfeito* - Consome 4x a potência para 2x a velocidade (4/2).
> *Overclock Perfeito* - Consome 4x a potência para 4x a velocidade (4/4).

Por exemplo, considere fundir <ItemImage id="TConstruct:materials:12" /> **Alumínio Bruto** (1.300K) com energia HV e <ItemImage id="gregtech:gt.blockcasings5:2" /> **Bobinas de Nicromo**. A receita base com nitrogênio consome 144.000 EU durante 60 segundos a uma taxa de 120 EU/t. A capacidade de calor do EBF é de 3.701K, ou exatamente 2.401K acima da capacidade mínima de calor da receita. Isso significa que há dois descontos de energia de 5% e um overclock perfeito. O resultado é uma receita que consome apenas 130.200 EU durante 15 segundos a uma taxa de 120 EU/t x 0,95 x 0,95 x 4 = 434 EU/t.

> [!TIP]
> * Pode haver mais de um barramento/válvula de entrada, o que pode ser útil para armazenar as várias entradas de fluidos (ex.: hidrogênio, oxigênio, nitrogênio, hélio). Uma válvula de entrada quádrupla também funciona muito bem assim que for desbloqueada em EV.
> * É altamente recomendável construir EBFs adicionais conforme a demanda aumenta. Os tempos das receitas são intencionalmente longos no GTNH para forçar o jogador a expandir sua infraestrutura.
> * Frequentemente há mais de uma receita para o mesmo material, então navegue periodicamente pelo [NEI](/introduction/introduction-index.md) para encontrar a melhor para você. Por exemplo, a maioria dos lingotes tem uma receita com cada um dos gases nobres para reduzir o tempo de fundição, e o aço pode ser feito a partir de pó de ferro forjado em vez de pó de ferro para um desconto significativo de tempo e energia.
> * Um EBF MV fundindo pó de ferro forjado é tão rápido quanto 48 Bricked Blast Furnaces para fazer aço, e ele ainda pode fazer overclock além disso.

# Solução de Problemas
## Estrutura Incompleta
Verifique se ela atende a todos os requisitos mínimos (número de revestimentos, uma válvula de manutenção, uma válvula silenciadora e uma ou mais válvulas de energia). Se o EBF tiver tudo, tente forçar uma verificação de estrutura dentro da interface do controlador. Verifique também se não há nada dentro do EBF, como um bloco de iluminação invisível.

## Não inicia
Verifique se a receita está correta (itens, fluidos e circuito programado). Verifique também se a válvula silenciadora não está bloqueada por um bloco, cabo ou tubo. Esse problema pode até ocorrer se o EBF não estiver recebendo nenhuma energia. Verifique se os cabos estão conectados e se quaisquer turbinas a vapor estão apontadas na direção correta.

## Funciona por um segundo antes de desligar e descartar ingredientes
Verifique se está sendo fornecido EU suficiente. Provavelmente há muita perda de cabo ou não há turbinas a vapor suficientes. Verifique também se quaisquer válvulas silenciadoras avançadas possuem filtros de ar dentro delas.

## Sem espaço de saída suficiente.
Verifique se o barramento/válvula de saída não está cheio. A receita também pode estar tentando emitir um gás, o que exige uma válvula de saída na camada superior da estrutura, ao contrário das saídas de fluidos, que exigem uma válvula de saída na camada inferior da estrutura. Se uma das saídas não for particularmente importante, tente ativar o modo de descarte (void mode) para itens, fluidos ou ambos.