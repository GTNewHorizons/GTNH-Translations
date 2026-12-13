---
navigation:
  title: "Overclocking"
  icon: gregtech:gt.blockmachines:15410
  parent: T_O_P_index.md
  position: -2
---

# Overclocking

**Overclocking** significa aumentar a [potência nominal](T_O_P_index.md#potência-nominal) para que a máquina possa concluir receitas em menos tempo. Sempre que a potência nominal da máquina exceder (paralelos reais x potência real da receita) por um fator suficiente, geralmente 4x, a máquina ganha um overclock e a duração da receita é reduzida. Diferente do **[salto de nível](tierskipping.md)**, o overclocking pode ocorrer várias vezes.

O overclocking não tem relação com o [nível de voltagem](T_O_P_index.md#nível-de-voltagem). Usar Válvulas de Energia de nível superior eleva a potência nominal de uma única válvula, permitindo mais overclocks; acumular várias Válvulas de Energia pode alcançar um efeito semelhante. O caso comum de instalar duas Válvulas de Energia do mesmo nível costuma ser chamado de **overclocking com válvula dupla**.

Antes de iniciar o overclocking, um multibloco primeiro calcula e tenta aplicar **[paralelos](parallels.md)**. Overclocking e modo em lote (batch mode) são recursos completamente separados.

# Tipos de Overclocking

## Overclocking Imperfeito (4/2)

Este é o comportamento padrão. Cada overclock multiplica o consumo de energia por 4 e reduz a duração pela metade. A energia total dobra, por isso é chamado de **overclocking imperfeito**. A maioria das máquinas usa esse modo.

## Overclocking Perfeito (4/4)

Cada overclock multiplica a potência nominal por 4, reduz a duração para um quarto e mantém a energia total inalterada. Isso é chamado de **overclocking perfeito**. Um exemplo é <ItemLink id="gregtech:gt.blockmachines:1169" showIcon="left" />.

## Overclocking Sem Perdas (2/2)

Quando a potência nominal aumenta em 4x, o consumo real de energia aumenta apenas em 2x e a duração é reduzida pela metade. O Fabricador de Massa de bloco único é um exemplo.

## Overclocking Especial

Muitas máquinas não se encaixam perfeitamente nas categorias acima. Por exemplo:
- <ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" />: primeiro usa overclocks imperfeitos até o nível da Válvula de Energia, depois usa overclocks a laser baseados na amperagem, onde o $$n$$-ésimo passo aumenta a potência em $$(4+0,3n)$$
- <ItemLink id="gregtech:gt.blockmachines:15410" showIcon="left" />: um overclock multiplica a energia de entrada por 4 e reduz a duração pela metade, o que funciona aproximadamente como um overclock 8/2

## Não Pode Fazer Overclock

Máquinas de propósito especial como <ItemLink id="gregtech:gt.blockmachines:15331" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:9402" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:1006" showIcon="left" /> não permitem overclocking.

# Overclocking de Receitas de Baixa Potência

Qualquer receita cuja potência real esteja abaixo de 32 EU/t é tratada como 32 EU/t para cálculos de overclock. Isso significa que receitas ULV, de 1 a 8 EU/t, são tratadas como potência LV. ULV não é tratado como um nível de voltagem padrão e não participa de cálculos de overclocking ou paralelos como um nível próprio.

# Calculando a Duração da Receita

A duração da receita é medida em ticks, onde um tick equivale a 0,05 segundos. O overclocking é calculado usando valores de ponto flutuante, e a duração final é arredondada para baixo para um número inteiro de ticks. Se o arredondamento para baixo resultar em 0, o valor é forçado para 1 tick. Nesse ponto, alguns multiblocos ativam o **1tOC** ([overclocking após atingir 1 tick](parallels.md#overclocking-após-atingir-1-tick-1toc)).

O arredondamento sempre favorece o jogador, portanto, em alguns casos, o overclocking pode fazer com que a eficiência energética total exceda 100%.

Exemplo - overclocking imperfeito: $$10 \text{ tick} \to 5\text{ tick} \to 2\text{ tick} \to 1 \text{ tick} \to 1\text{ tick}$$

Exemplo - overclocking perfeito: $$40 \text{ tick} \to 10\text{ tick} \to 2\text{ tick} \to 1 \text{ tick} \to 1\text{ tick}$$