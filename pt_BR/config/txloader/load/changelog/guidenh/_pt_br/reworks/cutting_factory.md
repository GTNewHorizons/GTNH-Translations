---
item_ids:
- gregtech:gt.blockmachines:15540
navigation:
  title: Fábrica de Corte Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15540
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---
# Fábrica de Corte Industrial

<GameScene wrap="square" align="right">
  <ImportStructure src="../assets/reworks/cutting.snbt"/>
</GameScene>

A <Color id="GREEN">Fábrica de Corte Industrial (FCI)</Color> é um multibloco de nível IV para cortar hastes, wafers, blocos e muito mais. A <Color id="GREEN">FCI</Color> é uma melhoria direta da máquina de corte de bloco único porque opera a até <Color id="BLUE">450%</Color> de velocidade, usa apenas <Color id="RED">60%</Color> do EU/t normalmente exigido e oferece até <Color id="GREEN">6</Color> paralelos por nível de voltagem. Os bônus exatos e o nível máximo das escotilhas de energia dependem do nível da lâmina de serra no controlador. Apenas uma lâmina de serra é necessária e todos os quatro níveis têm durabilidade ilimitada — elas são um custo único para aprimorar a máquina. A lâmina de serra de metal transcendente <ItemImage id="gregtech:gt.metaitem.01:32105"/> é a mais poderosa e desbloqueia a capacidade de usar uma escotilha de energia multi-ampere em vez de escotilhas de energia comuns. A separação de entradas deve ser ativada na <Color id="GREEN">FCI</Color> para usar diferentes circuitos programados e/ou não consumíveis dentro da mesma máquina.
<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Paralelos: Agora independentes do Nível de Voltagem, mas ligados às lâminas de serra usadas (máx. 6, antes 4)
> - Velocidade: Também ligada às lâminas de serra (máx. 450%, antes 300%)
> - Energia: TAMBÉM ligada às lâminas de serra (mín. 60%, antes 75%)

## Construção
A <Color id="GREEN">Fábrica de Corte Industrial</Color> não possui componentes divididos por nível. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Uma <Color id="GREEN">Escotilha de Energia Multi-Ampere</Color> é permitida se usar uma lâmina de serra de metal transcendente. Use uma chave de fenda no controlador para desativar animações. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15540"/><ItemImage id="gregtech:gt.blockmachines:15540"/>
- 10-30 <ItemLink id="miscutils:gtplusplus.blockcasings.2:13"/><ItemImage id="miscutils:gtplusplus.blockcasings.2:13"/>
- 18 <ItemLink id="miscutils:blockFrameGtTantalumCarbide"/><ItemImage id="miscutils:blockFrameGtTantalumCarbide"/>
- 13 <ItemLink id="gregtech:gt.sheetmetal:334"/><ItemImage id="gregtech:gt.sheetmetal:334"/>
- 1+ Escotilha de Energia (qualquer estrutura, nível limitado pela lâmina de serra) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer estrutura) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer estrutura) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer estrutura) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer estrutura) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer estrutura) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">FCIs</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura, vidro e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
A <Color id="GREEN">Fábrica de Corte Industrial</Color> é uma melhoria direta da máquina de corte de bloco único porque opera a até 450% de velocidade, usa apenas 60% do EU/t normalmente exigido e oferece até 6 paralelos por nível de voltagem. Os bônus exatos e o nível máximo das escotilhas de energia dependem do nível da lâmina de serra no controlador. 

Uma lâmina de serra é necessária no controlador para executar qualquer receita na <Color id="GREEN">FCI</Color>. Todos os quatro níveis têm durabilidade ilimitada — elas são um custo único para aprimorar a máquina. Empilhar várias juntas no controlador não tem efeito na operação da máquina. A lâmina de serra de metal transcendente é a mais poderosa e desbloqueia a capacidade de usar uma escotilha de energia multi-ampere em vez de escotilhas de energia comuns.

A separação de entradas deve ser ativada na <Color id="GREEN">FCI</Color> para evitar que ingredientes SÓLIDOS em diferentes barramentos de entrada sejam usados na mesma receita, incluindo quaisquer circuitos programados ou a lâmina fatiadora. Isso significa que uma única <Color id="GREEN">FCI</Color> com vários barramentos de entrada pode suportar vários circuitos programados diferentes simultaneamente. Só não se esqueça de permanecer acima do número mínimo de estruturas da fábrica de corte. Ingredientes FLUIDOS são sempre compartilhados independentemente da separação de entradas, a menos que a escotilha de entrada esteja colorida.