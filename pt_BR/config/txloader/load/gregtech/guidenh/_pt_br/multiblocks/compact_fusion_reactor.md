---
item_ids:
- gregtech:gt.blockmachines:32019
- gregtech:gt.blockmachines:32020
- gregtech:gt.blockmachines:32021
- gregtech:gt.blockmachines:32022
- gregtech:gt.blockmachines:32023
navigation:
  title: Compact Fusion Reactor
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:32019
  position: -6001
---
# Compact Fusion Reactor
<Column wrap="square" align="right" width="220">
  <ContentTabs>
    <Tab title="T1">
      <GameScene interactive={true} >
        <ImportStructureLib controller="gregtech:gt.blockmachines:32019" />
      </GameScene>
    </Tab>
    <Tab title="T2">
      <GameScene interactive={true} >
        <ImportStructureLib controller="gregtech:gt.blockmachines:32020" />
      </GameScene>
    </Tab>
    <Tab title="T3">
      <GameScene interactive={true} >
        <ImportStructureLib controller="gregtech:gt.blockmachines:32021" />
      </GameScene>
    </Tab>
    <Tab title="T4">
      <GameScene interactive={true} >
        <ImportStructureLib controller="gregtech:gt.blockmachines:32022" />
      </GameScene>
    </Tab>
    <Tab title="T5">
      <GameScene interactive={true} >
        <ImportStructureLib controller="gregtech:gt.blockmachines:32023" />
      </GameScene>
    </Tab>
  </ContentTabs>
</Column>

O <ItemLink id="gregtech:gt.blockmachines:32019" showIcon="left">Compact Fusion Reactor</ItemLink>(I\~V) é um multibloco de Nível LuV\~UEV para produção em massa de plasmas e metais raros fundidos a partir de fusão nuclear. 

Diferente do [<ItemLink id="gregtech:gt.blockmachines:1193" showIcon="left">Fusion Reactor</ItemLink>](./fusion_reactor.md) comum, o Compact Fusion Reactor possui 64 paralelos integrados mais 64 adicionais para cada nível de máquina acima do nível mínimo da receita. Escotilhas de energia multi-amp e a laser também são suportadas para compensar o fato de as escotilhas de energia poderem puxar mais de 2A de energia. Overclocks ocorrem apenas quando o nível da máquina excede o nível mínimo da receita.

O Compact Fusion Reactor não é tecnicamente obrigatório para a progressão, mas é extremamente útil para produzir catalisadores para a [<ItemLink id="gregtech:gt.blockmachines:1004" showIcon="left" />](./dimensionally_transcendent_plasma_forge.md) e gerar energia na [<ItemLink id="gregtech:gt.blockmachines:15523" showIcon="left" />](./xl_turbo_plasma_turbine.md) ou no [<ItemLink id="gregtech:gt.blockmachines:32017" showIcon="left" />](./extreme_heat_exchanger.md) com uma série de [<ItemLink id="gregtech:gt.blockmachines:15519" showIcon="left" />](./xl_turbo_steam_turbines.md) atrás dele.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | LuV(T1) |
| ^^ | ZPM(T2) |
| ^^ | UV(T3) |
| ^^ | UHV(T4) |
| ^^ | UEV(T5) |
| Tamanho da Estrutura (CxLxA) | 47x47x7 |
| Energia | Qualquer escotilha permitida, incluindo Escotilhas Multi-Amp e a Laser |
| Overclocks | Perfeito |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
Embora a estrutura do Compact Fusion Reactor permaneça a mesma, os tipos de blocos necessários e o nível mínimo das Energy Hatches variam de acordo com o nível.
<ContentTabs>
  <Tab title="T1">
    <Template 
      name="compact_fusion_reactor/crafting_and_construction"
      controllerId="gregtech:gt.blockmachines:32019"
      casingId="gregtech:gt.blockcasings:6"
      fusionCoilId="GoodGenerator:compactFusionCoil"
      frameId="gregtech:gt.blockframes:325"
      glassId="bartworks:BW_TieredGlass:3"
    />
  </Tab>
  <Tab title="T2">
    <Template 
      name="compact_fusion_reactor/crafting_and_construction"
      controllerId="gregtech:gt.blockmachines:32020"
      casingId="gregtech:gt.blockcasings4:6"
      fusionCoilId="GoodGenerator:compactFusionCoil:1"
      frameId="gregtech:gt.blockframes:328"
      glassId="bartworks:BW_TieredGlass:4"
    />
  </Tab>
  <Tab title="T3">
    <Template 
      name="compact_fusion_reactor/crafting_and_construction"
      controllerId="gregtech:gt.blockmachines:32021"
      casingId="gregtech:gt.blockcasings4:8"
      fusionCoilId="GoodGenerator:compactFusionCoil:2"
      frameId="gregtech:gt.blockframes:129"
      glassId="bartworks:BW_TieredGlass:5"
    />
  </Tab>
  <Tab title="T4">
    <Template 
      name="compact_fusion_reactor/crafting_and_construction"
      controllerId="gregtech:gt.blockmachines:32022"
      casingId="miscutils:gtplusplus.blockcasings.3:12"
      fusionCoilId="GoodGenerator:compactFusionCoil:3"
      frameId="gregtech:gt.blockframes:394"
      glassId="bartworks:BW_TieredGlass:6"
    />
  </Tab>
  <Tab title="T5">
    <Template 
      name="compact_fusion_reactor/crafting_and_construction"
      controllerId="gregtech:gt.blockmachines:32023"
      casingId="miscutils:gtplusplus.blockcasings.6"
      fusionCoilId="GoodGenerator:compactFusionCoil:4"
      frameId="gregtech:gt.blockframes:397"
      glassId="bartworks:BW_TieredGlass:7"
    />
  </Tab>
