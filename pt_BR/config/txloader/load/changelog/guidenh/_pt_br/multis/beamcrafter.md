---
item_ids:
- gregtech:gt.blockmachines:3015
navigation:
  title: Criador por Feixe
  parent: multis.md
  icon: gregtech:gt.blockmachines:3015
categories:
- New Multiblocks
author: Skorched
date: 2026-05-25
---

# Criador por Feixe
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:3015" />
</GameScene>
O <Color id="GREEN">Criador por Feixe</Color> é um multibloco de nível ZPM que usa feixes de partículas fornecidos por qualquer outra fonte para bombardear fluidos e líquidos nas entradas a fim de fabricar alguma outra saída.
<br clear="all"/>

## Construção:
O Criador por Feixe é um multibloco único, diferente da Linha de Feixe (Beamline). Tubos de linha de feixe são usados para direcionar os feixes criados para o <ItemLink id="gregtech:gt.blockmachines:10503"/><ItemImage id="gregtech:gt.blockmachines:10503"/>. O comprimento desses tubos não tem efeito em nenhum atributo da máquina ou nos próprios feixes.

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:3015"/><ItemImage id="gregtech:gt.blockmachines:3015"/>
- 224-228 <ItemLink id="gtnhlanth:casing.shielded_accelerator"/><ItemImage id="gtnhlanth:casing.shielded_accelerator"/>
- 26 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:5"/>
- 16 <ItemLink id="gregtech:gt.blockcasings3:10"/><ItemImage id="gregtech:gt.blockcasings3:10"/>
- 2 <ItemLink id="gregtech:gt.blockmachines:10503"/><ItemImage id="gregtech:gt.blockmachines:10503"/>
- 1+ Escotilha de Energia (qualquer carcaça de colisor) <ItemImage id="gregtech:gt.blockmachines:40"/>
- 0+ Barramento de Entrada (qualquer carcaça de colisor) <ItemImage id="gregtech:gt.blockmachines:70"/>
- 0+ Escotilha de Entrada (qualquer carcaça de colisor) <ItemImage id="gregtech:gt.blockmachines:50"/>
- 0+ Barramento de Saída (qualquer carcaça de colisor) <ItemImage id="gregtech:gt.blockmachines:80"/>
- 0+ Escotilha de Saída (qualquer carcaça de colisor) <ItemImage id="gregtech:gt.blockmachines:60"/>

## Uso:
Se uma fabricação válida for detectada com os itens e fluidos fornecidos, uma fabricação será iniciada. Somente neste ponto o Criador por Feixe começará a aceitar partículas através das escotilhas de entrada de linha de feixe. Se as partículas corretas estiverem presentes neste feixe, elas serão consumidas para fornecer progresso à fabricação. A receita __não__ para se os feixes de partículas forem interrompidos, mas o progresso será pausado. A energia é consumida constantemente enquanto a fabricação estiver em andamento, independentemente da quantidade de partículas fornecida.

A máquina armazenará partículas em buffer, mas apenas enquanto estiver funcionando, pois caso contrário ela não pode aceitar partículas

## Roteamento:
Junto ao Criador por Feixe, existem três novos multiblocos logísticos projetados para rotear feixes. Eles são o <Color id="GREEN">Espelho de Feixe</Color>, o <Color id="RED">Divisor de Feixe</Color> e o <Color id="BLUE">Estabilizador de Feixe</Color>.
- <Color id="GREEN">Espelho de Feixe</Color><ItemImage id="gregtech:gt.blockmachines:3016"/> - Permite a rotação de um feixe em 90 ou 180 graus
- <Color id="RED">Divisor de Feixe</Color> <ItemImage id="gregtech:gt.blockmachines:3017"/> - Permite dividir um fluxo misto de pacotes de partículas em 4 linhas configuráveis separadas
- <Color id="BLUE">Estabilizador de Feixe</Color> <ItemImage id="gregtech:gt.blockmachines:3018"/> - Atua como um pequeno buffer, permitindo a conversão de um feixe intermitente de alta taxa em um feixe constante de menor quantidade