---
item_ids:
- gregtech:gt.blockmachines:15566
navigation:
  title: Máquina de Mistura Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15566
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Máquina de Mistura Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15566"/>
</GameScene>
A <Color id="GREEN">Máquina de Mistura Industrial</Color> é um multibloco de nível IV para misturar ligas e outras misturas de pós. A <Color id="GREEN">IMM</Color> é uma melhoria direta do misturador de bloco único e do Misturador a Vapor porque opera a até <Color id="RED">900%</Color> de velocidade e oferece <Color id="BLUE">8</Color> paralelos por nível de voltagem. Vidro UIV+ também permite que a <Color id="GREEN">IMM</Color> tenha uma escotilha de energia multi-ampere em vez de escotilhas de energia comuns. A separação de entradas deve ser ativada na <Color id="GREEN">IMM</Color> para usar diferentes circuitos programados dentro da mesma máquina. 

<br clear="all"/>

> [!NOTE]
> As alterações em relação ao Misturador Industrial anterior são as seguintes (além da nova estrutura):
> - Tubos de Item por Nível: 200-900% de velocidade dependendo do nível da carcaça de tubo de item!
> - Novas Carcaças: Fica mais legal!
> - Escotilhas Multi-Ampere: Agora desbloqueadas a partir do vidro de infinito em diante!

## Construção
A <Color id="GREEN">IMM</Color> possui um componente dividido por nível. As carcaças de tubo de item determinam o bônus de velocidade da máquina. O vidro pode ser de qualquer nível e não tem efeito na operação da máquina, mas vidro UIV+ permite que a IMM tenha uma escotilha de energia multi-ampere em vez de escotilhas de energia comuns. Barramentos/escotilhas podem substituir qualquer carcaça de misturador em qualquer lugar da estrutura. Escotilhas de energia a laser não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /> <ItemImage id="structurelib:item.structurelib.constructableTrigger" /> para visualizar/construir a estrutura com os subcanais "item_pipe" e "glass" para especificar o nível desses componentes. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15566" /> <ItemImage id="gregtech:gt.blockmachines:15566" />
- 5-45 <ItemLink id="gregtech:gt.blockcasings12:13" /> <ItemImage id="gregtech:gt.blockcasings12:13" />
- 30 Vidro por Nível (qualquer)
- 24 <ItemLink id="gregtech:gt.sheetmetal:316" /> <ItemImage id="gregtech:gt.sheetmetal:316" />
- 10 Carcaça de Tubo de Item <ItemImage id="gregtech:gt.blockcasings11" />
- 5 <ItemLink id="gregtech:gt.blockcasings4:11" /> <ItemImage id="gregtech:gt.blockcasings4:11" />
- 1+ Escotilha de Energia (qualquer carcaça de misturador) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça de misturador) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça de misturador) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça de misturador) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça de misturador) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça de misturador) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça de misturador) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">IMMs</Color> podem compartilhar cada um de seus lados para economizar carcaças, chapas metálicas e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas, a menos que esteja usando uma escotilha de energia multi-ampere. 

## Uso
A <Color id="GREEN">IMM</Color> é uma melhoria direta do misturador de bloco único e do Misturador a Vapor porque opera a até 900% de velocidade e oferece 8 paralelos por nível de voltagem, conforme visto nas tabelas a seguir. Vidro UIV+ também permite que a <Color id="GREEN">IMM</Color> tenha uma escotilha de energia multi-ampere em vez de escotilhas de energia comuns. 

### Paralelos:

| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 | 104 | 112 | 120 |

### Velocidade:
| Nível | Carcaça de Tubo de Item | Velocidade |
| --------------- | --------------- | --------------- |
| 1 | Estanho | 200% |
| 2 | Latão | 300% |
| 3 | Electro | 400% |
| 4 | Platina | 500% |
| 5 | Ósmio | 600% |
| 6 | Quântio | 700% |
| 7 | Electro Fundido | 800% |
| 8 | Plutônio Negro | 900% |