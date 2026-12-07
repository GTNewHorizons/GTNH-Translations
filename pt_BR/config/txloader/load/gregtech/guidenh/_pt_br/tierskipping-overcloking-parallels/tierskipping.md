---
navigation:
  title: "Pular Níveis"
  icon: gregtech:gt.blockmachines:41
  parent: T_O_P_index.md
  position: -1
---

# Pular Níveis


**Pular níveis** (tier skipping) é a capacidade de uma máquina multibloco usar Válvulas de Energia de nível mais baixo para executar receitas cuja potência base pertence a um nível mais alto.

A [potência nominal](T_O_P_index.md#rated-power) e o [nível de tensão](T_O_P_index.md#voltage-tier) de um multibloco são determinados por suas Válvulas de Energia. Com apenas uma Válvula de Energia instalada, o nível de tensão costuma estar um nível acima da potência nominal, uma diferença de 4x, mas a potência nominal ainda é muito baixa para executar receitas nesse nível de tensão mais alto. Para compensar a potência nominal restante, você instala mais Válvulas de Energia do mesmo nível. Isso é **pular níveis**. Pular níveis é diferente de **[overclock](overclocking.md)**.

# Pular Níveis com Válvula Dupla

Instalar duas Válvulas de Energia padrão do mesmo nível aumenta a potência nominal até que ela iguale o nível de tensão. Isso é chamado de **pular níveis com válvula dupla**. Duas Válvulas de Energia padrão do mesmo nível fornecem juntas potência nominal e nível de tensão suficientes para executar todas as receitas exatamente um nível acima.

Alguns multiblocos possuem regras incomuns de nível de tensão. Veja os casos "não pode impulsionar" e "irrestrito" em [nível de tensão](T_O_P_index.md#voltage-tier).

# Exemplo: Alto-Forno Elétrico

Tome o <ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" /> como exemplo. Quando você o encontra pela primeira vez, normalmente possui apenas Válvulas de Energia LV, mas fundir alumínio requer energia de nível MV.

Após instalar duas Válvulas de Energia LV:

- **[Nível de tensão](T_O_P_index.md#voltage-tier)**: $$(32\text{V} + 32\text{V}) / 2 \times 4\text{A} = 128 \text{ EU/t}$$, que está acima da potência base de todas as receitas MV. A receita de alumínio precisa de 120 EU/t.
- **[Potência nominal](T_O_P_index.md#rated-power)**: $$32\text{V} \times 2\text{A} + 32\text{V} \times 2\text{A} = 128 \text{ EU/t}$$

Nesse estado, o Alto-Forno Elétrico se torna muito sensível à perda de cabo. Qualquer corrente extra usada para compensar a perda de cabo é efetivamente gasta para cobrir o requisito de energia da máquina:

- Uma Válvula de Energia pode aceitar no máximo 2A da rede elétrica local. Se a perda de cabo reduzir a tensão para menos de 30V, as duas Válvulas de Energia juntas não receberão mais os 120 EU/t completos e a máquina poderá sofrer falha de energia.
- Instalar uma terceira Válvula de Energia não aumenta o nível de tensão: $$(32+32+32)/3 \times 4\text{A} = 128 \text{ EU/t}$$. Isso apenas aumenta a potência nominal para 192 EU/t, oferecendo uma margem extra para compensar a perda de cabo.