---
item_ids:
- gregtech:gt.blockmachines:15536
navigation:
  title: Refinaria de Combustível de Naquadah
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15536
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Refinaria de Combustível de Naquadah
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15536"/>
</GameScene>
A <Color id="GREEN">Refinaria de Combustível de Naquadah (NFR)</Color> é um multibloco de nível UHV para fabricar combustíveis líquidos à base de naquadah Mk-III+, que são usados quase exclusivamente pelo Reator de Naquadah Grande (LNR) <ItemImage id="gregtech:gt.blockmachines:15537"/> para gerar energia. Todos os combustíveis têm pelo menos uma receita alternativa para produzi-los com mais eficiência, porém com materiais mais caros. A <Color id="GREEN">NFR</Color> não pode fazer overclock aumentando a voltagem de entrada, mas sim aprimorando as bobinas de restrição de campo. Existem quatro níveis disponíveis e cada um desbloqueia novas receitas, realiza um overclock perfeito adicional para receitas de nível inferior e oferece 4 paralelos. 

Uma planilha para planejamento de energia incluindo a NFR pode ser encontrada [aqui](https://docs.google.com/spreadsheets/d/1FTFdfmY_UWbTbFOyNzARKeI90pbHvPBH6M3JHJmaC-E/edit?gid=589078529#gid=589078529)
<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Posicionamento Livre de Escotilhas: As escotilhas não estão mais restritas a posições adjacentes ao vidro.
> - Mais Paralelos: +4 Paralelos por nível de bobina para compensar o aumento no custo das bobinas

## Construção
A <Color id="GREEN">NFR</Color> possui um componente dividido por nível. As bobinas de restrição de campo determinam as receitas disponíveis, o número de overclocks perfeitos e o número de paralelos. Barramentos/escotilhas podem substituir qualquer carcaça de refinaria de combustível de naquadah em qualquer lugar da estrutura.<Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> são suportadas, mas aumentar a voltagem de entrada não faz overclock na máquina. Não há escotilha de manutenção. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura, onde a quantidade de projetores segurados em uma única pilha determina o nível das bobinas. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15536"/><ItemImage id="gregtech:gt.blockmachines:15536"/>
- 0-483 <ItemLink id="GoodGenerator:FRF_Casings"/><ItemImage id="GoodGenerator:FRF_Casings"/>
- 192 <ItemLink id="GoodGenerator:fieldRestrictingGlass"/><ItemImage id="GoodGenerator:fieldRestrictingGlass"/>
- 124 <ItemLink id="gregtech:gt.blockcasings8:5"/><ItemImage id="gregtech:gt.blockcasings8:5"/>
- 72 Bobina de Restrição de Campo (por Nível)<ItemImage id="GoodGenerator:FRF_Coil_1"/>
- 64 <ItemLink id="GoodGenerator:radiationProtectionSteelFrame"/><ItemImage id="GoodGenerator:radiationProtectionSteelFrame"/>
- 1+ Escotilha de Energia (qualquer carcaça de refinaria) <ItemImage id="gregtech:gt.blockmachines:40" />
- 0+ Barramento de Entrada (qualquer carcaça de refinaria) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça de refinaria) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Escotilha de Saída (qualquer carcaça de refinaria) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">NFRs</Color> podem compartilhar cada um de seus lados para economizar carcaças, vidro e barramentos/escotilhas. Isso inclui a escotilha de energia porque os valores de EU/t são fixos, mas NÃO inclui as bobinas de restrição de campo. 

## Uso
Todas as receitas da <Color id="GREEN">NFR</Color> têm um nível mínimo de bobina de restrição de campo. Cada nível oferece 4 paralelos e cada nível acima do mínimo fornece um overclock perfeito adicional. Por exemplo, o combustível líquido à base de naquadah Mk-IV exige bobinas de pelo menos nível 2, mas uma <Color id="GREEN">NFR</Color> com bobinas de nível 4 pode executar essa receita com 16 paralelos e dois overclocks perfeitos. Portanto, recomenda-se sempre aprimorar para as bobinas de maior nível possível.