---
item_ids:
- gregtech:gt.blockmachines:1172
navigation:
  title: Cleanroom
  parent: ../multiblocks_index.md
  icon: gregtech:gt.blockmachines:1172
  position: 12
quest_ids:
- AAAAAAAAAAAAAAAAAAADrA
---

# Cleanroom

<GameScene interactive={true} wrap="square" align="right" width="320" height="280">
  <ImportStructureLib controller="gregtech:gt.blockmachines:1172" tier={2} />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:1172" showIcon="left" /> é uma instalação multibloco disponível em HV. Ela fornece um ambiente limpo para máquinas colocadas dentro dela, habilitando receitas para circuitos mais avançados ou mais baratos, placas de circuito e outros produtos.

A Cleanroom em si não recebe ingredientes de processamento nem produz itens. Coloque as máquinas de processamento reais dentro dela, forneça sua própria energia e organize suas entradas e saídas (I/O) de itens e fluidos. A Escotilha de Energia da Cleanroom alimenta apenas o ambiente.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | HV; a Cleanroom pode ser mantida com energia LV |
| Dimensões | Largura e comprimento externos de 3–15 blocos cada, altura de 4–15 blocos; uma base retangular é permitida |
| Primeira construção | 5×5×5, fornecendo um interior utilizável de 3×3×3 |
| Energia | Exatamente uma Escotilha de Energia comum; uma Escotilha de Energia LV pode aceitar 2A |
| Limpeza (Cleanness) | Sobe gradualmente de 0% a 100%; abaixo de 100%, as saídas de itens de receitas que exigem uma Cleanroom podem ser perdidas |
| Overclocking e bônus | Atualizar a Escotilha de Energia acelera a limpeza; isso não concede velocidade extra, paralelos ou desconto de energia às máquinas internas |
| Manutenção e poluição | Exige uma Escotilha de Manutenção; cada problema de manutenção reduz a limpeza máxima em 10 pontos percentuais; nenhuma poluição pode ser gerada no interior |

> [!WARNING]
> **Aguarde 100% de limpeza antes de fornecer ingredientes para receitas que exigem uma Cleanroom.** Abaixo de 100%, uma máquina pode consumir os ingredientes e executar a receita normalmente, mas perder uma saída de item.

## Fabricação e Construção

As receitas atuais para o controlador, Plascrete Blocks e Filter Machine Casings são exibidas abaixo.

<RecipesFor id="gregtech:gt.blockmachines:1172" />

<RecipesFor id="gregtech:gt.blockreinforced:2" />

<RecipesFor id="gregtech:gt.blockcasings3:11" />

### Sua Primeira Cleanroom 5×5×5

Essas dimensões incluem as paredes, o piso e o teto, deixando um interior de 3×3×3. Conclua o invólucro e o fornecimento de energia primeiro e, em seguida, adicione portas de acesso e transporte conforme necessário.

| Componente | Quantidade básica e posição |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:1172" showIcon="left" /> | Um, no centro do teto; o controlador deve ficar voltado horizontalmente, nunca para cima ou para baixo |
| <ItemLink id="gregtech:gt.blockcasings3:11" showIcon="left" /> | Oito, preenchendo o restante da área interna do teto |
| <ItemLink id="gregtech:gt.blockreinforced:2" showIcon="left" /> | 87, formando o piso, as paredes e o perímetro do teto; essa contagem já considera as duas escotilhas exigidas |
| Escotilha de Energia | Exatamente uma, substituindo um Plascrete Block |
| <ItemLink id="gregtech:gt.blockmachines:90" showIcon="left" /> | Exatamente uma, substituindo um Plascrete Block |

A pré-visualização acima mostra o invólucro. Ao construir, substitua dois Plascrete Blocks pela Escotilha de Energia e pela Escotilha de Manutenção. Cada porta de transporte válida ou bloco de vidro adicional substitui mais um Plascrete Block.

Construa na seguinte ordem:

1. Faça um piso sólido de 5×5 e construa as quatro paredes, reservando posições para energia, manutenção e acesso.
2. Construa o perímetro do teto com Plascrete Blocks. Coloque o controlador no centro e os oito Filter Machine Casings nas posições internas restantes.
3. Instale a Escotilha de Energia e a Escotilha de Manutenção e feche todas as lacunas restantes.
4. Coloque as máquinas de processamento, cabos e tubos dentro das paredes, acima do piso e abaixo dos filtros. Máquinas de processamento não podem substituir blocos de parede.
5. Verifique a estrutura, corrija todos os problemas de manutenção, conecte um fornecimento de energia estável e aguarde 100% de limpeza.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar e auxiliar na construção da estrutura. Antes de expandir, interrompa a produção e a entrada de ingredientes. Verifique e limpe a sala reconstruída antes de retomar o processamento.

