---
item_ids:
- gregtech:gt.blockmachines:15513
navigation:
  title: Depósito de Armazenamento Amazon
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15513
categories:
- Structure Reworks
author: Skorched
date: 2026-05-16
---

# Depósito de Armazenamento Amazon

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15513"/>
</GameScene>
O <Color id="GREEN">Depósito de Armazenamento Amazon (AWD)</Color> é um multibloco de nível IV para empacotar e desempacotar vários itens. Ele é uma melhoria direta da empacotadora de bloco único, operando a até <Color id="GREEN">900%</Color> de velocidade, usando apenas <Color id="RED">75%</Color> do EU/t normalmente exigido e oferecendo <Color color="#ed6401">16</Color> paralelos.

O <Color id="GREEN">AWD</Color> pode processar tanto receitas de empacotamento quanto de desempacotamento e é, em todos os aspectos, __muito__ mais rápido do que seu antecessor de bloco único.

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Velocidade por Nível: A velocidade da receita agora depende do nível da carcaça de tubo de item, variando de 200-900% (o máximo antigo era 600%)

## Construção
O <Color id="GREEN">AWD</Color> possui um componente dividido por nível. As carcaças de tubo de item determinam o bônus de velocidade da máquina. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser </Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura com os subcanais "item_pipe" e "glass" para especificar o nível desses componentes.

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15513" /> <ItemImage id="gregtech:gt.blockmachines:15513" />
- 4-15 <ItemLink id="miscutils:gtplusplus.blockcasings.3:9" /> <ItemImage id="miscutils:gtplusplus.blockcasings.3:9" />
- 3 Carcaça de Tubo de Item <ItemImage id="gregtech:gt.blockcasings11:5" />
- 3 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15" />
- 2 <ItemLink id="gregtech:gt.blockframes:32" /> <ItemImage id="gregtech:gt.blockframes:32" />
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes:
Os <Color id="GREEN">AWDs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">AWD</Color> é uma melhoria direta da empacotadora e desempacotadora de bloco único porque pode processar ambos os tipos de receitas, opera a até <Color id="GREEN">900%</Color> de velocidade, usa apenas <Color id="RED">75%</Color> do EU/t normalmente exigido e oferece <Color color="#ed6401">16</Color> paralelos por nível de voltagem, conforme visto nas tabelas a seguir.
| Nível | Carcaça de Tubo de Item | Velocidade |
| --------------- | --------------- | --------------- |
| 1 | Estanho | 200% |
| 2 | Latão | 300% |
| 3 | Electro | 400% |
| 4 | Platina | 500% |
| 5 | Ósmio | 600% |
| 6 | Quântio | 700% |
| 7 | Electro Fundido | 800% |
| 8 | Plutônio Negro | 900% |

----------


| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| -------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 16 | 32 | 48 | 64 | 80 | 96 | 112 | 128 | 144 | 160 | 176 | 192 | 208 | 224 | 240 |