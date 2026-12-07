---
navigation:
  title: Beam Line
  parent: ./multiblocks_index.md
  icon: gtnhlanth:particle:5
  position: -7001
---
# Beam Line
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructure src="/assets/structures/beamline.snbt" />
</GameScene>

A **Beam Line** é uma série de quatro multiblocos de Nível ZPM encadeados que grava wafers com um feixe de fótons e máscaras de ultraprecisão.

A linha começa com a [<ItemLink id="gregtech:gt.blockmachines:10506" showIcon="left" />](./source_chamber.md), que gera um feixe de partículas a partir de um de sete materiais de origem diferentes.  
O [<ItemLink id="gregtech:gt.blockmachines:10505" showIcon="left">Acelerador Linear (LINAC)</ItemLink>](./linear_accelerator.md) então acelera o feixe de partículas para aumentar sua energia total às custas do foco.  
O [<ItemLink id="gregtech:gt.blockmachines:10507" showIcon="left">Síncrotron (Synchrotron)</ItemLink>](./synchrotron.md) acelera ainda mais o feixe de partículas até produzir um feixe de fótons a partir da radiação das partículas em alta velocidade.  
A [<ItemLink id="gregtech:gt.blockmachines:10508" showIcon="left">Câmara de Alvo (Target Chamber)</ItemLink>](./target_chamber.md) captura o feixe de fótons e o focaliza cuidadosamente sobre os wafers para gravá-los.

Cada multibloco exige sua própria energia, mas a maior parte dela deve ser concentrada no Síncrotron para aumentar a velocidade de processamento da receita final. A única outra entrada é o refrigerante (coolant) para o LINAC e o Síncrotron, ambos reciclando-o perfeitamente em refrigerante quente (hot coolant).

A Beam Line pode ser um método alternativo para a gravação de wafers. Em comparação com o [<ItemLink id="gregtech:gt.blockmachines:3004" showIcon="left">Gravador a Laser de Alta Intensidade (HILE)</ItemLink>](./hyper_intensity_laser_engraver.md), a Beam Line oferece vantagens como a capacidade de realizar overclocks pesados usando Escotilhas Multi-Amp/a Laser desde a construção (enquanto o HILE só faz isso em UEV+) e eliminar a necessidade de processos intermediários como o [<ItemLink id="gregtech:gt.blockmachines:1169" showIcon="left">Grande Reator Químico (LCR)</ItemLink>](./large_chemical_reactor.md), mas exige uma grande quantidade de materiais para construir e, para produzir todos os wafers, um total de **5** multiblocos distintos de Beam Line devem ser construídos. Além disso, embora possa economizar índio e sunnarium ao ignorar o LCR, ela usa bórax e lantânio como materiais no lugar.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | ZPM |
| Tamanho da Estrutura (CxLxA) | Varia |
| Energia | Varia |
| Overclocks | Varia |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção

Você pode consultar os documentos de cada multibloco para ver como fabricar e construir os multiblocos da Beam Line.
- [<ItemLink id="gregtech:gt.blockmachines:10506" showIcon="left" />](./source_chamber.md)
- [<ItemLink id="gregtech:gt.blockmachines:10505" showIcon="left" />](./linear_accelerator.md)
- [<ItemLink id="gregtech:gt.blockmachines:10507" showIcon="left" />](./synchrotron.md)
- [<ItemLink id="gregtech:gt.blockmachines:10508" showIcon="left" />](./target_chamber.md)

### Fabricação

A Beam Line exige <ItemLink id="gregtech:gt.blockmachines:10503" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:10504" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:10502" showIcon="left" /> para conectar os diferentes multiblocos da Beam Line.

<RecipesFor id="gregtech:gt.blockmachines:10503" handlerBlacklist="gt.recipe.scanner" />

<RecipesFor id="gregtech:gt.blockmachines:10504" handlerBlacklist="gt.recipe.scanner" />

<RecipesFor id="gregtech:gt.blockmachines:10502" handlerBlacklist="bq_quest" />

### Estrutura
Conecte os 4 multiblocos em ordem usando <ItemLink id="gregtech:gt.blockmachines:10502" showIcon="left" /> para fazer a Beam Line funcionar. Os tubos não precisam ser coloridos, mas não podem cruzar nem fazer curvas.

1. [<ItemLink id="gregtech:gt.blockmachines:10506" showIcon="left" />](./source_chamber.md)
1. [<ItemLink id="gregtech:gt.blockmachines:10505" showIcon="left" />](./linear_accelerator.md)
1. [<ItemLink id="gregtech:gt.blockmachines:10507" showIcon="left" />](./synchrotron.md)
1. [<ItemLink id="gregtech:gt.blockmachines:10508" showIcon="left" />](./target_chamber.md)

> [!WARNING]
> TODOS os multiblocos da Beam Line exigem <ItemLink id="bartworks:BW_TieredGlass:3" showIcon="left">Bloco de Vidro de Nível LuV+</ItemLink> para funcionar.

