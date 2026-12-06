---
item_ids:
- gregtech:gt.blockmachines:15511
navigation:
  title: Fábrica de Fios Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15511
categories:
- Structure Reworks
author: Skorched
date: 2026-05-26
---

# Fábrica de Fios Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15511"/>
</GameScene>
A <Color id="GREEN">Fábrica de Fios Industrial (FFI)</Color> é um multibloco de nível IV para trefilar fios a partir de metais. A <Color id="GREEN">FFI</Color> é uma melhoria direta do laminador de fios de bloco único porque ganha até 400% de bônus de velocidade dependendo do nível da carcaça de tubo de item, usa apenas 75% do EU/t normalmente exigido e oferece 4 paralelos por nível de voltagem. A separação de entradas deve ser ativada na FFI para usar diferentes circuitos programados dentro da mesma máquina.

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Tubos de Item por Nível: Bônus de velocidade variando de 50 a 400% (máx. anterior de 300%) com base nos níveis de Carcaça de Tubo de Item
> - Estrutura: Mais espaço para carcaças, permitindo mais barramentos e escotilhas

## Construção
A <Color id="GREEN">FFI </Color> possui um componente dividido por nível. As carcaças de tubo de item determinam o bônus de velocidade da máquina. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. Escotilhas de energia multi-ampere e a laser não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura com os subcanais "item_pipe" e "glass" para especificar o nível desses componentes. 
### Requer:

- 1 <ItemLink id="gregtech:gt.blockmachines:15511" /> <ItemImage id="gregtech:gt.blockmachines:15511" />
- 14-35 <ItemLink id="miscutils:miscutils.blockcasings:6" /> <ItemImage id="miscutils:miscutils.blockcasings:6" />
- 15 Vidro por Nível (qualquer)
- 3 Carcaça de Tubo de Item <ItemImage id="gregtech:gt.blockcasings11:5" />
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">FFIs</Color> podem compartilhar cada um de seus lados para economizar carcaças, vidro e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 
## Uso

| Nível | Carcaça de Tubo de Item | Bônus de Velocidade |
| --------------- | --------------- | --------------- |
| 1 | Estanho | 50% |
| 2 | Latão | 100% |
| 3 | Electro | 150% |
| 4 | Platina | 200% |
| 5 | Ósmio | 250% |
| 6 | Quântio | 300% |
| 7 | Electro Fundido | 350% |
| 8 | Plutônio Negro | 400% |

----------


| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| -------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 |


### Separação de Entradas
A separação de entradas deve ser ativada na <Color id="GREEN">FFI</Color> para evitar que ingredientes __SÓLIDOS__ em diferentes barramentos de entrada sejam usados na mesma receita, incluindo circuitos programados. Isso significa que uma única <Color id="GREEN">FFI</Color> com vários barramentos de entrada pode suportar vários circuitos diferentes simultaneamente.