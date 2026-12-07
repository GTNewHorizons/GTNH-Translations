---
item_ids:
- gregtech:gt.blockmachines:13532
bindings:
- {type: "betterquesting", id: "ZIotzqvnRiKu1_1Hb9i1dg=="}
navigation:
  title: Advanced Assembly Line
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:13532
  position: -5001
---

# Advanced Assembly Line

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:13532" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" /> (AAL) é um multibloco de Nível IV para executar receitas da [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md) em paralelo aproveitando o pipelining de itens; os ingredientes são consumidos fatia por fatia em vez de todos de uma vez, de forma bem semelhante a uma Linha de Montagem real. Isso significa que o número máximo de paralelos corresponde ao número de ingredientes sólidos em uma receita.

A AAL suporta escotilhas de energia multi-amp e a laser para overclocks pesados e operação massiva em paralelo, mas **NÃO PODE** pular níveis (tier skip) e é mais difícil de automatizar em comparação à [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md) comum, o que torna a AAL especializada na produção em massa do fim do jogo (late-game), como materiais de portal estelar (stargate), em vez da progressão inicial.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | IV |
| Tamanho da Estrutura (CxLxA) | 3x5-16x4 |
| Energia | Qualquer Escotilha permitida, inclui Escotilhas Multi-Amp e a Laser |
| Overclocks | Único |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção

### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:13532" handlerId="gt.recipe.fakeAssemblylineProcess" />

<RecipesFor id="gregtech:gt.blockcasings3:10" />

<RecipesFor id="gregtech:gt.blockcasings2" handlerBlacklist="codechicken.nei.recipe.ShapelessRecipeHandler" />

<RecipesFor id="gregtech:gt.blockcasings2:5" />

<RecipesFor id="gregtech:gt.blockcasings2:9" />

### Estrutura
A única diferença estrutural entre a AAL e a [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md) é o controlador.

A AAL pode ser girada ou espelhada.

O vidro pode ser de qualquer nível e não afeta o funcionamento da máquina.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro e o subcanal "length" para especificar o número de fatias $$(\text{Fatias} = \text{Comprimento} + 4)$$

#### Estrutura Base (Requisitos mínimos)
| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" /> | Primeira fatia, 3ª camada |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 10, Ambos os lados da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 8, Ambos os lados da 3ª camada |
| <ItemLink id="gregtech:gt.blockcasings2" showIcon="left" /> | 0-12, Ambos os lados da 1ª camada e centro da 4ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:5" showIcon="left" /> | 5, Centro da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:9" showIcon="left" /> | 5, Centro da 3ª camada |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Pode usar Comum, Multi-Amp, Laser</Tooltip> | 1+, Qualquer revestimento da 4ª camada |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Escotilha de Manutenção | 1+, Qualquer revestimento lateral da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:145" noTooltip />Escotilha de Acesso a Dados | 1, Qualquer um dos lados da 3ª camada, mas <Color id="red">**NÃO**</Color> na primeira fatia |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 5, Centro da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilha de Entrada | 0+, Qualquer revestimento lateral da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída | 1, Qualquer 1ª camada na última fatia |

#### Cada Fatia Adicional

<GameScene interactive={true} wrap="square" align="right" width="170" height="130">
  <Block id="gregtech:gt.blockmachines:71" />
  <Block id="gregtech:gt.blockcasings2" x="-1"/>
  <Block id="gregtech:gt.blockcasings2" x="1"/>
  <Block id="gregtech:gt.blockcasings2:5" y="1" />
  <Block id="gregtech:gt.blockglass1:10" y="1" x="-1" />
  <Block id="gregtech:gt.blockglass1:10" y="1" x="1" />
  <Block id="gregtech:gt.blockcasings2:9" y="2" />
  <Block id="gregtech:gt.blockcasings3:10" y="2" x="-1" />
  <Block id="gregtech:gt.blockcasings3:10" y="2" x="1" />
  <Block id="gregtech:gt.blockcasings2" y="3"/>
</GameScene>

Cada fatia adicional (1 de comprimento) requer estes blocos:

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer vidro escalonado | 2, Ambos os lados da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 2, Ambos os lados da 3ª camada |
| <ItemLink id="gregtech:gt.blockcasings2" showIcon="left" /> | 0-3, Ambos os lados da 1ª camada e centro da 4ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:5" showIcon="left" /> | 1, Centro da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:9" showIcon="left" /> | 1, Centro da 3ª camada |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 1, Centro da 1ª camada |

Em qualquer fatia, <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilhas de Energia">Podem usar Comum, Multi-Amp, Laser</Tooltip> podem substituir o revestimento da 4ª camada e <ItemLink id="gregtech:gt.blockcasings2" showIcon="left" /> na 1ª camada pode ser substituído por <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilhas de Entrada.

Observe que o <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída deve ser movido para a última fatia ao estender as fatias da AAL.

### Compartilhamento de Paredes (Wallsharing)

AALs podem compartilhar paredes em cada um de seus lados para economizar revestimentos, vidro e barramentos/escotilhas. Isso inclui quaisquer escotilhas de entrada, escotilhas de manutenção, escotilhas de acesso a dados e barramentos de saída. Compartilhar uma escotilha de acesso a dados é particularmente valioso para economizar TPS e reduzir a quantidade de multiblocos [<ItemLink id="gregtech:gt.blockmachines:15313" showIcon="left" />](./data_bank.md) necessários para operar.

## Uso

