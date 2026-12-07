---
item_ids:
- gregtech:gt.blockmachines:1002
navigation:
  title: Vacuum Freezer
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:1002
  position: -3001
---
# Vacuum Freezer
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:1002" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:1002" showIcon="left" /> (Vacuum Freezer, abreviado como VF e frequentemente chamado de "freezer") é um multibloco de processamento de Nível HV. Ele é comumente combinado com o [Electric Blast Furnace](./electric_blast_furnace.md) para resfriar seus lingotes quentes em lingotes comuns que podem passar por processamento adicional.

Nem todo produto do Electric Blast Furnace precisa de resfriamento. Antes de montar uma linha de produção, verifique os usos do produto no NEI. Se a fornalha já produzir um lingote comum, ele não precisa passar pelo Vacuum Freezer.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | HV |
| Tamanho da estrutura | 3×3×3, com um bloco de ar no centro |
| Energia | Escotilhas de Energia Padrão; Escotilhas de Energia Multi-Amp e a Laser não são suportadas |
| Overclocking | Overclocking imperfeito padrão: cada overclock usa 4× a energia e reduz a duração pela metade |
| Bônus de processamento | Sem bônus adicionais de velocidade, energia ou paralelos |
| Manutenção e poluição | Exige manutenção, não produz poluição e não precisa de Escotilha de Silenciador |

## Fabricação e Construção

As receitas atuais para o controlador e o revestimento são exibidas abaixo.

<RecipesFor id="gregtech:gt.blockmachines:1002" />

<RecipesFor id="gregtech:gt.blockcasings2:1" />

Construa um invólucro oco de 3×3×3 com o controlador no centro da segunda camada na face frontal. O bloco único no centro deve permanecer como ar; nenhuma bobina, gelo ou refrigerante é exigido dentro da estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:1002" showIcon="left" /> | 1, no centro da segunda camada na face frontal |
| <ItemLink id="gregtech:gt.blockcasings2:1" showIcon="left" /> | Pelo menos 16; as posições restantes de revestimento podem ser substituídas pelas escotilhas e barramentos listados abaixo |
| Escotilha de Energia | Pelo menos 1, em qualquer posição de revestimento |
| Escotilha de Manutenção | 1, em qualquer posição de revestimento |
| Barramento de Entrada ou Escotilha de Entrada | Pelo menos um de qualquer tipo, em qualquer posição de revestimento |
| Barramento de Saída ou Escotilha de Saída | Pelo menos um de qualquer tipo, em qualquer posição de revestimento |

Use um Barramento de Entrada e um Barramento de Saída para resfriar lingotes quentes. Para receitas de fluidos, instale as Escotilhas de Entrada e de Saída exigidas pela receita. Ambos os tipos de interface podem ser instalados ao mesmo tempo, mas a estrutura deve manter pelo menos 16 Frost Proof Machine Casings reais; escotilhas e barramentos não contam para esse mínimo.

Uma máquina usada apenas para lingotes quentes, com uma Escotilha de Energia, uma Escotilha de Manutenção, um Barramento de Entrada e um Barramento de Saída, exige **21 Frost Proof Machine Casings**. Adicionar mais escotilhas ou barramentos reduz o número necessário de blocos de revestimento de acordo, até o mínimo de 16.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar a estrutura e auxiliar na construção. Assim que estiver concluída, execute uma verificação de estrutura e use ferramentas de manutenção para resolver quaisquer problemas de manutenção mostrados pelo controlador.

## Capacidades

O Vacuum Freezer faz mais do que resfriar lingotes quentes. Suas receitas também incluem liquefazer certos gases, restaurar células de refrigerante e resfriar plasmas. As receitas têm diferentes requisitos de tensão e de entrada/saída, portanto apenas o nome de um item não determina se a máquina pode processá-lo.

- **Resfriamento de lingotes quentes**: Converte lingotes quentes do Electric Blast Furnace em seus equivalentes comuns, como Hot Nichrome Ingots.
- **Resfriamento de fluidos**: Aceita os gases ou plasmas exigidos por uma receita por meio de Escotilhas de Entrada e envia os produtos para Escotilhas de Saída.
- **Restauração de células de refrigerante**: Apenas células e componentes com uma receita correspondente no Vacuum Freezer podem ser processados; nem todo componente de reator pode ser reparado aqui.

A estrutura em si não consome refrigerante, embora receitas individuais possam exigir entradas de fluidos. Siga as entradas, saídas e o consumo de energia mostrados no NEI.

