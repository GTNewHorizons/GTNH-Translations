---
item_ids:
- gregtech:gt.blockmachines:1126
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAADAA=="}
navigation:
  title: Distillation Tower
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:1126
  position: -3001
---
# Distillation Tower
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:1126" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:1126" showIcon="left" /> (Distillation Tower, abreviada como DT e frequentemente chamada de "large distillery") é um multibloco de processamento de Nível HV. Ela separa um fluido em todas as frações listadas em sua receita do NEI ao mesmo tempo. Como melhoria direta em relação à Distillery monobloco, é comumente usada para processar óleo, Wood Tar, biomassa e vários fluidos químicos.

A altura exigida de uma Distillation Tower depende do número de saídas de fluido na receita. Cada saída de fluido ocupa sua própria camada de saída, portanto verifique a receita desejada antes de construir em vez de copiar a altura de outra torre.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | HV; a receita do controlador exige circuitos de nível EV, então uma Cleanroom costuma ser necessária primeiro |
| Tamanho da estrutura | 3×3×3–12, oca acima da camada inferior e fechada no centro da camada superior |
| Energia | Energy Hatches padrão; múltiplas escotilhas são permitidas, mas Multi-Amp Energy Hatches e Laser Energy Hatches não são suportadas |
| Overclocking | Overclocking imperfeito padrão: cada overclock usa 4× a energia e reduz a duração pela metade |
| Bônus de processamento | Máximo de 1 paralelo, sem bônus adicionais de velocidade ou energia |
| Manutenção e poluição | Exige manutenção, não produz poluição e não precisa de Muffler Hatch |

## Fabricação e Construção

As receitas atuais para o controlador e para o Clean Stainless Steel Machine Casing são exibidas abaixo.

<RecipesFor id="gregtech:gt.blockmachines:1126" />

<RecipesFor id="gregtech:gt.blockcasings4:1" />

A Distillation Tower tem uma base fixa de 3×3 e altura variável. Coloque o controlador no centro da face frontal na camada inferior e posicione as interfaces de entrada nessa camada. A partir da segunda camada, toda camada deve conter pelo menos uma Output Hatch. Mantenha o centro de cada camada intermediária como ar e feche o centro da camada superior com um Clean Stainless Steel Machine Casing.

Para uma altura total de $$h$$, a estrutura deve manter pelo menos $$7h-5$$ Clean Stainless Steel Machine Casings reais. Escotilhas e barramentos não contam para esse mínimo.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:1126" showIcon="left" /> | 1, no centro da face frontal na camada inferior |
| <ItemLink id="gregtech:gt.blockcasings4:1" showIcon="left" /> | Pelo menos 16–79 |
| Input Hatch | Pelo menos 1, em qualquer posição de revestimento da camada inferior |
| Input Bus | Opcional, em qualquer posição de revestimento da camada inferior; instale um quando uma receita exigir entradas de itens |
| Output Bus | Opcional, em qualquer posição de revestimento da camada inferior; instale um quando uma receita produzir saídas de itens |
| Output Hatch | Pelo menos 1 em cada camada acima da inferior, para um mínimo total de 2–11 |
| Standard Energy Hatch | Pelo menos 1, em qualquer posição de revestimento adequada |
| Maintenance Hatch | 1, em qualquer posição de revestimento adequada |

A estrutura mínima de 3 camadas precisa de 2 camadas de saída e pelo menos 16 revestimentos. Uma receita comum com quatro saídas de fluido precisa de uma estrutura de 5 camadas, 4 camadas de saída e pelo menos 30 revestimentos. A estrutura máxima de 12 camadas pode lidar com 11 saídas de fluido e exige pelo menos 79 revestimentos.

Uma camada pode conter mais de uma Output Hatch, mas adicionar escotilhas não pode reduzir a contagem de revestimentos abaixo do mínimo. Usar uma Output Hatch por camada costuma ser a disposição mais fácil de rotear. Escotilhas adicionais em uma camada adicionam apenas buffer ou outra interface de saída para o mesmo fluido atribuído àquela camada; elas não permitem que a máquina processe outra saída.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar a estrutura e auxiliar na construção. Clique com o botão direito no ar para abrir as configurações de canal, defina o subcanal `height` de 3 a 12 para escolher a altura total projetada e, em seguida, use o projetor no controlador.

## Capacidades

Uma Distillery monobloco normalmente usa um Programmed Circuit para selecionar uma fração alvo, enquanto as outras frações não são produzidas ao mesmo tempo. A Distillation Tower executa suas próprias receitas de Distillation Tower e obtém todas as saídas de fluido do mesmo lote de entrada. Esse é o principal motivo pelo qual ela melhora a eficiência de materiais e simplifica linhas de processamento químico complexas.

Os usos comuns incluem:

- **Fracionamento de óleo**: Produz frações como Heavy Fuel, Light Fuel, Naphtha e Refinery Gas ao mesmo tempo, abastecendo linhas de produção de Diesel, Cetane-Boosted Diesel e craqueamento de óleo.
- **Química da madeira**: Processa Wood Tar, Wood Vinegar e Wood Gas em combustíveis e matérias-primas químicas como Benzene, Toluene, Phenol e Methanol.
- **Processamento de biomassa**: Recupera múltiplos subprodutos de fluidos como Fermented Biomass.
- **Separação química**: Processa ácidos diluídos, combustíveis craqueados e outros fluidos cujas receitas contêm múltiplas saídas úteis.

Siga a receita de Distillation Tower no NEI para ver entradas, saídas, Programmed Circuit, consumo de energia e duração exatos. Algumas receitas incluem entradas de itens ou subprodutos de itens, então apenas escotilhas de fluido nem sempre são suficientes.

