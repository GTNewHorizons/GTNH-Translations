---
item_ids:
- gregtech:gt.blockmachines:15568
navigation:
  title: Centro de Drones
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15568
categories:
- Structure Reworks
author: Skorched
date: 2026-05-23
---

# Centro de Drones

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15568"/>
</GameScene>
O <Color id="GREEN">Centro de Drones</Color> é um multibloco de nível IV para reparos de manutenção automáticos, controle de energia e monitoramento de máquinas próximas. <Color id="RED">Drones</Color> são inseridos por meio de um barramento de entrada e atendem a quaisquer máquinas dentro do alcance que tenham um <Color id="BLUE">Módulo de Enlace Descendente de Drone</Color> <ItemImage id="gregtech:gt.blockmachines:9401" /> instalado (substitui a escotilha de manutenção). O <Color id="GREEN">Centro</Color> não consome energia e os reparos de manutenção são gratuitos, mas há uma pequena chance a cada segundo de um drone cair e ser anulado. Existem quatro níveis de drones no total, com alcances progressivamente maiores e vidas úteis mais longas. O drone T4 também desbloqueia a capacidade de operar entre dimensões. Infelizmente, os drones não voam de fato nem saem do Centro de Drones. 
<br clear="all"/>

> [!NOTE]
> Estas são as principais alterações no multibloco:
> - Nova Lógica de Sincronização: O controle de máquinas agora realmente funciona independentemente da linha de visão
> - Agrupamento Personalizado de Máquinas: Organize suas máquinas em grupos personalizados para melhor gerenciamento
> - Botão de Alternância Aprimorado: O botão de alternância agora liga/desliga todas as máquinas por grupo
> - Conexões Interdimensionais: Use os novos Drones T4 para ativar conexões dimensionais e alcance infinito
> - Chaves de Conexão: Evite que seus drones T4 se conectem às plataformas de mineração de outros jogadores!
> - Gravador de Produção: Acompanhe o que sua fábrica está realmente fazendo!


## Construção
O <Color id="GREEN">Centro de Drones</Color> não possui componentes divididos por nível nem escotilha de manutenção, escotilha de energia ou escotilha de silenciador. A única coisa de que ele precisa é um barramento de entrada para os drones. O cânhamo (hempcrete) pode ser de qualquer cor e não tem efeito na operação da máquina. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura.

Exclusivo do <Color id="GREEN">Centro de Drones</Color> é o <Color id="BLUE">Módulo de Enlace Descendente de Drone</Color>, que substitui a escotilha de manutenção em OUTRAS máquinas para conectá-las à rede para reparos de manutenção automáticos, controle de energia e monitoramento. O Módulo de Enlace Descendente de Drone procura por um Centro de Drones ativo a cada 10 segundos até encontrar um, então tente não ter muitos sem uma conexão ativa para evitar picos de lag. Clique com o botão direito no Módulo de Enlace Descendente de Drone para renomear a máquina hospedeira e facilitar a identificação. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15568" /> <ItemImage id="gregtech:gt.blockmachines:15568" />
- 61 <ItemLink id="gregtech:gt.blockcasings2:13" /> <ItemImage id="gregtech:gt.blockcasings2:13" />
- 47 <ItemLink id="gregtech:gt.blockframes:305" /> <ItemImage id="gregtech:gt.blockframes:305" />
- 29 <ItemLink id="chisel:hempcrete" /> (qualquer cor) <ItemImage id="chisel:hempcrete" /> 
- 28 <ItemLink id="gregtech:gt.blockframes:32" /> <ItemImage id="gregtech:gt.blockframes:32" />
- 20-26 <ItemLink id="gregtech:gt.blockcasings2" /> <ItemImage id="gregtech:gt.blockcasings2" />
- 1+ Barramento de Entrada (qualquer carcaça de máquina de aço) <ItemImage id="gregtech:gt.blockmachines:70" />

### Compartilhamento de Paredes
As máquinas podem compartilhar o mesmo <Color id="BLUE">Módulo de Enlace Descendente de Drone</Color> sem problemas; os controladores aparecem separadamente no controle de energia e no monitoramento. 

## Uso
<Color id="RED">Drones</Color> são inseridos através de um barramento de entrada na estrutura. Ao iniciar a máquina, o controlador consome o drone de maior nível disponível para atender a todas as máquinas dentro do alcance que tenham um <Color id="BLUE">Módulo de Enlace Descendente de Drone</Color> instalado. O drone ativo funciona até "cair" com base em uma chance aleatória a cada segundo. Quando isso acontece, o drone ativo é anulado e o próximo drone de maior nível disponível assume a função. Veja o nível do drone atual no WAILA do controlador e recupere-o quebrando o controlador, se necessário. 

### Drones
Existem quatro níveis de drones disponíveis. Todos são funcionalmente iguais, mas os níveis mais altos têm alcances maiores e vidas úteis médias mais longas, conforme visto na tabela a seguir. Os drones T3 e T4 são até mesmo inquebráveis, embora sejam desbloqueados muito depois da escotilha de manutenção de fita automática. Para ativar a conexão interdimensional, o módulo de enlace descendente deve ter a mesma chave que o <Color id="GREEN">Centro de Drones</Color> 

| Nível | Alcance | Probabilidade de Cair | Vida Útil Média | Interdimensional |
| --------------- | --------------- | --------------- | --------------- | --------------- |
| 1 | 128 | 1 / 28.800 a cada segundo | 8 horas | \u274c |
| 2 | 512 | 1 / 172.800 a cada segundo | 48 horas | \u274c|
| 3 | 4096 | Nunca | Infinita | \u274c|
| 4 | 4096 | Nunca | Infinita | \u2705 |

O alcance é determinado pela <Color id="RED">Distância Euclidiana</Color> entre um <Color id="BLUE">Módulo de Enlace Descendente de Drone</Color> e o controlador do <Color id="GREEN">Centro de Drones</Color>. Use a seguinte equação para calcular a distância a partir das coordenadas deles:

<Latex formula="\text{Distance} = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2 + (z_1 - z_2)^2}" />

### Controle de Energia
Todas as máquinas com um <Color id="BLUE">Módulo de Enlace Descendente de Drone</Color> instalado aparecem na lista de máquinas dentro da interface do controlador. As máquinas podem ser renomeadas, destacadas no mundo e ativadas/desativadas remotamente. Também há botões na interface do controlador para ativar/desativar TODAS as máquinas na mesma dimensão, independentemente da distância. O controle de energia é extremamente útil ao tentar reativar tudo após uma falta de energia ou ao se preparar para aprimorar/mover um <ItemLink id="gregtech:gt.blockmachines:13106" /> .