### Expansão e Substituições de Revestimento

A base pode ser retangular. Mantenha o controlador no centro do teto e preencha todas as outras posições dentro do perímetro do teto com Filter Machine Casings. Se a largura ou o comprimento for par, qualquer uma das posições centrais ao longo desse eixo é válida. Se ambos forem pares, há quatro posições centrais possíveis.

A configuração padrão exige **pelo menos 20 Plascrete Blocks reais** e limita as substituições por outros blocos válidos. A proporção de substituição é calculada como “blocos de substituição ÷ (Plascrete Blocks + blocos de substituição)”; sua porcentagem é arredondada para baixo para um número inteiro e não deve exceder **30%**. Filtros e o controlador são excluídos desse cálculo. Escotilhas de Energia e Manutenção, portas, vidro e portas de transporte contam como substituições.

| Substituição | Regras de posicionamento |
| --- | --- |
| Escotilha de Energia comum e Escotilha de Manutenção | Posições de Plascrete; exatamente uma de cada |
| GT Machine Hulls e Cable Diodes | Posições de Plascrete; usados para transporte através do invólucro |
| Vidro válido | Posições de Plascrete; vidro comum do vanilla é inválido |
| IC2 Reinforced Door | Paredes laterais, longe de bordas verticais e cantos; não no piso ou no teto |
| OpenBlocks Elevators e Ender IO Travel Anchors | Posições de Plascrete, incluindo o piso |

Vidro de nível EV e superior é aceito. A configuração padrão do modpack também permite blocos específicos, como o vidro escalonado do BartWorks, incluindo vidro HV. Portanto, nem todo vidro válido precisa ser EV, e nem todo vidro decorativo é uma substituição válida.

A Cleanroom não precisa de Barramentos de Entrada, Barramentos de Saída, escotilhas de fluidos ou Escotilha de Silenciador, e estes não podem substituir seus blocos de parede. Entregue itens e fluidos diretamente nas interfaces das próprias máquinas de processamento no interior.

O <ItemLink id="ExtraUtilities:etherealglass:0" showIcon="left" /> do Extra Utilities é recomendado como passagem, permitindo que os jogadores atravessem sem reduzir a limpeza.

## Usos e Primeira Inicialização

**Algumas receitas** em Circuit Assemblers, Laser Engravers, Assembling Machines, Cutting Machines e Autoclaves exigem um ambiente limpo. Verifique a nota “Requires Cleanroom” de cada receita individual no NEI.

Antes da primeira inicialização, desligue as máquinas de processamento ou retenha seus ingredientes e prepare a sala:

