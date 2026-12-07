---
navigation:
  title: "Fios e Cabos"
  icon: gregtech:gt.blockmachines:1248
  parent: power-index.md
  position: -3
---

# Fios e Cabos

**Fios e cabos** são o meio usado para conectar blocos transmissores e blocos consumidores dentro de uma [rede elétrica local](enet.md). Eles não armazenam energia por conta própria.

Os fios possuem três parâmetros principais, todos exibidos na descrição.

# Tensão Máxima e Corrente Máxima

A **tensão máxima** depende apenas do material do fio. Os fios vêm nas variantes 1x, 2x, 4x, 8x, 12x e 16x, que multiplicam a corrente máxima base do material.

- Um fio cuja tensão máxima seja muito baixa não pode transmitir pacotes de energia de tensão mais alta. Se a tensão ou a corrente exceder seu limite, o fio queima.
- Um fio cuja tensão máxima seja alta o suficiente pode transmitir com segurança pacotes de tensão mais baixa.

A corrente é aditiva: a corrente transportada por um determinado segmento de fio é a soma de toda a corrente que flui por ele. Se um segmento de fio queima ou não depende da maior tensão de pacote entre todos os pacotes que fluem por ele.

# Taxa de Perda de Cabo

Quando a energia é transmitida por fios, a corrente permanece a mesma em todo o caminho, mas a tensão pode cair devido à [perda de cabo](cable-loss.md).

- A taxa de perda de cabo não depende da espessura do fio nem da corrente. Ela depende apenas do material e de o fio ser isolado ou não (fio vs cabo). Cabos isolados geralmente têm apenas metade da perda do fio desencapado correspondente.
- Alguns fios têm perda zero e, portanto, comportam-se como supercondutores, como 1x Redstone Alloy Cable, 1x MV Superconductor Wire e 1x Infinity Wire.

# Substituição e Pintura

Enquanto segura um tipo de fio ou cabo, pressione <kbd>Shift</kbd> + <kbd>Clique esquerdo</kbd> em outro fio ou cabo já colocado para substituí-lo diretamente. As direções de conexão e as covers são preservadas. Após a substituição, quaisquer conexões antigas entre fio e dispositivo são quebradas e precisam ser reconectadas.

Você pode usar latas de spray para colorir fios. Isso é útil para diferenciar fios que transportam tensões diferentes em diferentes redes elétricas locais.