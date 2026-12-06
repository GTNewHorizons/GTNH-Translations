---
item_ids:
- gregtech:gt.blockmachines:15516
navigation:
  title: Mega Torre de Destilação
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15516
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Mega Torre de Destilação

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15516"/>
</GameScene>
A <Color id="GREEN">Mega Torre de Destilação (MDT)</Color> é um multibloco de nível LuV para destilar fluidos em massa em TODAS as suas frações constituintes simultaneamente, ou para uma única fração com velocidade aumentada. A estrutura consiste em uma grande torre central, com um tubo ao lado dela, que pode aumentar de altura adicionando "fatias" à estrutura. Se estiver no modo Torre de Destilação, a ordem das saídas segue a pré-visualização da receita no NEI e o número de saídas determina a altura mínima da estrutura. A <Color id="GREEN">MDT</Color> é uma melhoria direta da Torre de Destilação <ItemImage id="gregtech:gt.blockmachines:1126"/>, porque oferece até 256 paralelos no modo Torre e 1024 no modo destilaria, suporta <Color id="GREEN">Escotilhas de Energia Multi-Ampere e a Laser</Color> para overclocking pesado e possui pulos de nível ilimitados. 
<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> Suporta tanto o modo Destilaria quanto o modo Torre de Destilação
> Modo Torre de Destilação: Mesmos paralelos (256), 120% de velocidade, 90% de uso de EU
> Modo Destilaria: $$256 \times (1 + \text{Tower Height} \div 2)$$ paralelos, 150% de velocidade, 50% de uso de EU
> Bloqueada até LuV pelo processamento de Naquadah
> Possui "fatias" para adicionar como parte da estrutura, o que significa um tamanho variável

## Construção
A <Color id="GREEN">MDT</Color> não possui componentes divididos por nível. A altura varia entre 30 e 54 blocos de altura dependendo do número de fatias de saída adicionadas. A estrutura é naturalmente dividida em 5 seções, todas obrigatórias. A base da estrutura é onde o controlador é colocado, e onde quaisquer barramentos de entrada, escotilhas de manutenção e escotilhas de energia devem ser colocados. No lado esquerdo da estrutura há um pequeno "tubo de saída" de bronze, no qual a escotilha de entrada deve ser colocada. No lado oposto da estrutura há um tubo de aço semelhante, no qual o barramento de saída é colocado. Acima do tubo de entrada de aço fica a torre condensadora, que possui espaços para escotilhas de saída (variando de 3 a 11 dependendo das fatias adicionadas). Por fim, o custo principal da estrutura está na própria torre, que não possui espaço para escotilhas ou barramentos de qualquer tipo.

## Requer (Básico):
- 1 <ItemLink id="gregtech:gt.blockmachines:15516"/><ItemImage id="gregtech:gt.blockmachines:15516"/>
- 361 <ItemLink id="gregtech:gt.blockcasings4:1"/><ItemImage id="gregtech:gt.blockcasings4:1"/>
- 215 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.2"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.2"/>
- 179 <ItemLink id="gregtech:gt.sheetmetal:324"/><ItemImage id="gregtech:gt.sheetmetal:324"/>
- 100-166 <ItemLink id="gregtech:gt.blockcasings14:5"/><ItemImage id="gregtech:gt.blockcasings14:5"/>
- 99 <ItemLink id="gregtech:gt.blockframes:306"/><ItemImage id="gregtech:gt.blockframes:306"/>
- 80-81 <ItemLink id="gregtech:gt.blockcasings2:12"/><ItemImage id="gregtech:gt.blockcasings2:12"/>
- 43-44 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 41 <ItemLink id="gregtech:gt.blockcasings2"/><ItemImage id="gregtech:gt.blockcasings2"/>
- 1+ Escotilha de Energia (qualquer carcaça central de naquadah) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça central de naquadah) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0+ Barramento de Entrada (qualquer carcaça central de naquadah) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0-1 Escotilha de Entrada (substitui a carcaça de tubo de bronze no lado esquerdo) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0-1 Barramento de Saída (substitui a carcaça de tubo de aço no lado direito) <ItemImage id="gregtech:gt.blockmachines:80" />
- 3 Escotilha de Saída (substitui as carcaças de tubo de bronze no lado direito) <ItemImage id="gregtech:gt.blockmachines:60" />

