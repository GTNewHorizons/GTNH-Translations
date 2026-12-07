---
navigation:
  title: "Energia"
  icon: gregtech:gt.metaitem.01:32518
  parent: /index.md
  position: 8
---

# Energia

O sistema de energia do GregTech usa EU (Unidades de Energia). Seu núcleo é a [rede elétrica local](enet.md) (GT-Enet), em torno da qual são construídos a geração, o transporte, o armazenamento, o consumo e a conversão de energia.

- Para métodos de geração de energia, veja a visão geral de geração.
- Para dicas de layout de rede e transporte, veja armazenamento e transporte de energia.
- Para pular níveis de máquina, overclock e paralelos, veja **[Pular Níveis, Overclock e Paralelos](../tierskipping-overcloking-parallels/T-O-P-index.md)**.

# Tensão e Corrente

EU é transmitido como pacotes de energia. O número de pacotes de energia é sempre um número inteiro.

## Tensão

A tensão descreve quanto EU cada pacote carrega, medida em volts (V). $$1\text{ V} = 1\text{ EU}/\text{pacote}$$.

A tensão descreve o tamanho de um único pacote de energia e determina a progressão de geradores e máquinas (veja [níveis de tensão](voltage-tiers.md)).

## Corrente

A corrente descreve quantos pacotes de energia são transferidos por unidade de tempo, medida em ampères (A). $$1\text{ A} = 1\text{ pacote}/\text{tick}$$.

Como o número de pacotes de energia transferidos em um único tick é sempre um número inteiro, a corrente instantânea também é sempre um número inteiro. A corrente média é a média da corrente instantânea, portanto, geralmente é fracionária.

## Potência

A potência é o produto da tensão pela corrente: $$P = UI$$. Ela descreve quanta energia é produzida, transmitida ou consumida por unidade de tempo, medida em EU/t. $$1\text{ EU/t} = 1\text{ V} \times 1\text{ A}$$.

Energia é a potência multiplicada pelo tempo (ticks), medida em EU.

O sistema de energia do GT é próximo ao comportamento elétrico do mundo real. Quando você considera a [perda de cabo](cable-loss.md) e a [resistência interna de transmissão](output-loss.md), a conservação de energia ainda se mantém.