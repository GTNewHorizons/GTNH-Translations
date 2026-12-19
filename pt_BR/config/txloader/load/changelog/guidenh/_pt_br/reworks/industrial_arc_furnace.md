---
item_ids:
- gregtech:gt.blockmachines:15548
navigation:
  title: Forno a Arco Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15548
categories:
- Reformulações de Estruturas
author: Skorched
date: 2026-05-31
---

# Forno a Arco Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15548"/>
</GameScene>
O <Color id="GREEN">Forno a Arco Industrial (IAF)</Color> é um multibloco de nível IV para aquecimento extremo e desmontagem de materiais com um arco elétrico. O <Color id="GREEN">IAF</Color> é uma melhoria direta do forno a arco de bloco único, pois pode operar em vários modos para diferentes finalidades e oferece até <Color id="RED">10x</Color> mais velocidade, overclocks duplamente perfeitos (8/4) e <Color id="BLUE">1024</Color> paralelos. <Color id="GREEN">Escotilhas de energia a laser</Color> não são suportadas, mas é possível usar várias <Color id="GREEN">escotilhas de energia multi-amp ou comuns</Color> para overclocking. O <Color id="GREEN">IAF</Color> também pode usar plasma na maioria das receitas, algo que não está mais disponível nos fornos a arco de bloco único.
<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Modos Diferentes: "Normal", modo EBF (receitas de EBF com 16x mais consumo de energia), modo Minério (processamento de minérios brutos que podem ser fundidos em fornalha, gerando metal fundido)
> - Nova Mecânica de Eletrodos: o IAF agora utiliza um item de Eletrodo que determina os atributos da máquina. Veja mais detalhes abaixo, pois as mudanças são abrangentes

## Construção
O <Color id="GREEN">IAF</Color> não possui componentes com níveis (tiers). Escotilhas de energia Multi-Amp são suportadas para overclocking pesado. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura.

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15548"/><ItemImage id="gregtech:gt.blockmachines:15548"/>
- 175 <ItemLink id="gregtech:gt.blockframes:305"/><ItemImage id="gregtech:gt.blockframes:305"/>
- 10-173 <ItemLink id="gregtech:gt.blockcasings2"/><ItemImage id="gregtech:gt.blockcasings2"/>
- 101 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 72 <ItemLink id="bartworks:bw.werkstoffblockscasing.01:32090"/><ItemImage id="bartworks:bw.werkstoffblockscasing.01:32090"/>
- 30 Bobina de Aquecimento (qualquer) <ItemImage id="gregtech:gt.blockcasings5:13"/>
- 17 <ItemLink id="miscutils:miscutils.blockcasings:14"/><ItemImage id="miscutils:miscutils.blockcasings:14"/>
- 15 <ItemLink id="gregtech:gt.blockcasings13:4"/><ItemImage id="gregtech:gt.blockcasings13:4"/>
- 12 <ItemLink id="gregtech:gt.blockcasings13:2"/><ItemImage id="gregtech:gt.blockcasings13:2"/>
- 12 <ItemLink id="miscutils:miscutils.blockcasings:3"/><ItemImage id="miscutils:miscutils.blockcasings:3"/>
- 1+ Escotilha de Energia (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:91" />
- 1 Escotilha de Eletrodo (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:14203" />
- 0+ Barramento de Entrada (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:60" />
- 0+ Escotilha Detectora de Eletrodo (qualquer revestimento) <ItemImage id="gregtech:gt.blockmachines:14204" />


### Compartilhamento de Paredes (Wallsharing)
Os <Color id="GREEN">IAFs</Color> podem compartilhar cada um de seus lados para economizar revestimentos e barramentos/escotilhas. Deve-se ter cuidado ao compartilhar escotilhas de energia, pois eletrodos diferentes podem ter requisitos diferentes de amperagem.

## Uso
O <Color id="GREEN">IAF</Color> possui 3 modos de operação, conforme descrito abaixo. Independentemente do modo selecionado, haverá um <Color id="BLUE">Tempo de Inicialização</Color> (6 segundos para o modo normal, 10 para o modo minério) e uma fase de desligamento após o término do trabalho do arco. A velocidade, os paralelos, os overclocks e o consumo de energia são determinados pelo eletrodo obrigatório colocado na escotilha de eletrodo. Alguns dos eletrodos disponíveis possuem bônus especiais, portanto, certifique-se de verificar a descrição no NEI para ajudar na escolha!

Na inicialização, o forno a arco precisa acender o arco antes de processar e, após a conclusão das receitas, ocorre uma fase de desligamento de 6 segundos.

### Modo Normal:
O <Color id="GREEN">IAF</Color> processa receitas padrão de forno a arco neste modo, incluindo receitas de reciclagem. A maioria das receitas normais também pode opcionalmente usar plasma, algo que não é mais possível no forno a arco de bloco único.

### Modo Alto-Forno:
O <Color id="GREEN">IAF</Color> agora pode processar todas as receitas de EBF, mas com um custo de energia 16x maior. Isso pode ajudar a aliviar parte da carga dos seus EBFs caso você tenha energia de sobra.

### Modo Minério:
O <Color id="GREEN">IAF</Color> pode usar este modo para processar minérios e minérios brutos diretamente em metal fundido. Isso só funcionará se os minérios de entrada puderem ser fundidos diretamente em uma fornalha (sem exigir uma linha de processamento ou EBF, por exemplo).

Neste modo, o tempo de inicialização é de 10 segundos. Ele consumirá todos os minérios e minérios brutos de todos os barramentos de entrada. Se a quantidade de minérios na fila exceder a capacidade, a fase de inicialização terminará imediatamente. Se nenhum minério entrar por 5 ticks, a inicialização também terminará imediatamente.

## Manutenção de Eletrodos
Toda vez que um processo ocorre, o eletrodo na escotilha de eletrodo sofre dano. Os eletrodos são inseridos na escotilha de eletrodo, e retirar ou trocar o eletrodo causará falha de energia na máquina. Isso também inclui trocas em 0 ticks, portanto a máquina deve estar desligada para trocar os eletrodos.

- Com menos de 30% de durabilidade, haverá 5% de chance de um surto aleatório no arco (reiniciando o arco novamente)
- Com menos de 10% de durabilidade, haverá 2% de chance de destruir itens no arco

Por isso, é essencial automatizar a troca de eletrodos com base no dano sofrido. Essa automação pode ser feita com o auxílio da Escotilha Detectora de Eletrodo, que detecta a durabilidade e emite um sinal de redstone em um limite configurável na sua interface.

O <Color id="GREEN">IAF</Color> __NÃO PODE__ pular níveis (tierskip). Na inicialização, a máquina consumirá $$\text{MaxParallels} \times \text{AmpsPerParallel} \times (1+\text{SurgePenalty})$$ amperes, o que pode ser bem alto dependendo do eletrodo!