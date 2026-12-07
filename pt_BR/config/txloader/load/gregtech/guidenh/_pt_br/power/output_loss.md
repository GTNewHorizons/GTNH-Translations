---
navigation:
  title: "Resistência Interna de Transmissão"
  icon: gregtech:gt.blockmachines:21
  parent: power_index.md
  position: -6
---

# Resistência Interna de Transmissão

Todos os [blocos transmissores](enet.md) — incluindo geradores, [battery buffers](distribution.md#battery-buffers), [transformadores](distribution.md#transformers) e blocos semelhantes — têm **perda por resistência interna** ao emitir EU. Essa perda é deduzida diretamente do buffer interno de EU e não afeta a tensão nem a corrente de saída.

> [!IMPORTANT]
> A perda por resistência interna não é a mesma coisa que a eficiência de combustível de um gerador. Ela é uma perda multiplicativa separada, somada à eficiência de combustível.

# Mecanismo

Qualquer bloco transmissor sempre consome $$8 \times 4^{\text{índice de nível}} \text{ V} + 2^{\text{índice de nível} - 1} \text{ EU}$$ de seu buffer interno de EU para produzir um pacote de energia de tensão padrão contendo $$8 \times 4^{\text{índice de nível}} \text{ EU}$$.

Isso significa que qualquer bloco transmitindo na tensão padrão LV tem uma eficiência real de apenas $$\frac{32}{33}$$, de forma multiplicativa. Para cada nível de tensão acima disso, a perda absoluta de eficiência cai pela metade.

| Tensão de Saída | Pacote de Saída | Custo do Buffer Interno | Energia Perdida | Eficiência Real |
|-----------------|-----------------|-------------------------|-----------------|-----------------|
| LV (32 V) | 32 EU | 33 EU | 1 EU | 96,97% |
| MV (128 V) | 128 EU | 130 EU | 2 EU | 98,48% |
| HV (512 V) | 512 EU | 516 EU | 4 EU | 99,24% |
| EV (2.048 V) | 2.048 EU | 2.056 EU | 8 EU | 99,62% |
| IV (8.192 V) | 8.192 EU | 8.208 EU | 16 EU | 99,81% |

Como a perda é pequena e não altera a tensão de saída, você geralmente não precisa se preocupar com ela em altas tensões.

Exemplo: quando uma Basic Steam Turbine gera 32 EU/t, sua perda por resistência interna é de 1 EU/t, então seu custo real de vapor deve ser calculado com base em 33 EU/t. Quando uma Advanced Steam Turbine gera 32 EU/t, a perda por resistência interna é de 0,5 EU/t, portanto ela é mais eficiente.