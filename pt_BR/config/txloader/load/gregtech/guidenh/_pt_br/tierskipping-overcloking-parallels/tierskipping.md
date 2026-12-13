---
navigation:
  title: "Salto de Nível"
  icon: gregtech:gt.blockmachines:41
  parent: T_O_P_index.md
  position: -1
---

# Salto de Nível


**Salto de nível** é a capacidade de uma máquina multibloco usar Válvulas de Energia de nível inferior para executar receitas cuja potência base da receita pertence a um nível mais alto.

A [potência nominal](T_O_P_index.md#potência-nominal) e o [nível de voltagem](T_O_P_index.md#nível-de-voltagem) de um multibloco são determinados por suas Válvulas de Energia. Com apenas uma Válvula de Energia instalada, o nível de voltagem costuma ficar um nível acima da potência nominal, uma diferença de 4x, mas a potência nominal ainda é muito baixa para executar receitas nesse nível de voltagem mais alto. Para compensar a potência nominal faltante, você instala mais Válvulas de Energia do mesmo nível. Isso é o **salto de nível**. O salto de nível é diferente de **[overclocking](overclocking.md)**.

# Salto de Nível com Válvula Dupla

Instalar duas Válvulas de Energia padrão do mesmo nível eleva a potência nominal até que ela se iguale ao nível de voltagem. Isso é chamado de **salto de nível com válvula dupla**. Duas Válvulas de Energia padrão do mesmo nível fornecem juntas potência nominal e nível de voltagem suficientes para executar todas as receitas exatamente um nível acima.

Alguns multiblocos possuem regras incomuns de nível de voltagem. Veja os casos "sem aumento" e "irrestrito" em [nível de voltagem](T_O_P_index.md#nível-de-voltagem).

# Exemplo: Alto-Forno Elétrico

Pegue o <ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" /> como exemplo. Quando você o constrói pela primeira vez, geralmente possui apenas Válvulas de Energia LV, mas fundir alumínio requer energia de nível MV.

Após instalar duas Válvulas de Energia LV:

- **[Nível de voltagem](T_O_P_index.md#nível-de-voltagem)**: $$(32\text{V} + 32\text{V}) / 2 \times 4\text{A} = 128 \text{ EU/t}$$, o que está acima da potência base de todas as receitas MV. A receita de alumínio precisa de 120 EU/t.
- **[Potência nominal](T_O_P_index.md#potência-nominal)**: $$32\text{V} \times 2\text{A} + 32\text{V} \times 2\text{A} = 128 \text{ EU/t}$$

Nesse estado, o Alto-Forno Elétrico se torna muito sensível à perda de cabo. Qualquer corrente extra usada para compensar a perda de cabo é efetivamente gasta para cobrir o requisito de potência da máquina:

- Uma Válvula de Energia pode aceitar no máximo 2A da rede elétrica local. Se a perda de cabo fizer a voltagem cair abaixo de 30V, as duas Válvulas de Energia juntas deixam de receber 120 EU/t completos e a máquina pode falhar por falta de energia.
- Instalar uma terceira Válvula de Energia não aumenta o nível de voltagem: $$(32+32+32)/3 \times 4\text{A} = 128 \text{ EU/t}$$. Isso apenas eleva a potência nominal para 192 EU/t, dando uma margem extra para compensar a perda de cabo.