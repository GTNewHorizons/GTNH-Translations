---
item_ids:
- gregtech:gt.blockmachines:1126
navigation:
  title: Torre de Destilação
  parent: ../multiblocks_index.md
  icon: gregtech:gt.blockmachines:1126
  position: 11
---

# Torre de Destilação

<GameScene interactive={true} wrap="square" align="right" width="320" height="300">
  <ImportStructureLib controller="gregtech:gt.blockmachines:1126" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:1126" showIcon="left" /> (Torre de Destilação, abreviada como DT e frequentemente chamada de "grande destilaria") é um multibloco de processamento de nível HV. Ela separa um fluido em todas as frações listadas em sua receita no NEI ao mesmo tempo. Como um aprimoramento direto da Destilaria de bloco único, é comumente usada para processar petróleo, Alcatrão de Madeira, biomassa e muitos fluidos químicos.

A altura necessária de uma Torre de Destilação depende do número de saídas de fluido na receita. Cada saída de fluido ocupa sua própria camada de saída, portanto verifique a receita desejada antes de construir, em vez de copiar a altura de outra torre.

| Propriedade | Detalhes |
| --- | --- |
| Nível de desbloqueio | HV; a receita do controlador exige circuitos de nível EV, então uma Sala Limpa geralmente é necessária primeiro |
| Tamanho da estrutura | 3×3×3–12, oca acima da camada inferior e fechada no centro da camada superior |
| Energia | Válvulas de Energia padrão; múltiplas válvulas são permitidas, mas Válvulas de Energia Multi-Ampère e Válvulas de Energia a Laser não são suportadas |
| Overclocking | Overclocking imperfeito padrão: cada overclock consome 4× a energia e reduz a duração pela metade |
| Bônus de processamento | Máximo de 1 paralelo, sem bônus adicionais de velocidade ou energia |
| Manutenção e poluição | Requer manutenção, não produz poluição e não precisa de Válvula Silenciadora |

## Fabricação e Construção

As receitas atuais para o controlador e o Revestimento de Máquina de Aço Inoxidável Limpo são mostradas abaixo.

<RecipesFor id="gregtech:gt.blockmachines:1126" />

<RecipesFor id="gregtech:gt.blockcasings4:1" />

A Torre de Destilação tem uma base fixa de 3×3 e altura variável. Coloque o controlador no centro da face frontal na camada inferior e posicione as interfaces de entrada nessa mesma camada. A partir da segunda camada, toda camada deve conter pelo menos uma Válvula de Saída. Mantenha o centro de cada camada intermediária como ar e feche o centro da camada superior com um Revestimento de Máquina de Aço Inoxidável Limpo.

Para uma altura total de $$h$$, a estrutura deve manter pelo menos $$7h-5$$ Revestimentos de Máquina de Aço Inoxidável Limpo reais. Válvulas e barramentos não contam para esse mínimo.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:1126" showIcon="left" /> | 1, no centro da face frontal na camada inferior |
| <ItemLink id="gregtech:gt.blockcasings4:1" showIcon="left" /> | Pelo menos 16–79 |
| Válvula de Entrada | Pelo menos 1, em qualquer posição de revestimento da camada inferior |
| Barramento de Entrada | Opcional, em qualquer posição de revestimento da camada inferior; instale um quando a receita exigir entradas de itens |
| Barramento de Saída | Opcional, em qualquer posição de revestimento da camada inferior; instale um quando a receita produzir saídas de itens |
| Válvula de Saída | Pelo menos 1 em cada camada acima da inferior, totalizando um mínimo de 2–11 |
| Válvula de Energia Padrão | Pelo menos 1, em qualquer posição de revestimento adequada |
| Válvula de Manutenção | 1, em qualquer posição de revestimento adequada |

A estrutura mínima de 3 camadas precisa de 2 camadas de saída e pelo menos 16 revestimentos. Uma receita comum com quatro saídas de fluido precisa de uma estrutura de 5 camadas, 4 camadas de saída e pelo menos 30 revestimentos. A estrutura máxima de 12 camadas suporta 11 saídas de fluido e precisa de pelo menos 79 revestimentos.