## Requer (Por Fatia):
- 57 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.2"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.2"/>
- 48 <ItemLink id="gregtech:gt.blockcasings4:1"/><ItemImage id="gregtech:gt.blockcasings4:1"/>
- 32 <ItemLink id="gregtech:gt.sheetmetal:324"/><ItemImage id="gregtech:gt.sheetmetal:324"/>
- 27 <ItemLink id="gregtech:gt.blockframes:306"/><ItemImage id="gregtech:gt.blockframes:306"/>
- 16 <ItemLink id="gregtech:gt.blockcasings14:5"/><ItemImage id="gregtech:gt.blockcasings14:5"/>
- 16 <ItemLink id="gregtech:gt.blockcasings2:12"/><ItemImage id="gregtech:gt.blockcasings2:12"/>
- 6 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 1 Escotilha de Saída (substitui as carcaças de tubo de bronze no lado direito) <ItemImage id="gregtech:gt.blockmachines:60" />

## Requer (Tamanho Máximo):
- 1 <ItemLink id="gregtech:gt.blockmachines:15516"/><ItemImage id="gregtech:gt.blockmachines:15516"/>
- 553 <ItemLink id="gregtech:gt.blockcasings4:1"/><ItemImage id="gregtech:gt.blockcasings4:1"/>
- 443 <ItemLink id="miscutils:gtplusplus.blockspecialcasings.2"/><ItemImage id="miscutils:gtplusplus.blockspecialcasings.2"/>
- 307 <ItemLink id="gregtech:gt.sheetmetal:324"/><ItemImage id="gregtech:gt.sheetmetal:324"/>
- 164-230 <ItemLink id="gregtech:gt.blockcasings14:5"/><ItemImage id="gregtech:gt.blockcasings14:5"/>
- 207 <ItemLink id="gregtech:gt.blockframes:306"/><ItemImage id="gregtech:gt.blockframes:306"/>
- 135-136 <ItemLink id="gregtech:gt.blockcasings2:12"/><ItemImage id="gregtech:gt.blockcasings2:12"/>
- 66-67 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 41 <ItemLink id="gregtech:gt.blockcasings2"/><ItemImage id="gregtech:gt.blockcasings2"/>
- 1+ Escotilha de Energia (qualquer carcaça central de naquadah) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça central de naquadah) <ItemImage id="gregtech:gt.blockmachines:90" />
- 0+ Barramento de Entrada (qualquer carcaça central de naquadah) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0-1 Escotilha de Entrada (substitui a carcaça de tubo de bronze no lado esquerdo) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0-1 Barramento de Saída (substitui a carcaça de tubo de aço no lado direito) <ItemImage id="gregtech:gt.blockmachines:80" />
- 11 Escotilha de Saída (substitui as carcaças de tubo de bronze no lado direito) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">MDTs</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. A estrutura, porém, é um tanto desajeitada para compartilhar, e a economia será mínima a menos que seja compartilhada verticalmente, fazendo com que a estrutura total tenha 105 blocos de altura.

## Uso
A <Color id="GREEN">MDT</Color> agora vem com dois modos, conforme descrito abaixo:

### Modo Torre de Destilação:
Neste modo, a <Color id="GREEN">MDT</Color> destila fluidos em todas as suas frações constituintes simultaneamente, de forma semelhante à Torre de Destilação comum. Cada fração é liberada em uma camada diferente da estrutura com base na pré-visualização da receita no NEI. A ordem é da esquerda para a direita e de baixo para cima. Por exemplo, a ordem das saídas ao destilar petróleo é combustível pesado sulfúrico, combustível leve sulfúrico, nafta sulfúrica e gás sulfúrico. Neste modo, a máquina ganha acesso a 256 paralelos, 120% de velocidade em comparação com uma Torre de Destilação comum e 90% do uso de EU.

### Modo Destilaria:
Neste modo, a <Color id="GREEN">MDT</Color> executa receitas comuns de destilação, com uma entrada e uma saída. A saída de uma entrada é especificada fornecendo um circuito programado no controlador ou barramento de entrada para as saídas necessárias. Usar este modo concede 150% de velocidade e 50% do uso de EU. Observe que, mesmo que apenas a escotilha de saída inferior seja usada, todas as escotilhas devem estar presentes para que a estrutura se forme. Os paralelos obtidos por esta máquina são dados por
<Latex formula="256 \times \Biggl( 1+\frac{\text{Tower Height}}{2} \Biggr)"/>
onde "Tower Height" é a quantidade de fatias na estrutura (não incluindo a fatia superior). Isso resulta em uma faixa de 512 a 1024 paralelos dependendo da altura da estrutura