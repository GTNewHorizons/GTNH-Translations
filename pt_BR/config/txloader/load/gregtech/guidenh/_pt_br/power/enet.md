---
navigation:
  title: "Rede Elétrica Local (Enet)"
  icon: tectech:item.em.EuMeterGT
  parent: power-index.md
  position: -4
---

# Rede Elétrica Local (GT-Enet)

A **rede elétrica local** (GT-Enet), construída em torno de [fios e cabos](cable.md), é o principal sistema de transporte de energia com fio usado em todo o GTNH.

Dentro de uma rede elétrica local, pacotes de energia se movem entre os buffers internos de EU de máquinas de bloco único e Válvulas de Energia. Isso é separado das regras que as máquinas usam para gastar energia ao executar receitas. O comportamento detalhado destas últimas é abordado em **[Pular Níveis, Overclock e Paralelos](../tierskipping-overcloking-parallels/T-O-P-index.md)**.

# Estrutura da Rede

Uma rede elétrica local possui três partes:

- **Blocos transmissores**: emitem pacotes de energia a partir de seu buffer de EU. Exemplos incluem geradores de bloco único, o lado de saída de [transformadores](distribution.md#transformers) ou battery buffers, e Válvulas de Dínamo. A tensão dos pacotes que eles emitem é geralmente a tensão padrão de seu nível.
- **Fios** ([fios e cabos](cable.md)): transportam pacotes de energia e podem reduzir sua tensão através da [perda de cabo](cable-loss.md). Fios não armazenam EU.
- **Blocos consumidores**: recebem pacotes de energia em seu buffer de EU. Exemplos incluem máquinas de bloco único, o lado de entrada de transformadores ou battery buffers, e Válvulas de Energia. A tensão máxima de pacote que eles aceitam é geralmente a tensão padrão de seu nível.

# Comportamento de Solicitação e Envio

Em termos de jogo, as redes elétricas locais usam um sistema de **solicitação e envio** (request-and-push). Assumindo que a configuração seja segura:

- A transferência de energia é fundamentalmente uma transferência **diretamente do buffer de EU do bloco transmissor para o buffer de EU do bloco consumidor**.
- Um bloco transmissor verifica consumidores cujos buffers não estão cheios e, em seguida, envia pacotes de energia de seu próprio buffer para eles conforme necessário.
- Além da [resistência interna de transmissão](output-loss.md) extra paga quando um transmissor converte EU armazenado em pacotes, e da [perda de cabo](cable-loss.md) paga conforme cada pacote percorre os fios, nenhuma energia é desperdiçada sem motivo.

# Fornecendo Energia com Segurança

Configurações inseguras têm consequências catastróficas:

- Se a tensão de entrada de um bloco consumidor exceder sua tensão máxima de entrada, o consumidor **explode imediatamente**. Não alimente um LV Arc Furnace com pacotes MV; em vez disso, use mais geradores LV ou reduza a tensão com um [transformador](distribution.md#transformers).
- Se um fio transportar tensão acima de sua tensão máxima ou corrente acima de sua corrente máxima, o fio **queima** e é substituído por fogo.

A corrente é aditiva: a corrente transportada por um segmento de fio é a soma de toda a corrente que flui por ele. A corrente máxima que pode aparecer em uma rede elétrica local não pode exceder a corrente máxima total de saída de todos os blocos transmissores nessa rede. Se um fio queima ou não depende da maior tensão de pacote entre todos os pacotes que fluem por ele.

# Fornecendo Energia de Forma Confiável

Blocos transmissores e blocos consumidores têm, cada um, sua própria corrente máxima de saída e corrente máxima de entrada. A cada tick, há um limite de quantos pacotes de energia um transmissor pode enviar ou um consumidor pode aceitar.

O objetivo do fornecimento confiável de energia é simples: os blocos consumidores devem sempre receber pacotes suficientes para manter seus buffers cheios e evitar falhas de energia.

Assumindo que a tensão do pacote recebida pelo consumidor seja fixa, a corrente média de entrada necessária é:

$$I_{\text{entrada necessária}} = \frac{P_{\text{receita}}}{U_{\text{entrada}}}$$

As condições necessárias para uma energia confiável são:

- A soma da corrente média de entrada necessária por todos os blocos consumidores não deve exceder a corrente máxima total de saída disponível nos blocos transmissores.
- A corrente média de entrada necessária por cada bloco consumidor não deve exceder a própria corrente máxima de entrada desse bloco.

Se a energia for insuficiente, máquinas de bloco único sofrem falha de energia e perdem o progresso, enquanto multiblocos sofrem falha de energia, perdem o progresso e descartam permanentemente seus insumos. Certifique-se de que o fornecimento de energia seja suficiente.

# Ferramentas Úteis

Use um GT EU Meter ou um portable scanner em qualquer bloco energizado ou fio para exibir suas informações elétricas.

Preste atenção especial a estes dois valores:
- **Stored Energy** (Energia Armazenada), que mostra o buffer interno de EU.
- **Max Input/Output** (Entrada/Saída Máxima), que mostra a tensão e a corrente máximas de entrada/saída.