## Altura da Torre e Saídas em Camadas

Primeiro conte o número de **saídas de fluido** $$n$$ na receita do NEI; saídas de itens não afetam a altura da torre. A altura total exigida é:

$$
h=\max(3,n+1)
$$

A altura mínima é sempre 3, então mesmo uma receita com apenas uma saída de fluido ainda exige duas camadas de saída. Uma estrutura pode ser mais alta do que a receita exige — nesse caso, as Output Hatches extras no topo permanecem sem uso —, mas não pode ser mais baixa do que o exigido.

Leia as saídas de fluido no NEI **da esquerda para a direita e, em seguida, de baixo para cima**. A primeira saída de fluido vai para a Output Hatch na segunda camada, a segunda vai para a terceira camada e assim por diante. Por exemplo, uma receita com quatro saídas de fluido usa as camadas de dois a cinco e, portanto, exige uma torre com pelo menos 5 camadas de altura.

> [!WARNING]
> As Output Hatches não são atribuídas automaticamente de acordo com o fluido existente nelas ou com filtros de canos conectados. Conectar a camada errada envia um produto para o tanque ou cano errado, o que pode misturar fluidos ou bloquear a linha de produção. Confira novamente cada camada no NEI sempre que a receita mudar.

## Energia e Vazão

HV é o nível em que o controlador fica disponível, mas a Distillation Tower não se limita à energia HV. Sua tensão disponível é determinada pelas Standard Energy Hatches instaladas. Substituí-las por escotilhas de nível mais alto permite que a máquina processe receitas de tensão mais alta e faça [overclock](../../tierskipping_overcloking_parallels/overclocking.md). Duas Standard Energy Hatches do mesmo nível também podem fornecer [tier skipping com duas escotilhas](../../tierskipping_overcloking_parallels/tierskipping.md) sob as regras normais de multibloco.

A Distillation Tower não suporta Multi-Amp Energy Hatches nem Laser Energy Hatches e não tem capacidade de paralelos. Cada overclock imperfeito padrão usa 4× a energia e reduz a duração pela metade. A máquina pode continuar fazendo overclock após atingir 1 tick, mas isso não a faz processar múltiplas cópias de uma receita de uma só vez.

Produzir todas as frações ao mesmo tempo é uma propriedade das receitas da Distillation Tower, e não um bônus de paralelo. Ao avaliar a vazão, use a quantidade de entrada, a duração e a energia mostradas na receita da Distillation Tower no NEI, em vez de extrapolar a partir de uma receita de saída única de uma Distillery monobloco.

> [!WARNING]
> Perder energia durante o processamento aborta a receita atual e destrói as entradas inseridas. Após atualizar Energy Hatches ou usar tier skipping com duas escotilhas, certifique-se de que os cabos, transformadores e geradores possam fornecer continuamente a energia exigida.

## Automação e Roteamento de Saída

Conecte cada camada de saída a um cano de fluido e tanque separados. A Distillation Tower só inicia sua próxima operação quando todos os produtos relevantes têm espaço de saída, então encher o buffer de um subproduto de baixa demanda pode parar a torre inteira.

| Método | Considerações |
| --- | --- |
| Standard Output Hatch | Conecte cada camada a um tanque separado; o tanque deve amortecer paradas temporárias adiante |
| ME Output Hatch | Cada camada de saída ainda precisa de sua própria escotilha; clique com o botão direito na escotilha com Wire Cutters para permitir que cabos ME conectem de qualquer lado |
| Void Overflow | Ative apenas quando o produto afetado puder ser descartado com segurança; o fluido que não puder entrar em um destino cheio adiante é destruído permanentemente |
| Revestimentos ou escotilhas compartilhados | O compartilhamento de paredes (wallsharing) economiza materiais, mas Output Hatches compartilhadas podem fazer duas torres bloquearem uma à outra, a menos que suas saídas nessa camada sejam compatíveis |

Se uma receita precisar de um Programmed Circuit ou de outra entrada de item, instale um Input Bus na camada inferior. Se ela produzir poeira ou outra saída de item, instale também um Output Bus. Após conectar a automação, processe um lote primeiro e verifique o produto real e o tanque de destino em cada camada antes de ativar a entrada contínua.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | Se a altura total é 3–12; se cada centro intermediário é ar; se o centro superior está fechado; se toda camada acima da inferior tem uma Output Hatch; se restam pelo menos $$7h-5$$ revestimentos reais |
| Espaço de saída insuficiente | Se a torre é alta o suficiente para cada saída de fluido; se a Output Hatch, o cano ou o tanque correspondente não está cheio; se há um Output Bus instalado quando a receita tem saída de item |
| Entradas e energia estão presentes, mas nenhuma receita está disponível | Se o fluido de entrada, o Programmed Circuit e outros itens correspondem ao NEI; se os itens estão em um Input Bus; se a Energy Hatch fornece tensão suficiente |
| Produtos entram no cano errado | Releia o NEI da esquerda para a direita e de baixo para cima e compare com as Output Hatches da segunda camada para cima |
| A torre ainda se forma na altura antiga após ser estendida | Se a tampa central antiga do topo foi removida; se toda nova camada tem uma Output Hatch; se foi executada uma verificação manual de estrutura após a construção |
| A máquina para imediatamente após iniciar | Verifique a energia disponível, perda de cabos, buffers de energia e status de manutenção antes de inserir mais materiais de teste |

Veja [Máquinas Multibloco](./multiblocks_index.md) para a operação geral de multiblocos. Em IV, o Dangote Distillus fica disponível; em LuV, a Mega Distillation Tower pode fornecer maior vazão.

## Referências

- [Wiki do GTNH: Distillation Tower](https://wiki.gtnewhorizons.com/wiki/Distillation_Tower)