Uma camada pode conter mais de uma Válvula de Saída, mas adicionar válvulas não pode reduzir a contagem de revestimentos abaixo do mínimo. Usar uma Válvula de Saída por camada costuma ser o arranjo mais fácil de rotear. Válvulas adicionais em uma camada apenas adicionam armazenamento intermediário (buffer) ou outra interface de saída para o mesmo fluido atribuído àquela camada; elas não permitem que a máquina processe outra saída.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para pré-visualizar a estrutura e auxiliar na construção. Clique com o botão direito no ar para abrir as configurações de canal, defina o subcanal `height` de 3 a 12 para escolher a altura total projetada e, em seguida, use o projetor no controlador.

## Capacidades

Uma Destilaria de bloco único normalmente usa um Circuito Programado para selecionar uma fração alvo, enquanto as outras frações não são produzidas ao mesmo tempo. A Torre de Destilação executa suas próprias receitas de Torre de Destilação e obtém todas as saídas de fluido do mesmo lote de entrada. Esse é o principal motivo pelo qual ela melhora a eficiência de materiais e simplifica linhas complexas de processamento químico.

Usos comuns incluem:

- **Fracionamento de petróleo**: Produz frações como Combustível Pesado, Combustível Leve, Nafta e Gás de Refinaria ao mesmo tempo, abastecendo linhas de produção de Diesel, Diesel com Cetano Aprimorado e craqueamento de petróleo.
- **Química da madeira**: Processa Alcatrão de Madeira, Vinagre de Madeira e Gás de Madeira em combustíveis e matérias-primas químicas como Benzeno, Tolueno, Fenol e Metanol.
- **Processamento de biomassa**: Recupera múltiplos subprodutos de fluidos como Biomassa Fermentada.
- **Separação química**: Processa ácidos diluídos, combustíveis craqueados e outros fluidos cujas receitas contêm múltiplas saídas úteis.

Siga a receita de Torre de Destilação no NEI para ver as entradas exatas, saídas, Circuito Programado, consumo de energia e duração. Algumas receitas incluem entradas de itens ou subprodutos em item, portanto válvulas de fluido sozinhas nem sempre são suficientes.

## Altura da Torre e Saídas em Camadas

Primeiro, conte o número de **saídas de fluido** $$n$$ na receita do NEI; saídas de itens não afetam a altura da torre. A altura total necessária é:

$$
h=\max(3,n+1)
$$

A altura mínima é sempre 3, então mesmo uma receita com apenas uma saída de fluido ainda exige duas camadas de saída. Uma estrutura pode ser mais alta do que a receita exige — caso em que as Válvulas de Saída extras no topo permanecem sem uso —, mas não pode ser mais baixa do que o necessário.

Leia as saídas de fluido no NEI **da esquerda para a direita e de baixo para cima**. A primeira saída de fluido vai para a Válvula de Saída na segunda camada, a segunda vai para a terceira camada, e assim por diante. Por exemplo, uma receita com quatro saídas de fluido usa as camadas de dois a cinco e, portanto, exige uma torre com pelo menos 5 camadas de altura.

> [!WARNING]
> As Válvulas de Saída não são atribuídas automaticamente de acordo com o fluido já existente nelas ou com filtros de tubos conectados. Conectar a camada errada envia um produto para o tanque ou tubo errado, o que pode misturar fluidos ou travar a linha de produção. Verifique novamente cada camada no NEI sempre que a receita mudar.

## Energia e Vazão

HV é o nível em que o controlador se torna disponível, mas a Torre de Destilação não é limitada à energia HV. Sua voltagem disponível é determinada pelas Válvulas de Energia padrão instaladas. Substituí-las por válvulas de nível superior permite que a máquina processe receitas de voltagem mais alta e faça [overclock](../../tierskipping_overcloking_parallels/overclocking.md). Duas Válvulas de Energia padrão do mesmo nível também podem fornecer [salto de nível com válvula dupla](../../tierskipping_overcloking_parallels/tierskipping.md) sob as regras normais de multiblocos.