1. Confirme que o controlador relata uma estrutura completa com as contagens corretas de escotilhas.
2. Corrija todos os seis problemas de manutenção. Veja [Máquinas Multibloco: Manutenção](../multiblocks_index.md#maintenance).
3. Feche as portas e certifique-se de que nenhum equipamento interno gere poluição.
4. Alimente a Cleanroom continuamente e observe sua limpeza subir.
5. Ao atingir 100%, conecte cada máquina de processamento ao seu próprio fornecimento de energia e insira os ingredientes para iniciar o processamento.

Máquinas monobloco comuns do GT podem iniciar receitas que exigem uma Cleanroom assim que a limpeza estiver acima de 0%, mas suas saídas não têm garantia de segurança. A perda de itens devido à limpeza insuficiente é decidida **quando a receita começa e consome seus ingredientes**. Atingir 100% na metade do processamento não recupera uma saída já selecionada para perda.

100% de limpeza remove apenas as perdas causadas pelo ambiente. Uma receita com saídas inerentemente probabilísticas ainda usa as chances mostradas no NEI.

Alguns multiblocos posteriores, como o Large Chemical Reactor e o Hyper-Intensity Laser Engraver, não precisam ser colocados dentro de uma Cleanroom. **Todas as máquinas multibloco possuem um ambiente de sala limpa integrado.**

## Limpeza e Energia

HV é o nível de desbloqueio do controlador, não o nível mínimo de energia. Com uma Escotilha de Energia LV, a Cleanroom consome inicialmente **40 EU/t**. O consumo diminui gradualmente conforme a limpeza sobe, atingindo **4 EU/t** em 100%.

40 EU/t excede a saída nominal de um gerador LV, mas a Escotilha de Energia LV da Cleanroom pode aceitar 2A. Para uma primeira construção, use dois geradores LV ou outra fonte LV que possa fornecer energia suficiente continuamente, com cabeamento dimensionado para a corrente. Um único gerador LV de 32 EU/t não consegue limpar a sala a partir de 0% sozinho. Considere também as perdas nos cabos.

O exemplo a seguir pressupõe uma **altura externa de cinco blocos, nenhum problema de manutenção, portas fechadas e limpeza de 0% a 100%**. Os tempos pressupõem operação normal a 20 TPS.

| Nível da Escotilha de Energia | Consumo inicial | Consumo a 100% | Tempo aproximado de limpeza |
| --- | --- | --- | --- |
| LV | 40 EU/t | 4 EU/t | 15 minutos |
| MV | 40 EU/t | 4 EU/t | 15 minutos |
| HV | 160 EU/t | 16 EU/t | 7 minutos e 30 segundos |
| EV | 640 EU/t | 64 EU/t | 3 minutos e 45 segundos |

MV não limpa mais rápido que LV. A partir de HV, o overclocking imperfeito padrão multiplica a energia por quatro e reduz o tempo de limpeza pela metade a cada overclock. Salas mais altas levam mais tempo para limpar; aumentar apenas a largura ou o comprimento não prolonga um ciclo de limpeza.

**Alimente a Cleanroom e suas máquinas de processamento separadamente.** O nível da Escotilha de Energia da Cleanroom não limita a tensão das máquinas internas nem concede bônus de overclocking a elas. Some o consumo da Cleanroom ao de todas as máquinas de processamento ao dimensionar o fornecimento de energia.

Mantenha a sala funcionando após atingir 100%. Não a desligue para economizar sua energia ociosa. Após um desligamento, falha de energia ou quebra da estrutura, restaure o ambiente e confirme 100% de limpeza antes de retomar o processamento.

## Acesso, Energia e Transporte Através das Paredes

### Acesso

Uma IC2 Reinforced Door fornece acesso. Quando uma porta aberta é detectada, a Cleanroom perde limpeza continuamente, normalmente dois pontos percentuais a cada cinco segundos. Feche as portas após o uso. Para acesso frequente, use o <ItemLink id="ExtraUtilities:etherealglass:0" showIcon="left" /> do Extra Utilities para evitar abrir uma porta repetidamente.

Portas de madeira, portas de ferro do vanilla, buracos e tubos comuns não são blocos de parede válidos para a Cleanroom. Não deixe uma abertura para cabos de energia ou cabos ME.

### Energia Através das Paredes

Embuta um **GT Machine Hull** ou **Cable Diode** do nível apropriado na parede, conectando o fornecimento de energia externo aos cabos internos das máquinas. Por exemplo, um <ItemLink id="gregtech:gt.blockmachines:13" showIcon="left" /> pode conduzir energia HV através da parede.

Um Machine Hull envia energia pela sua face frontal e aceita energia pelas outras faces. Deixe sua saída voltada para dentro e conecte os cabos em ambos os lados. Para correntes mais altas, use um Cable Diode com classificação adequada e verifique a capacidade de corrente de ambos os trechos de cabos.

> [!WARNING]
> Ao atualizar a tensão fornecida às máquinas internas, verifique também os Machine Hulls, Cable Diodes e cabos na parede. Conectar energia de nível superior a uma porta antiga de nível inferior causa uma explosão por sobretensão. Um hull sem energia usado apenas para transporte de itens não precisa ser atualizado junto com a tensão da máquina.

### Itens e Fluidos

Os GT Machine Hulls possuem um slot de item e um buffer de fluido, permitindo que sirvam como contêineres de transferência através da parede. Use tubos ou Conveyor Modules em ambos os lados para inserir e extrair desse buffer e, em seguida, entregar às máquinas internas. O hull não processa receitas nem distribui tudo automaticamente para as máquinas pretendidas.

Use portas separadas para ingredientes, produtos e fluidos diferentes sempre que prático, para que materiais indesejados não encham um pequeno buffer compartilhado. Configure as faces de entrada, faces de saída e saída automática das máquinas de processamento separadamente; um hull na parede não substitui essas configurações.

Com o AE2, estabeleça um vínculo usando <ItemLink id="appliedenergistics2:tile.BlockWirelessConnector" showIcon="left" />s dentro e fora da sala e, em seguida, conecte as ME Interfaces, barramentos e outros dispositivos internos. Wireless Connectors não ocupam posições de parede, deixando mais espaço na cota de substituição de revestimentos.

Alimentar a rede ME não fornece EU do GT para suas máquinas de processamento. Forneça energia às máquinas por meio de Machine Hulls, Cable Diodes ou uma configuração separada de P2P de EU do GT.

## Manutenção, Poluição e Monitoramento

Cada problema de manutenção não resolvido reduz a limpeza máxima em **10 pontos percentuais**. Um problema limita-a a 90%, e dois a 80%. A Cleanroom ainda pode funcionar, mas não consegue atingir os 100% seguros. Após os reparos, aguarde a recuperação da limpeza antes de retomar receitas que exigem o ambiente.

> [!WARNING]
> Não coloque geradores poluentes ou outros equipamentos poluentes dentro da Cleanroom. A poluição de uma máquina interna zera a limpeza e aciona todos os seis problemas de manutenção, parando a Cleanroom. Uma Escotilha de Silenciador não resolve isso. Mova a fonte de poluição para fora e, em seguida, repare, reinicie e limpe a sala novamente.

Use a interface (GUI) do controlador e o Waila para verificar a limpeza, manutenção e operação. Um Industrial Information Panel ou uma Needs Maintenance Cover conectada a uma luz ou alarme pode ajudar a monitorar problemas de manutenção. Não ter problemas de manutenção não significa que a limpeza já esteja em 100%; verifique o ambiente após abrir portas, falhas de energia ou reinicializações.

O controlador também emite um sinal de redstone em todos os lados refletindo a limpeza. **100% corresponde à intensidade de sinal 15.** Para controlar a entrada de ingredientes automaticamente, verifique a intensidade 15. Qualquer sinal diferente de zero é insuficiente, já que uma limpeza baixa também pode produzir um sinal. Verificações de estrutura e atualizações de redstone têm um atraso, portanto mantenha as portas fechadas, a energia estável e a manutenção resolvida junto com qualquer intertravamento.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | Dimensões externas, um controlador central no teto voltado horizontalmente, filtros em todo o teto interno e paredes e piso totalmente fechados |
| Contagem incorreta de escotilhas | Exatamente uma Escotilha de Energia comum e uma Escotilha de Manutenção; nenhum Barramento de Entrada, escotilha de fluidos ou Escotilha de Silenciador no invólucro |
| A sala não forma após adicionar vidro ou portas | Se as substituições são válidas, se restam pelo menos 20 Plascrete Blocks e se todas as substituições juntas respeitam o limite percentual |
| Desligamento imediato com energia LV | Se apenas um gerador de 32 EU/t está conectado; energia inicial sustentada suficiente, capacidade de corrente do cabo, perdas nos cabos e buffer de energia |
| Energia MV não acelera a limpeza | MV não possui overclock de limpeza; a limpeza mais rápida começa em HV. Atualize a Escotilha de Energia e o cabeamento de alimentação antes de aumentar a tensão |
| A limpeza fica parada em 90% ou 80% | Problemas de manutenção não resolvidos; se a limpeza continuar caindo, verifique também se há Reinforced Doors abertas |
| Ingredientes consumidos, mas falta uma saída de item | Se a limpeza estava em 100% quando a receita começou; depois verifique as chances inerentes de saída e a configuração de saída da máquina |
| A máquina interna ainda exige uma Cleanroom | Se ela está totalmente dentro, se a Cleanroom está formada com limpeza acima de 0% e se ocorreu uma verificação de estrutura desde a colocação ou expansão |
| A Cleanroom funciona, mas uma máquina interna não | Energia separada da máquina, tensão, ingredientes, fluidos, configuração do Circuito Integrado e espaço de saída |
| A limpeza zera repentinamente com todos os problemas de manutenção | Encontre e remova uma fonte interna de poluição, repare a manutenção e reinicie; retenha os ingredientes de processamento |

Veja [Máquinas Multibloco](../multiblocks_index.md) para controles gerais de ferramentas, manutenção e orientações sobre falha de energia.

## Referências

- [Wiki do GTNH: Cleanroom](https://wiki.gtnewhorizons.com/wiki/Cleanroom)