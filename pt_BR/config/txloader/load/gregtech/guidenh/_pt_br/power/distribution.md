---
navigation:
  title: "Distribuição de Energia"
  icon: gregtech:gt.blockmachines:15300
  parent: power-index.md
  position: -7
---

# Distribuição de Energia

Ao combinar conversão de tensão, limitação de corrente e armazenamento de energia, múltiplas [redes elétricas locais](enet.md) podem ser interligadas. Dispositivos com essas funções costumam ser a ponte entre diferentes redes elétricas locais: eles atuam tanto como blocos consumidores quanto como blocos transmissores, recebendo energia de uma rede através de seu buffer interno de EU e enviando energia para outra rede.

# Transformadores

> [!WARNING]
> Alternar o modo do transformador enquanto ele está energizado faz com que ele exploda imediatamente.

Transformadores alteram a tensão para reduzir perdas de transmissão, alimentar máquinas de nível mais alto e muito mais. Como um transformador apenas converte energia entre tensões, mudanças na tensão geralmente vêm acompanhadas de mudanças na corrente.

**Transformadores de bloco único** podem aumentar ou diminuir a tensão em um nível, enquanto a corrente muda por um fator de 4. Eles possuem 1 face de alta tensão e 5 faces de baixa tensão. Enquanto segura <ItemLink id="gregtech:gt.metatool.01:14" showIcon="left" />, pressione <kbd>Clique direito</kbd> para alternar entre o modo elevador e o modo rebaixador. A face de alta tensão é marcada com um círculo, as faces de baixa tensão com quadrados, e as cores correspondem à cor do nível exibida na descrição. No modo rebaixador padrão, a face de alta tensão é a entrada e as faces de baixa tensão são a saída; no modo elevador, a direção é invertida.

- Tensão máxima de entrada: a tensão padrão do nível correspondente à face de entrada.
- Tensão de saída: a tensão padrão do nível correspondente à face de saída.
- Corrente máxima: o valor de amperagem na descrição é a corrente máxima das faces de baixa tensão; a face de alta tensão suporta um quarto dessa amperagem.

O **Energy Distributor** é outro dispositivo de bloco único que converte corrente extremamente alta em baixa tensão para alta tensão.

O **Active Transformer** (<ItemLink id="gregtech:gt.blockmachines:15300" showIcon="left" />) é um transformador multibloco. Ele usa Válvulas de Energia e Válvulas de Dínamo como entrada/saída de energia. Máquinas do TecTech com transmissão de energia ativada também podem servir como transformadores ativos.

# Diodos de Cabo

**Diodos de cabo** restringem a direção da corrente, permitindo que os pacotes viajem apenas do lado de entrada para o lado de saída. Eles também contêm um pequeno buffer interno de EU, fornecendo assim uma quantidade limitada de estabilização de tensão.

Diodos de cabo vêm em diferentes níveis e limites de corrente. A descrição mostra sua tensão máxima permitida e corrente máxima de passagem. Exceda qualquer um dos valores e o diodo queima.

# Battery Buffers

Battery Buffers são os dispositivos de armazenamento mais comuns em baixa tensão e exigem baterias do nível correspondente:

- Tensão máxima de entrada: a tensão nominal do nível correspondente.
- Corrente máxima de entrada: 2A x número de baterias.
- Tensão de saída: a tensão nominal do nível correspondente.
- Corrente máxima de saída: 1A x número de baterias.

Dispositivos de armazenamento podem receber e fornecer energia ao mesmo tempo. Como os Battery Buffers têm limites diferentes de corrente de entrada e saída, eles também podem ser usados como uma forma indireta de limitar a corrente. Para mais opções de armazenamento, veja armazenamento e transporte de energia.