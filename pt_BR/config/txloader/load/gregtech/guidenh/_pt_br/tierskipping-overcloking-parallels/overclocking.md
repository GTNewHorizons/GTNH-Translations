---
navigation:
  title: "Overclock"
  icon: gregtech:gt.blockmachines:15410
  parent: T_O_P_index.md
  position: -2
---

# Overclock

**Overclock** significa aumentar a [potência nominal](T_O_P_index.md#rated-power) para que a máquina possa concluir receitas em menos tempo. Sempre que a potência nominal da máquina exceder (paralelos reais x potência real da receita) por um fator suficiente, geralmente 4x, a máquina ganha um overclock e a duração da receita é reduzida. Diferente de **[pular níveis](tierskipping.md)**, o overclock pode acontecer múltiplas vezes.

O overclock não tem nada a ver com o [nível de tensão](T_O_P_index.md#voltage-tier). Usar Válvulas de Energia de nível mais alto aumenta a potência nominal de uma única válvula, permitindo mais overclocks; empilhar múltiplas Válvulas de Energia pode alcançar um efeito semelhante. O caso comum de instalar duas Válvulas de Energia do mesmo nível é frequentemente chamado de **overclock com válvula dupla**.

Antes de começar a fazer overclock, um multibloco primeiro calcula e tenta aplicar **[paralelos](parallels.md)**. Overclock e modo em lote (batch mode) são recursos completamente separados.

# Tipos de Overclock

## Overclock Imperfeito (4/2)

Este é o comportamento padrão. Cada overclock multiplica o consumo de potência por 4 e reduz a duração pela metade. A energia total dobra, por isso é chamado de **overclock imperfeito**. A maioria das máquinas usa este modo.

## Overclock Perfeito (4/4)

Cada overclock multiplica a potência nominal por 4, reduz a duração para um quarto e deixa a energia total inalterada. Isso é chamado de **overclock perfeito**. Um exemplo é <ItemLink id="gregtech:gt.blockmachines:1169" showIcon="left" />.

## Overclock Sem Perdas (2/2)

Quando a potência nominal aumenta em 4x, o uso real de potência aumenta apenas em 2x e a duração é reduzida pela metade. O Mass Fabricator de bloco único é um exemplo.

## Overclock Especial

Muitas máquinas não se encaixam perfeitamente nas categorias acima. Por exemplo:
- <ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" />: primeiro usa overclocks imperfeitos até o nível da Válvula de Energia e depois usa overclocks a laser baseados em amperagem, onde o $$n$$-ésimo passo aumenta a potência em $$(4+0.3n)$$
- <ItemLink id="gregtech:gt.blockmachines:15410" showIcon="left" />: um overclock multiplica a energia de entrada por 4 e reduz a duração pela metade, o que funciona aproximadamente como um overclock 8/2

## Não Pode Fazer Overclock

Máquinas de propósito especial, como <ItemLink id="gregtech:gt.blockmachines:15331" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:9402" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:1006" showIcon="left" />, não permitem overclock.

# Overclock em Receitas de Baixa Potência

Qualquer receita cuja potência real seja inferior a 32 EU/t é tratada como 32 EU/t para cálculos de overclock. Isso significa que receitas ULV, de 1 a 8 EU/t, são tratadas como potência LV. ULV não é tratado como um nível de tensão padrão e não participa de cálculos de overclock ou paralelos como um nível próprio.

# Calculando a Duração da Receita

A duração da receita é medida em ticks, onde um tick equivale a 0,05 segundos. O overclock é calculado usando valores de ponto flutuante, e a duração final é arredondada para baixo para um número inteiro de ticks. Se o arredondamento para baixo resultar em 0, ele é forçado para 1 tick. Nesse ponto, alguns multiblocos ativam o **1tOC** ([overclock após atingir 1 tick](parallels.md#overclocking-after-reaching-1-tick-1toc)).

O arredondamento sempre favorece o jogador, então, em alguns casos, o overclock pode fazer a eficiência energética total exceder 100%.

Exemplo - overclock imperfeito: $$10 \text{ tick} \to 5\text{ tick} \to 2\text{ tick} \to 1 \text{ tick} \to 1\text{ tick}$$

Exemplo - overclock perfeito: $$40 \text{ tick} \to 10\text{ tick} \to 2\text{ tick} \to 1 \text{ tick} \to 1\text{ tick}$$