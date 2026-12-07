---
item_ids:
- gregtech:gt.blockmachines:143
- gregtech:gt.blockmachines:144
bindings:
- {type: "betterquesting", id: "uYT4jmFtQhOo5PoJLDyh-w=="}
- {type: "betterquesting", id: "b-YCbvcNT4uEjg2pN-H6jw=="}
navigation:
  title: Concrete Backfiller
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:143
  position: -2001
---
# Concrete Backfiller
<Row wrap="square" align="right" width="220">
  <ContentTabs background="transparent">
    <Tab title="T1">
      <GameScene interactive={true} width="0" zoom="1">
        <ImportStructureLib name="main" controller="gregtech:gt.blockmachines:143" />
      </GameScene>
    </Tab>
    <Tab title="T2">
      <GameScene interactive={true} width="0" zoom="1">
        <ImportStructureLib name="main" controller="gregtech:gt.blockmachines:144" />
      </GameScene>
    </Tab>
  </ContentTabs>
</Row>

O <ItemLink id="gregtech:gt.blockmachines:143" showIcon="left" /> é um multibloco de Nível MV para preencher a área abaixo dele com concreto claro (light concrete) a fim de vedar quaisquer lacunas de ar onde mobs possam nascer.

O Concrete Backfiller está disponível em dois níveis para aumentar ainda mais seu alcance. O concreto preenchido impedirá que mobs nasçam no subsolo. Se você quiser impedir que mobs nasçam ao redor da sua base, use esta máquina ou mude bases para a [<ItemLink id="personalspace:personalPortal" showIcon="left">Personal Dimension</ItemLink>](/dimensions/personal_dimension.md).

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | MV(T1) |
| ^^ | EV(T2) |
| Tamanho da Estrutura (CxLxA) | 3x3x7 |
| Energia | Comum |
| Overclocks | Imperfeito |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
<ContentTabs background="transparent">
  <Tab title="T1">
    <Template 
      name="concrete_backfiller/crafting_and_construction"
      controllerId="gregtech:gt.blockmachines:143"
      casingId="gregtech:gt.blockcasings2"
      frameId="gregtech:gt.blockframes:305"
      tier="MV"
    />
  </Tab>
  <Tab title="T2">
    <Template 
      name="concrete_backfiller/crafting_and_construction"
      controllerId="gregtech:gt.blockmachines:144"
      casingId="gregtech:gt.blockcasings4:2"
      frameId="gregtech:gt.blockframes:28"
      tier="EV"
    />
  </Tab>
</ContentTabs>

### Compartilhamento de Paredes (Wallshare)
O Concrete Backfiller pode compartilhar paredes, embora isso não faça muito sentido, já que o wallshare faz com que a maior parte das áreas de atuação das máquinas se sobreponha.

## Uso
O Concrete Backfiller preenche lentamente a área abaixo dele com <ItemLink id="gregtech:gt.blockconcretes:8" showIcon="left"/> para vedar quaisquer lacunas de ar onde mobs possam nascer. O Concrete Backfiller NÃO quebra nem substitui blocos e NÃO para quando chega a uma parede. Líquidos (ou seja, água e lava) podem ser ignorados ou preenchidos com base na configuração de preenchimento de líquidos<FloatingImage src="gregtech:textures/gui/overlay_button/LiquidMode.png" wrap="inline" x={0} y={0} w={16} h={16} scaleX={3.0} scaleY={3.0} /> na interface (GUI) do controlador. Cada bloco de concreto claro consome 144L de concreto úmido (wet concrete) da input hatch.

O alcance vertical do Concrete Backfiller vai do bedrock até a camada logo abaixo da máquina. O alcance horizontal é quadrado, apesar de ser listado como um raio, e depende do nível da máquina. O raio da máquina T1 é de 16 blocos (33x33), e o da máquina T2 é de 64 blocos (129x129). A área de preenchimento é centralizada no controlador em vez de ser perfeitamente alinhada às chunks como a [<ItemLink id="gregtech:gt.blockmachines:1157" showIcon="left" />](./fluid_drilling_rig.md).

A velocidade de preenchimento depende da tensão fornecida, conforme visto na tabela abaixo. Exceder o nível mínimo de tensão aplica overclocks imperfeitos, que consomem 4x a energia para 2x a velocidade. Não há vantagem em exceder a energia UV, pois a máquina não consegue ir mais rápido do que 1 bloco por tick. O consumo de energia é sempre de 0,75A da tensão fornecida.

| Tensão | MV | HV | EV | IV | LuV | ZPM | UV+ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Segundos por Bloco | 3,00 | 1,50 | 0,75 | 0,40 | 0,20 | 0,10 | 0,05 |
{: widths="100,"}

Quando ativado pela primeira vez, o Concrete Backfiller estende seus canos de mineração (mining pipes) do centro da máquina direto para baixo até o bedrock. Isso pode levar alguns segundos dependendo do nível Y atual da máquina e descarta (voids) quaisquer blocos no caminho. Se necessário, pressione o botão "abortar e recolher canos de mineração" ("abort and retract mining pipes")<FloatingImage src="gregtech:textures/gui/overlay_button/retract_pipes.png" wrap="inline" x={0} y={0} w={16} h={16} scaleX={3.0} scaleY={3.0} /> dentro da GUI do controlador para interromper o processo imediatamente. Forneça os canos de mineração por meio de um input bus e recupere-os de um output bus, ou apenas use o slot dentro do controlador.

## Referências
- [Wiki do GTNH : Concrete Backfiller](https://wiki.gtnewhorizons.com/wiki/Concrete_Backfiller)