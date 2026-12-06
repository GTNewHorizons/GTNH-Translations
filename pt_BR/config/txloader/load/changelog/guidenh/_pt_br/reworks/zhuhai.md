---
item_ids:
- gregtech:gt.blockmachines:15544
navigation:
  title: Porto de Pesca de Zhuhai
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15544
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Porto de Pesca de Zhuhai

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15544"/>
</GameScene>
O <Color id="GREEN">Porto de Pesca de Zhuhai</Color> é um multibloco de nível IV para a produção em massa de peixes e outros espólios variados. O <Color id="GREEN">Zhuhai</Color> é uma melhoria direta do Coletor de Peixes de bloco único <ItemImage id="miscutils:blockFishTrap"/> porque é significativamente mais rápido com seus overclocks e oferece $$2 \times (\text{Nível} + 1)$$ paralelos. A única entrada da máquina é energia e as saídas são totalmente aleatórias. Cada uma das três receitas disponíveis (peixe, lixo ou tesouro) tem sua própria tabela de espólios exclusiva e é escolhida com um circuito programado específico no controlador/barramento de entrada. 
<br clear="all"/>

> [!NOTE]
> Apenas a estrutura em si mudou; a funcionalidade principal do multibloco continua igual à anterior

## Construção
O <Color id="GREEN">Zhuhai</Color> não possui componentes divididos por nível. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. Escotilhas de energia multi-ampere e a laser não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. A água é um custo único para preparar a máquina e é inserida na estrutura por meio de uma escotilha de reservatório ou escotilha de entrada. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15544"/><ItemImage id="gregtech:gt.blockmachines:15544"/>
- 160-167 <ItemLink id="miscutils:gtplusplus.blockcasings.3"/><ItemImage id="miscutils:gtplusplus.blockcasings.3"/>
- 12 <ItemLink id="gregtech:gt.sheetmetal:306"/><ItemImage id="gregtech:gt.sheetmetal:306"/>
- 12 <ItemLink id="gregtech:gt.blockframes:306"/><ItemImage id="gregtech:gt.blockframes:306"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
Os <Color id="GREEN">Portos de Pesca de Zhuhai</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">Zhuhai</Color> é uma melhoria direta do Coletor de Peixes de bloco único porque é significativamente mais rápido com seus overclocks e oferece $$2 \times (\text{Nível} + 1)$$ paralelos, conforme visto na tabela a seguir.
| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 |