<GameScene wrap="square" align="right" width="300" height="300">
  <ImportStructure src="/assets/structures/aal_operation_ponder.snbt" />
  <ImportPonder src="/assets/ponders/multiblocks/aal/aal_operation_ponder.json" />
</GameScene>

A AAL começa a processar assim que o conteúdo dos barramentos/escotilhas corresponder a um bastão de dados armazenado, de forma bem semelhante à [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md) comum. Toda receita deve passar por N fatias na máquina, onde N é o número de ingredientes sólidos. Cada fatia leva $$\text{T} = (\text{duração base} / \text{N})$$ segundos para processar o ÚNICO tipo de item no seu barramento de entrada antes de prosseguir para a próxima fatia para o próximo item. Isso se repete até que todos os ingredientes sejam consumidos e o produto final seja enviado ao barramento de saída para coleta. Todos os fluidos são consumidos logo no início do processamento.

A AAL suporta processamento paralelo ao permitir que a próxima receita comece assim que a primeira fatia terminar com a primeira receita. Isso cria um padrão escalonado que permite que cada fatia trabalhe simultaneamente, se houver recursos suficientes disponíveis.

Se a próxima fatia estiver sem o item exigido no barramento de entrada, a fatia atual entra no estado **STUCK** (travado), o que paralisa a máquina inteira até que o item faltante seja encontrado/devolvido. A luz de status na face do controlador fica laranja para indicar que a máquina está em STUCK. Use o WAILA para localizar exatamente onde o problema ocorreu.

A cena à direita mostra como a AAL processa a mesma receita simultaneamente fatia por fatia, por que a AAL trava (gets stuck) e como resolver isso.

### Overclocks a Laser

O consumo de energia da AAL é o número de fatias ativas vezes o EU/t base, semelhante aos paralelos. A AAL então executa até N overclocks imperfeitos, onde N é a diferença entre o nível de tensão da escotilha de energia de menor nível e o nível de tensão da receita.

Overclocks adicionais são todos overclocks a laser, que consomem mais energia e escalam ainda pior do que um overclock imperfeito. O primeiro é 2x de velocidade por 4,3x de energia e cada um adicional aumenta o multiplicador de energia em 0,3, escalando indefinidamente.

- Overclocks Imperfeitos - 2x de velocidade por 4,0x de energia (2/4.0).
- 1º Overclock a Laser - 2x de velocidade por 4,3x de energia (2/4.3).
- 2º Overclock a Laser - 2x de velocidade por 4,6x de energia (2/4.6).
- 3º Overclock a Laser - 2x de velocidade por 4,9x de energia (2/4.9).

O custo aumentado de energia dos overclocks a laser significa que aprimorar a(s) escotilha(s) de energia nem sempre vai fazer overclock na máquina. Tudo depende do EU/t base da receita e do número máximo de paralelos.

Considere a receita do gerador de campo UIV como exemplo. Pode haver até 14 fatias ativas simultaneamente e cada uma consome 15/16A de energia UEV, totalizando 13,1A. Isso significa que uma escotilha de energia UEV de 16A é suficiente para cobrir o custo base da receita, mas não concede nenhum overclock a laser. Atualizar para uma escotilha de energia de 64A concede um overclock a laser porque isso é maior do que 13,1 x 4,3 = 56,4A, mas atualizar para uma escotilha de energia de 256A NÃO concede um segundo overclock a laser porque isso é menor do que 56,4 x 4,6 = 259A. A tabela a seguir lista a amperagem necessária para um determinado número de overclocks a laser em receitas no mesmo nível (ou seja, receitas UEV com uma escotilha de energia a laser UEV) que consomem 15/16A de energia.


| Fatias | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | 64 | 256 | 1,024 | 4,096 | 16,384 | 65,536 | 1,048,576 | 4,194,304 | 
| 5 | 64 | 256 | 1,024 | 4,096 | 16,384 | 262,144 | 1,048,576 | 4,194,304 | 
| 6 | 64 | 256 | 1,024 | 4,096 | 16,384 | 262,144 | 1,048,576 | 4,194,304 | 
| 7 | 64 | 256 | 1,024 | 4,096 | 65,536 | 262,144 | 1,048,576 | 4,194,304 | 
| 8 | 64 | 256 | 1,024 | 4,096 | 65,536 | 262,144 | 1,048,576 | 16,777,216 | 
| 9 | 64 | 256 | 1,024 | 16,384 | 65,536 | 262,144 | 1,048,576 | 16,777,216 | 
| 10 | 64 | 256 | 1,024 | 16,384 | 65,536 | 262,144 | 1,048,576 | 16,777,216 | 
| 11 | 64 | 256 | 1,024 | 16,384 | 65,536 | 262,144 | 1,048,576 | 16,777,216 | 
| 12 | 64 | 256 | 4,096 | 16,384 | 65,536 | 262,144 | 1,048,576 | 16,777,216 | 
| 13 | 64 | 256 | 4,096 | 16,384 | 65,536 | 262,144 | 1,048,576 | 16,777,216 | 
| 14 | 64 | 1,024 | 4,096 | 16,384 | 65,536 | 262,144 | 1,048,576 | 16,777,216 | 
| 15 | 64 | 1,024 | 4,096 | 16,384 | 65,536 | 262,144 | 1,048,576 | 16,777,216 | 
| 16 | 256 | 1,024 | 4,096 | 16,384 | 65,536 | 262,144 | 1,048,576 | 16,777,216 |


## Referências

- [Wiki do GTNH: Advanced Assembly Line](https://wiki.gtnewhorizons.com/wiki/Advanced_Assembly_Line)