</ContentTabs>

### Compartilhamento de Paredes (Wallsharing)

Compact Fusion Reactors podem compartilhar paredes em cada um de seus lados para economizar revestimentos, vidro, frame boxes e barramentos/escotilhas. No entanto, isso não inclui nenhuma das compact fusion coils.

> [!TIP]
> Você pode colocar <ItemLink id="appliedenergistics2:tile.BlockWirelessConnector" showIcon="left" /> e ME Cables dentro da estrutura para conectar Stocking Input Hatches ou <ItemLink id="gregtech:gt.blockmachines:2713" showIcon="left" /> compartilhadas por dois reatores.
> Clique com o botão direito nas ME Hatches com um alicate de corte (wire cutter) para torná-las conectáveis por todas as direções.

## Uso

> [!NOTE]
> Leia o [<ItemLink id="gregtech:gt.blockmachines:1193" showIcon="left">Guia do Fusion Reactor Comum</ItemLink>](./fusion_reactor.md) se você não estiver familiarizado com o funcionamento do Fusion Reactor.
> Este guia explica as funcionalidades exclusivas do Compact Fusion Reactor, como processamento paralelo, escotilhas de energia de alta amperagem e muito mais.

O Compact Fusion Reactor funciona da mesma forma que um [<ItemLink id="gregtech:gt.blockmachines:1193" showIcon="left">Fusion Reactor</ItemLink>](./fusion_reactor.md) comum. Pode haver até 32 escotilhas de energia por máquina para aumentar sua capacidade total de energia e dividir o consumo total. Receitas consecutivas não pagam o custo inicial, o que significa que muita energia pode ser economizada mantendo o Compact Fusion Reactor funcionando continuamente ou, pelo menos, aumentando o tamanho dos pedidos de fabricação.

Overclocks ocorrem apenas quando o nível do Compact Fusion Reactor excede o nível mínimo da receita, de forma semelhante ao Fusion Reactor comum. Eles não têm relação com o nível das escotilhas de energia ou com a energia disponível. As máquinas T2\~T3 executam overclocks perfeitos 2/2, enquanto os dois últimos níveis executam overclocks perfeitos 4/4.

O Compact Fusion Reactor oferece um número significativo de paralelos. Há 64 paralelos integrados mais 64 adicionais para cada nível de máquina acima do nível mínimo da receita. Além disso, receitas que sofrem overclock além de 0,05s (1 tick) multiplicam o número total de paralelos como compensação pela velocidade limitada. Uma receita Mk-I em um Compact Fusion Reactor Mk-V pode ter até 5120 paralelos, por exemplo.

A tensão das escotilhas de energia é irrelevante, desde que esteja acima do nível mínimo e forneça EU/t suficiente. No entanto, há cenários potenciais em que as escotilhas de energia podem puxar mais de 2A de energia dependendo da receita, do nível da máquina e do número de paralelos/overclocks.  
A solução é trocar para escotilhas de energia de 4A ou até 16A nesses cenários. Escotilhas de energia a laser também funcionam tecnicamente, mas são um exagero extremo e não valem a pena, especialmente porque a energia que o controlador puxa de cada escotilha é sempre a mesma; não é possível usar uma única escotilha de altíssima amperagem para compensar várias escotilhas de baixa amperagem.  

Confira a tabela abaixo para ver os Overclocks de cada nível, consumo máximo de energia, capacidade exigida e Requisitos Mínimos para executar receitas de forma universal.
| Nível | Overclocks |: Energy Hatches :|||
| --- | --- | --- | --- | --- |
| ^^ | ^^ | Nível Mín. | Uso Máx. de Energia/Escotilha | Capacidade de Energia/Escotilha | 
| T1 | Nenhum | LuV | 65.536 EU/t (2A LuV) | 5M EU |
| T2 | 2/2 | ZPM | 524.288 EU/t (4A ZPM) | 10M EU |
| T3 | 2/2 | UV | 3.145.728 EU/t (6A UV) | 20M EU |
| T4 | 4/4 | UHV | 16.777.216 EU/t (8A UHV) | 160M EU |
| T5 | 4/4 | UEV | 83.886.080 EU/t (10A UEV) | 640M EU |
{: widths="40,50,30,,70"}

<br />

> [!WARNING]
> Reduzir o número de Energy Hatches não faz com que cada escotilha puxe mais energia. Cada escotilha sempre puxa <Latex formula="\text{Recipe EU/t}\div32" scale="0.6" />.
> 
> Além disso, diferente de outros multiblocos, reduzir a vazão de energia do Reator não reduz os paralelos ou overclocks que ele tenta executar. O Reator sempre tentará operar em capacidade máxima, mesmo que não consiga puxar a energia exigida pela receita.

Assim como outros multiblocos TecTech, a operação do Compact Fusion Reactor pode ser controlada por meio de parâmetros; no entanto, a única configuração que pode ser ajustada é o tamanho do lote (batch size).  
Diferente dos paralelos, aumentar o tamanho do lote NÃO melhora a vazão da máquina. Ele processa múltiplas receitas de uma vez com duração maior, o que ajuda a economizar TPS e reduzir lag.

## Referências
- [Wiki do GTNH : Compact Fusion Reactor](https://wiki.gtnewhorizons.com/wiki/Compact_Fusion_Reactor)