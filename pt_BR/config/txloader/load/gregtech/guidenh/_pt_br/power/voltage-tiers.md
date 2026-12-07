---
navigation:
  title: "Níveis de Tensão"
  icon: gregtech:gt.metaitem.01:32598
  parent: power-index.md
  position: -1
---

# Níveis de Tensão

O GTNH divide a progressão em uma série de níveis de tensão. Avançar seu nível de tensão é uma das principais maneiras pelas quais o pacote mede o progresso tecnológico.

A tabela abaixo mostra a faixa de tensão de cada nível. A **tensão padrão** é o limite superior de cada nível. Na maioria dos casos, cada nível acima multiplica a tensão padrão por 4. A tensão padrão de um nível é geralmente $$2 \times 4^n \text{ V}$$, onde $$n$$ é o **índice de nível**: ULV é 0, LV é 1, e assim por diante.

| Índice de Nível | Abrev. | Nome Completo | Faixa de Tensão (V) | Tensão Padrão (V) |
|-----------------|--------|---------------|---------------------|-------------------|
| 0 | ULV | Tensão Ultrabaixa | 1-8 | 8 |
| 1 | LV | Baixa Tensão | 9-32 | 32 |
| 2 | MV | Média Tensão | 33-128 | 128 |
| 3 | HV | Alta Tensão | 129-512 | 512 |
| 4 | EV | Tensão Extrema | 513-2.048 | 2.048 |
| 5 | IV | Tensão Insana | 2.049-8.192 | 8.192 |
| 6 | LuV | Tensão Absurda | 8.193-32.768 | 32.768 |
| 7 | ZPM | Tensão de Módulo de Ponto Zero | 32.769-131.072 | 131.072 |
| 8 | UV | Tensão Suprema | 131.073-524.288 | 524.288 |
| 9 | UHV | Tensão Altamente Suprema | 524.289-2.097.152 | 2.097.152 |
| 10 | UEV | Tensão Extremamente Suprema | 2.097.153-8.388.608 | 8.388.608 |
| 11 | UIV | Tensão Insanamente Suprema | 8.388.609-33.554.432 | 33.554.432 |
| 12 | UMV | Tensão Mega Suprema | 33.554.433-134.217.728 | 134.217.728 |
| 13 | UXV | Tensão Mega Suprema Estendida | 134.217.729-536.870.912 | 536.870.912 |
| 14 | MAX | Tensão Máxima | 536.870.913-2.147.483.640 | - |

O índice de nível é frequentemente usado em cálculos de multiblocos, como calor de bobina e paralelos máximos.