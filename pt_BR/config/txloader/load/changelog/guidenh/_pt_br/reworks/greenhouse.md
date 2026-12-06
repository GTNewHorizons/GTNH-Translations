---
item_ids:
- gregtech:gt.blockmachines:12792
navigation:
  title: Estufa Industrial Extrema
  parent: reworks.md
  icon: gregtech:gt.blockmachines:12792
categories:
- Structure Reworks
author: Skorched
date: 2026-05-16
---

# Estufa Industrial Extrema

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:12792"/>
</GameScene>
A <Color id="GREEN">Estufa Industrial Extrema (EIG)</Color> é um multibloco de nível IV para cultivar milhares de plantações sem a necessidade de uma fazenda gigantesca. Todas as sementes são cultivadas e colhidas dentro da máquina e nunca são colocadas fisicamente no mundo, economizando TPS e simplificando a logística. A capacidade da <Color id="GREEN">EIG</Color> é determinada pelo nível da escotilha de energia e, portanto, pelo nível do vidro. Sementes de <Color id="RED">CropsNH</Color> NÃO são suportadas e devem ser cultivadas na Fazenda Industrial em vez disso. Água é exigida o tempo todo e Weed-EX é exigido se houver mais de 1.000 sementes. Caso contrário, aproximadamente 1% das sementes são anuladas a cada operação. Fertilizante é opcional e aumenta a quantidade total de colheitas por colheita. 

<br clear="all"/>

> [!NOTE]
> Além de a <Color id="GREEN">EIG</Color> agora parecer... bem, uma estufa, ela possui recursos automatizados de preparação de solo! Após uma verificação de estrutura concluída, ela arará automaticamente a terra e colocará blocos de água no interior.
> Agora ela também suporta totalmente o posicionamento automático usando os mesmos métodos de outros multiblocos!<ItemImage id="structurelib:item.structurelib.constructableTrigger" />


## Construção
A <Color id="GREEN">EIG</Color> possui um componente dividido por nível. O vidro determina o nível máximo da escotilha de energia. Barramentos/escotilhas podem substituir qualquer carcaça de fazenda estéril em qualquer lugar da estrutura. <Color id="RED">Escotilhas Multi-Ampere e a Laser </Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Os blocos de terra dentro da <Color id="GREEN">EIG</Color> devem ser terra fertilizada do mod RandomThings e as lâmpadas devem ser lâmpadas roxas do mod ProjectRed Illumination. As lâmpadas não podem ser de nenhuma outra cor, mas podem estar energizadas e/ou invertidas. A terra é arada e a água é gerada gratuitamente assim que a estrutura é formada e, portanto, NÃO precisam ser colocadas manualmente. Uma <ItemLink id="gregtech:gt.blockmachines:12972" /> <ItemImage id="gregtech:gt.blockmachines:12972" /> é recomendada em vez de uma escotilha de entrada para fornecer água. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:12792" /> <ItemImage id="gregtech:gt.blockmachines:12792"/>
- 102 Vidro por Nível (correspondente ao nível de voltagem) <ItemImage id="bartworks:BW_GlasBlocks:15" />
- 70-85 <ItemLink id="miscutils:gtplusplus.blockcasings.2:15" /> <ItemImage id="miscutils:gtplusplus.blockcasings.2:15" />
- 33 <ItemLink id="gregtech:gt.blockframes:316" /> <ItemImage id="gregtech:gt.blockframes:316" />
- 21 <ItemLink id="RandomThings:fertilizedDirt" /> <ItemImage id="RandomThings:fertilizedDirt" />
- 3 Lâmpadas Roxas (ProjectRed Illumination, comuns ou invertidas)

- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />

### Compartilhamento de Paredes
As <Color id="GREEN">EIGs</Color> podem compartilhar cada um de seus lados para economizar carcaças, vidro, caixas de estrutura e barramentos/escotilhas. Isso inclui a escotilha de reservatório para fornecer água. 

## Uso
A <Color id="GREEN">EIG</Color> possui três modos de operação, listados abaixo. Alterne os modos no menu de configuração dentro do controlador, ou clicando com o botão direito no controlador com uma chave de fenda. Sementes podem ser inseridas ou extraídas pela interface do controlador enquanto a máquina estiver desativada, independentemente do modo atual. O modo de operação NÃO gera sementes adicionais, apenas produtos.

- <Color id="GREEN">Entrada</Color> - Insere sementes (e quaisquer blocos necessários) na EIG através do barramento de entrada. Não consome energia.
- <Color id="RED">Operação</Color> - Faz as sementes crescerem e colhe as plantações. Consome 1A de energia com 1 escotilha de energia, ou 4A de energia com 2 escotilhas de energia.
- <Color id="BLUE">Saída</Color> - Extrai sementes (e quaisquer blocos necessários) da EIG através do barramento de saída. Não consome energia.

O modo IC2 no menu de configuração era para sacos de sementes do IC2 antes de serem obsoletos no GTNH 2.9. Agora, ele não faz nada, assim como o modo de umidade, e deve estar desativado para a máquina funcionar. Sementes de CropsNH NÃO são suportadas e devem ser cultivadas na Fazenda Industrial em vez disso.