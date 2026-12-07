---
navigation:
  title: "Geração e Consumo de Energia"
  icon: gregtech:gt.blockmachines:1120
  parent: power_index.md
  position: -2
---

# Geração e Consumo de Energia

# Geração

Geradores são máquinas que convertem recursos em energia ou, sob condições especiais, geram energia aparentemente do nada.

**Geradores de bloco único** primeiro armazenam sua saída em um buffer interno de EU (seu tamanho é exibido na descrição) e, em seguida, emitem até 1A na tensão padrão de seu nível. Geradores de bloco único produzem energia sob demanda: eles só consomem combustível quando há espaço suficiente em seu buffer interno de EU. Você pode alimentá-los com combustível sem se preocupar com desperdício.

**Geradores multibloco** têm sua saída determinada por sua configuração exata, enquanto a tensão e a corrente de saída são limitadas por suas Válvulas de Dínamo. Geradores multibloco não produzem energia sob demanda: qualquer energia além da capacidade interna das Válvulas de Dínamo é descartada.

# Consumo

> [!WARNING]
> Aplicar sobretensão a um bloco consumidor causa uma explosão.

Máquinas que recebem e consomem EU são chamadas coletivamente de máquinas. Uma máquina só pode aceitar pacotes de energia cuja tensão não seja maior que sua tensão máxima de entrada, que geralmente é a tensão padrão de seu nível. Aplicar sobretensão a uma máquina faz com que ela exploda imediatamente.

As máquinas só podem executar receitas cujo requisito de potência seja menor ou igual à sua própria potência nominal. A potência da receita é geralmente de no máximo $$\frac{15}{16}\text{ A}$$ na tensão padrão do nível correspondente. Esse valor especial é chamado de potência padrão da receita.

**[Máquinas de bloco único](../singleblock/singleblock-index.md)** ficam disponíveis em LV. Elas primeiro aceitam pacotes de energia sob demanda em seu buffer interno de EU e, em seguida, consomem EU continuamente enquanto executam receitas. A corrente máxima de entrada é geralmente 2A, exceto pela Thermal Centrifuge com 4A e pelo Arc Furnace com 6A.

**[Máquinas multibloco](../multiblocks/multiblocks_index.md)** geralmente recebem energia através de Válvulas de Energia. Válvulas de Energia padrão aceitam até 2A. Válvulas de Energia Multi-Amp aceitam até 1,25 vez sua amperagem nominal.

Quando uma máquina fica sem energia em seu buffer interno, ela para de executar a receita e entra em **falha de energia**. Máquinas de bloco único perdem o progresso da receita, mas mantêm o estado de seus insumos; multiblocos perdem tanto o progresso da receita quanto seus insumos. Certifique-se de [fornecer energia de forma confiável](enet.md#providing-power-reliably).