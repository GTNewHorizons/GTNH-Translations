---
item_ids:
- gregtech:gt.blockmachines:15551
navigation:
  title: Banho Químico Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15551
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Banho Químico Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15551"/>
</GameScene>
O <Color id="GREEN">Banho Químico Industrial (BQI)</Color> é um multibloco de nível EV para o banho químico de vários materiais. O <Color id="GREEN">BQI</Color> é uma melhoria direta em relação ao banho químico de bloco único porque funciona a <Color id="RED">500%</Color> de velocidade e oferece <Color id="BLUE">4</Color> paralelos por nível de tensão. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - Separação: A Usina de Lavagem de Minérios foi separada em estruturas individuais (como esta!)

## Construção
O <Color id="GREEN">BQI</Color> não possui componentes por nível. Barramentos/escotilhas podem substituir qualquer carcaça de usina de lavagem em qualquer lugar da estrutura. <Color id="GREEN">Escotilhas de Energia Multi-Amp e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclock. A água é um custo único para preparar a máquina e é inserida na estrutura através de uma escotilha de reservatório ou escotilha de entrada. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15551"/><ItemImage id="gregtech:gt.blockmachines:15551"/>
- 30-38 <ItemLink id="miscutils:gtplusplus.blockcasings.2:4"/><ItemImage id="miscutils:gtplusplus.blockcasings.2:4"/>
- 20 <ItemLink id="miscutils:blockFrameGtWatertightSteel"/><ItemImage id="miscutils:blockFrameGtWatertightSteel"/>
- 4 <ItemLink id="gregtech:gt.blockcasings8"/><ItemImage id="gregtech:gt.blockcasings8"/>
- 2 <ItemLink id="gregtech:gt.blockmetal8:6"/><ItemImage id="gregtech:gt.blockmetal8:6"/>
- 2 <ItemLink id="gregtech:gt.blockmetal2:7"/><ItemImage id="gregtech:gt.blockmetal2:7"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
Os <Color id="GREEN">BQIs</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Isso inclui a escotilha de reservatório para o fornecimento de água. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">BQI</Color> é uma melhoria direta em relação ao banho químico de bloco único porque funciona a 500% de velocidade e oferece 4 paralelos por nível de tensão, conforme visto na tabela a seguir. 


| LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
| 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 |