Opcionalmente, você pode usar o [<ItemLink id="gregtech:gt.blockmachines:3016" showIcon="left" />](./beam_mirror.md), o [<ItemLink id="gregtech:gt.blockmachines:3017" showIcon="left" />](./beam_splitter.md) e/ou o [<ItemLink id="gregtech:gt.blockmachines:3018" showIcon="left" />](./beam_stabilizer.md) em UV+ para redirecionar ou otimizar o feixe de partículas conforme necessário. Eles realmente só auxiliam o [<ItemLink id="gregtech:gt.blockmachines:3013" showIcon="left" />](./large_hadron_collider.md), mas também são totalmente compatíveis com a Beam Line.

## Uso

### Receitas

<RecipeUsage id="gregtech:gt.blockmachines:10508" handlerId="gtnhlanth.recipe.tc" wrap="square" align="right" />

As receitas da Beam Line (mais precisamente, da [<ItemLink id="gregtech:gt.blockmachines:10508" showIcon="left" />](./target_chamber.md)) no NEI têm apenas um fóton, uma máscara e wafers dopados como entrada e wafers gravados como saída. No entanto, o fóton é simbólico e não é um item real nem uma entrada da receita. Ele está lá apenas para estabelecer que o feixe de partículas final deve ser especificamente um feixe de fótons, não um feixe de elétrons ou qualquer outra coisa.

Há também alguns requisitos extras listados na parte inferior da receita referentes às características do feixe de partículas. A energia deve estar dentro de uma faixa específica, o foco deve ser maior ou igual a um determinado valor e a quantidade base ou taxa (rate) determina a velocidade de processamento da receita.

Para processar a receita, você deve gerenciar os multiblocos da Beam Line para atender aos requisitos que a receita exige.

#### Fluxo de Trabalho
O fluxo de trabalho geral para processar receitas da Beam Line está listado abaixo e explicado com muito mais detalhes nas subseções seguintes sobre cada multibloco individual.

1. A [<ItemLink id="gregtech:gt.blockmachines:10506" showIcon="left" />](./source_chamber.md) define as estatísticas iniciais do feixe de partículas com base na entrada ou material de origem e na tensão da máquina. Consulte o guia da máquina para mais detalhes sobre as partículas que cada material pode criar.  
  &b✓ Energia  &b✓ Foco  &b✓ Taxa
1. O [<ItemLink id="gregtech:gt.blockmachines:10505" showIcon="left">Acelerador Linear (LINAC)</ItemLink>](./linear_accelerator.md) acelera o feixe de partículas para aumentar sua energia geral às custas do foco.  
  Aumente o comprimento do LINAC ou dê a ele mais energia para fortalecer o efeito e alcançar níveis de energia mais altos.  
  Forneça fluidos de resfriamento para preservar o foco ao máximo durante o processo. O fluido de resfriamento retorna aquecido e pode ser reciclado após o tratamento adequado.  
  &a↑ Energia  &c↓ Foco  &7→ Taxa
1. O [<ItemLink id="gregtech:gt.blockmachines:10507" showIcon="left">Síncrotron (Synchrotron)</ItemLink>](./synchrotron.md) acelera o feixe de partículas novamente até produzir um feixe de fótons a partir da radiação das partículas em alta velocidade.  
  Atualize os revestimentos de antena para manter a energia do feixe alta e aumentar a taxa do feixe com mais eficiência.  
  Forneça fluidos de resfriamento para novamente preservar o foco ao máximo durante o processo. O fluido de resfriamento retorna aquecido e pode ser reciclado após o tratamento adequado.  
  Aumentar o fornecimento de energia eleva a taxa do feixe sem diminuir sua energia e foco, o que torna a Beam Line facilmente atualizável apenas aumentando o nível e a vazão das Escotilhas de Energia do Síncrotron.  
  Atualizar as escotilhas de energia do Síncrotron é a única forma de aumentar a taxa do feixe, que determina os tempos de processamento das receitas.  
  &c↓ Energia  &c↓ Foco  &a↑ Taxa
1. A [<ItemLink id="gregtech:gt.blockmachines:10508" showIcon="left">Câmara de Alvo (Target Chamber)</ItemLink>](./target_chamber.md) captura o feixe de fótons final e faz a gravação a laser propriamente dita.  
  A Câmara de Alvo não altera nenhuma das características do feixe após ele sair do Síncrotron. Ela apenas verifica se a energia e o foco do feixe atendem aos requisitos da receita e usa a taxa do feixe para determinar a duração da receita.

### Wafers Fabricáveis
A ampla variedade de requisitos de energia, foco e taxa do feixe significa que uma única Beam Line não é suficiente para todas as receitas possíveis.

No mínimo, deve haver cinco Beam Lines com diferentes comprimentos de [<ItemLink id="gregtech:gt.blockmachines:10505" showIcon="left">LINAC</ItemLink>](./linear_accelerator.md), escotilhas de energia e refrigerante. A tabela a seguir lista as receitas que a Beam Line pode processar, por grupo.