## Energia e Vazão

HV é o nível no qual a máquina se torna disponível, mas o Vacuum Freezer não se limita à energia HV. Atualizar sua Escotilha de Energia aumenta a tensão disponível e faz overclock nas receitas elegíveis. Ele também segue as regras habituais de [pulo de nível (tier-skipping)](/tierskipping_overcloking_parallels/tierskipping.md) de multiblocos.

O Vacuum Freezer não tem bobinas de aquecimento, portanto não recebe os descontos de calor do Electric Blast Furnace nem os overclocks perfeitos baseados em calor. Cada [overclock](/tierskipping_overcloking_parallels/overclocking.md) imperfeito padrão quadruplica o consumo de energia e reduz o tempo de processamento pela metade, aumentando a energia total consumida por cada operação.

Após expandir uma linha de produção do Electric Blast Furnace, verifique se os lingotes quentes estão acumulando na entrada do Vacuum Freezer. Os paralelos da fornalha, os bônus de bobina e a duração da receita afetam sua taxa real de saída. Igualar o nível da Escotilha de Energia das duas máquinas não garante vazão compatível.

> [!WARNING]
> Perder energia durante o processamento aborta a receita atual e destrói as entradas inseridas. A rede elétrica deve atender à tensão da receita e fornecer continuamente a energia exigida enquanto a máquina estiver funcionando.

## Roteamento de Lingotes Quentes

Um Electric Blast Furnace pode produzir tanto lingotes quentes quanto itens que não exigem resfriamento. Filtrar a entrada do Vacuum Freezer impede que produtos comuns encham seu Barramento de Entrada.

Um Barramento de Entrada comum suporta filtragem de receitas. Clique nele com o botão direito usando uma Chave de Fenda (Screwdriver) para alternar o filtro, sem segurar Shift; Shift + clique direito altera outras configurações de entrada. Quando ativado, o barramento aceita apenas itens reconhecidos pelo mapa de receitas da máquina. A filtragem de receitas não é o mesmo que aceitar apenas lingotes quentes, porque o Vacuum Freezer também pode processar outros itens.

Use as diretrizes a seguir ao escolher um sistema de transporte:

| Sistema de transporte | Considerações de roteamento |
| --- | --- |
| GregTech Item Pipes | Ative a filtragem de receitas válidas no Vacuum Freezer e deixe outro destino alcançável para os produtos restantes; considere a distância dos tubos e o comportamento de roteamento dos Restrictive Item Pipes |
| Ender IO Item Conduits | Configure filtros de inserção e prioridades de destino para que o Vacuum Freezer receba os itens que precisam de resfriamento enquanto outros produtos vão para o armazenamento |
| AE2 | Filtre por lingotes quentes específicos; dispositivos com filtragem por dicionário de minérios (ore dictionary) podem usar `ingotHot*` para corresponder a lingotes quentes |

Após conectar a automação, insira um lingote quente e um produto comum separadamente e verifique seus destinos. Certifique-se de que os lingotes resfriados também tenham uma rota de saída confiável para que um Barramento de Saída cheio não interrompa a produção.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| A estrutura está incompleta | O centro é ar; restam pelo menos 16 Frost Proof Machine Casings; há uma Escotilha de Energia, Escotilha de Manutenção, interface de entrada e interface de saída presentes |
| As entradas não entram | O barramento pertence a uma máquina formada; a filtragem de receitas está configurada corretamente; a direção do transporte, os filtros e as prioridades estão corretos |
| As entradas estão presentes, mas nenhuma receita está disponível | A entrada realmente exige resfriamento; o item ou fluido corresponde a uma receita; a Escotilha de Energia fornece tensão suficiente |
| Espaço de saída insuficiente | O Barramento de Saída ou a Escotilha de Saída corretos existem, não estão cheios e conseguem comportar a saída completa da receita |
| A máquina para imediatamente após iniciar | Verifique a energia disponível, perda nos cabos, buffers de energia e status de manutenção antes de inserir mais materiais de teste |

Veja [Máquinas Multibloco](./multiblocks_index.md) para a operação geral de multiblocos. Para maior capacidade de resfriamento mais adiante na progressão, confira o Cryogenic Freezer.

## Referências

- [Wiki do GTNH: Vacuum Freezer](https://wiki.gtnewhorizons.com/wiki/Vacuum_Freezer)