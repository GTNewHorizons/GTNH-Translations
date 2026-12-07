---
navigation:
  title: "Perda de Cabo"
  icon: gregtech:gt.metatool.01:26
  parent: power_index.md
  position: -5
---

# Perda de Cabo

**Perda de cabo** é o custo extra de energia que pode ocorrer enquanto a energia é transmitida por [fios e cabos](cable.md). É uma mecânica central da [rede elétrica local](enet.md) do GT. No início do jogo, como as tensões das máquinas são baixas, controlar a perda de cabo é muito importante. Conforme os níveis de tensão aumentam, a perda de cabo se torna menos importante.

# Taxa de Perda

Cada [fio e cabo](cable.md) possui um parâmetro de taxa de perda de cabo (exibido na descrição como "loss/m/amp: x V"). Seja essa taxa de perda $$\rho$$ e o comprimento do fio $$L$$. Então, a tensão real de entrada após um pacote passar pelo fio é:

$$U_{\text{entrada}} = U_{\text{saída}} - \rho L_{\text{fio}}$$

A energia perdida no fio é:

$$P_{\text{perda de cabo}} = I \rho L_{\text{fio}}$$

Portanto, a perda de cabo é proporcional à taxa de perda, à corrente e ao comprimento do fio. Se o comprimento do fio, a taxa de perda e a energia transmitida permanecerem os mesmos, aumentar a tensão de transmissão reduz a corrente e, portanto, reduz indiretamente a perda de cabo. **Cada aumento de nível na tensão de transmissão reduz a perda de cabo a um quarto**.

Exemplo: qualquer Tin Cable tem uma taxa de perda de 1 V/m. Se energia de 32V 2A percorrer 2 m de Tin Cable, ela se torna 30V 2A no destino, e a perda de cabo ao longo do caminho é de 4 EU/t.

A seção [Fornecendo Energia de Forma Confiável](enet.md#providing-power-reliably) considera apenas o caso sem perdas. Com a perda de cabo presente, primeiro calcule a tensão real do pacote que o consumidor recebe e, em seguida, aplique o restante da lógica sem alterações.

Quando a perda de cabo reduz a tensão, você pode compensar a energia perdida aumentando a corrente de entrada. No entanto, a corrente não pode exceder nem a corrente máxima do fio nem a corrente máxima de entrada do consumidor. Se aumentar a corrente ainda não for suficiente, você precisará de um fio com menor perda, um fio de maior corrente ou um caminho de transmissão mais curto.