| Saída por Grupo || Energia Mín. | Energia do Feixe || Foco Mín. |
| --- | --- | --- | --- | --- | --- |
| ^^ | ^^ | Mín. | Máx. | ^^ |
| 1 | <ItemLink id="gregtech:gt.metaitem.03:32036" showIcon="left" /> | 1.920 EU/t (EV) | 0,5 eV | 4 eV | 35 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32038" showIcon="left" /> | 1.920 EU/t (EV) | 2 eV | 4 eV | 40 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32060" showIcon="left" /> | 1.920 EU/t (EV) | 2 eV | 4 eV | 25 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32062" showIcon="left" /> | 1.920 EU/t (EV) | 2 eV | 4 eV | 30 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32064" showIcon="left" /> | 1.920 EU/t (EV) | 2 eV | 4 eV | 30 |
| 2 | <ItemLink id="gregtech:gt.metaitem.03:32046" showIcon="left" /> | 1.920 EU/t (EV) | 3 eV | 10 eV | 45 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32056" showIcon="left" /> | 1.920 EU/t (EV) | 3 eV | 10 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32054" showIcon="left" /> | 1.920 EU/t (EV) | 5 eV | 10 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32050" showIcon="left" /> | 1.920 EU/t (EV) | 5 eV | 10 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32044" showIcon="left" /> | 1.920 EU/t (EV) | 6 eV | 12 eV | 45 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32040" showIcon="left" /> | 1.920 EU/t (EV) | 7 eV | 12 eV | 40 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32042" showIcon="left" /> | 1.920 EU/t (EV) | 8 eV | 10 eV | 40 |
| 3 | <ItemLink id="gregtech:gt.metaitem.03:32048" showIcon="left" /> | 1.920 EU/t (EV) | 100 eV | 200 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32052" showIcon="left" /> | 1.920 EU/t (EV) | 100 eV | 200 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32058" showIcon="left" /> | 1.920 EU/t (EV) | 190 eV | 200 eV | 50 |
| 4 | <ItemLink id="gregtech:gt.metaitem.01:32714" showIcon="left" /> | 30.720 EU/t (LuV) | 1.000 eV | 3.000 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32160" showIcon="left" /> | 1.920 EU/t (EV) | 1.000 eV | 4.000 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32070" showIcon="left" /> | 30.720 EU/t (LuV) | 1.000 eV | 3.000 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32071" showIcon="left" /> | 30.720 EU/t (LuV) | 2.000 eV | 7.000 eV | 50 |
| 5 | <ItemLink id="gregtech:gt.metaitem.03:32162" showIcon="left" /> | 1.920 EU/t (EV) | 1.500 eV | 10.000 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32164" showIcon="left" /> | 1.920 EU/t (EV) | 3.200 eV | 9.000 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32266" showIcon="left" /> | 1.920 EU/t (EV) | 6.000 eV | 14.000 eV | 50 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32068" showIcon="left" /> | 30.720 EU/t (LuV) | 3.000 eV | 9.000 eV | 55 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.01:32668" showIcon="left" /> | 30.720 EU/t (LuV) | 5.000 eV | 12.000 eV | 60 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32071" showIcon="left">Crystal SoC (Ce:LuAG)</ItemLink> | 30.720 EU/t (LuV) | 5.000 eV | 12.000 eV | 60 |
| ^^ | <ItemLink id="gregtech:gt.metaitem.03:32068" showIcon="left">Raw Advanced Crystal Chip (Ce:LuAG)</ItemLink> | 30.720 EU/t (LuV) | 6.000 eV | 14.000 eV | 70 |
{: widths="10, 300, 110, 65, 65, 50"}

Como você pode ver, há 5 grupos para processamento, organizados por sua faixa de energia:
- Grupo 1 (2-4 eV)
- Grupo 2 (8-10 eV)
- Grupo 3 (190-200 eV)
- Grupo 4 (2.000-3.000 eV)
- Grupo 5 (6.000-9.000 eV)

Atualize apenas as escotilhas de energia no Síncrotron para escalar a vazão das Beam Lines. A maioria das outras variáveis é projetada especificamente para permanecer dentro de uma faixa de energia específica ou acima de um foco mínimo.  
A tensão da Câmara de Alvo é simplesmente um requisito mínimo que não tem efeito na operação da máquina, já que ela não aumenta a taxa do feixe, apenas sua energia.

> [!TIP]
> Você pode ter percebido, mas o <ItemLink id="gregtech:gt.metaitem.03:32046" showIcon="left" /> e o <ItemLink id="gregtech:gt.metaitem.03:32056" showIcon="left" /> do Grupo 2 também podem ser incluídos no Grupo 1, se a energia do Grupo 1 for maior que 3 eV! Só fique de olho nos requisitos mínimos de foco.

## Referências
- [Wiki do GTNH : Beam Line](https://wiki.gtnewhorizons.com/wiki/Beam_Line)