A Torre de Destilação não suporta Válvulas de Energia Multi-Ampère nem Válvulas de Energia a Laser e não possui capacidade de paralelos. Cada overclock imperfeito padrão usa 4× a energia e reduz a duração pela metade. A máquina pode continuar fazendo overclock após atingir 1 tick, mas isso não a faz processar múltiplas cópias de uma receita ao mesmo tempo.

Produzir todas as frações simultaneamente é uma propriedade das receitas da Torre de Destilação, não um bônus de paralelo. Ao avaliar a vazão, use a quantidade de entrada, duração e energia mostradas na receita de Torre de Destilação no NEI, em vez de extrapolar a partir de uma receita de saída única de uma Destilaria de bloco único.

> [!WARNING]
> Perder energia durante o processamento interrompe a receita atual e destrói as entradas inseridas. Após aprimorar as Válvulas de Energia ou usar salto de nível com válvula dupla, certifique-se de que os cabos, transformadores e geradores consigam fornecer continuamente a energia necessária.

## Automação e Roteamento de Saída

Conecte cada camada de saída a um tubo de fluido e tanque separados. A Torre de Destilação só inicia sua próxima operação quando todos os produtos relevantes têm espaço de saída, portanto encher o buffer de um subproduto de baixa demanda pode parar a torre inteira.

| Método | Considerações |
| --- | --- |
| Válvula de Saída Padrão | Conecte cada camada a um tanque separado; o tanque deve absorver paradas temporárias no restante da linha |
| Válvula de Saída ME | Cada camada de saída ainda precisa de sua própria válvula; clique com o botão direito na válvula com um Alicate de Corte para permitir que cabos ME se conectem por qualquer lado |
| Descarte de Excesso (Void Overflow) | Ative apenas quando o produto afetado puder ser descartado com segurança; o fluido que não puder entrar em um destino cheio é destruído permanentemente |
| Revestimentos ou válvulas compartilhadas | O compartilhamento de paredes (wallsharing) economiza materiais, mas Válvulas de Saída compartilhadas podem fazer duas torres se bloquearem, a menos que suas saídas naquela camada sejam compatíveis |

Se uma receita precisar de um Circuito Programado ou outra entrada de item, instale um Barramento de Entrada na camada inferior. Se ela produzir pó ou outra saída de item, instale também um Barramento de Saída. Após conectar a automação, processe um lote primeiro e verifique o produto real e o tanque de destino em cada camada antes de ativar a entrada contínua.

## Solução de Problemas

| Sintoma | O que verificar |
| --- | --- |
| Estrutura incompleta | A altura total está entre 3 e 12; o centro de cada camada intermediária é ar; o centro superior está fechado; toda camada acima da inferior tem uma Válvula de Saída; restam pelo menos $$7h-5$$ revestimentos reais |
| Espaço de saída insuficiente | A torre é alta o suficiente para todas as saídas de fluido; a Válvula de Saída, o tubo ou o tanque relevante não está cheio; há um Barramento de Saída instalado quando a receita tem saída de item |
| Entradas e energia estão presentes, mas nenhuma receita está disponível | O fluido de entrada, o Circuito Programado e outros itens correspondem ao NEI; os itens estão em um Barramento de Entrada; a Válvula de Energia fornece voltagem suficiente |
| Produtos entram no tubo errado | Releia o NEI da esquerda para a direita e de baixo para cima e compare com as Válvulas de Saída da segunda camada para cima |
| A torre ainda se forma na altura antiga após ser estendida | A tampa central superior antiga foi removida; toda nova camada tem uma Válvula de Saída; uma verificação manual de estrutura foi executada após a construção |
| A máquina para imediatamente após iniciar | Verifique a energia disponível, a perda de cabo, os buffers de energia e o status de manutenção antes de inserir mais materiais de teste |

Consulte [Máquinas Multibloco](../multiblocks_index.md) para a operação geral de multiblocos. Em IV, o Dangote Distillus se torna disponível; em LuV, a Mega Torre de Destilação pode fornecer maior vazão.

## Referências

- [GTNH Wiki: Distillation Tower](https://wiki.gtnewhorizons.com/wiki/Distillation_Tower)