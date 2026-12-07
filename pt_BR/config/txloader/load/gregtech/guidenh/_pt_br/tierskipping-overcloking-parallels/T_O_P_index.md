---
navigation:
  title: "Pular Níveis, Overclock e Paralelos"
  icon: OpenComputers:item:27
  parent: /index.md
---

# Pular Níveis, Overclock e Paralelos


O comportamento das máquinas multibloco é determinado pelos seguintes conceitos centrais: **[pular níveis](tierskipping.md)**, **[overclock](overclocking.md)**, **[paralelos](parallels.md)**, além da **potência nominal** e do **nível de tensão** discutidos nesta página.

**[Pular níveis](tierskipping.md)** é a capacidade de um multibloco usar Válvulas de Energia de nível mais baixo para executar receitas com uma potência base mais alta, geralmente instalando duas Válvulas de Energia do mesmo nível.

**[Overclock](overclocking.md)** significa aumentar a potência nominal para que a máquina possa concluir uma receita em menos tempo. Na maioria dos casos, isso usa overclocks imperfeitos 4/2, embora algumas máquinas suportem overclocks perfeitos 4/4.

**[Paralelos](parallels.md)** são a capacidade de uma máquina multibloco processar múltiplas cópias da mesma receita no mesmo intervalo de tempo.

# Receitas e Energia

Cada receita tem uma **potência base da receita**, ou seja, a potência exibida no NEI antes do overclock e antes de qualquer desconto ser aplicado. Muitos multiblocos, como <ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:687" showIcon="left" />, podem aplicar descontos especiais de energia às receitas. A potência após os descontos, mas antes do overclock, é chamada de **potência real da receita**. Quando as descrições mencionam "nível da receita", elas se referem à potência base da receita, não à potência real da receita.

# Potência Nominal

**Potência nominal** é a potência máxima que a máquina pode consumir enquanto está em funcionamento. Ela é a entrada principal para **[overclock](overclocking.md)** e **[paralelos](parallels.md)**. Ela determina tanto se a máquina pode executar uma receita quanto como ela a executa. A potência nominal e o nível de tensão são propriedades da própria máquina e são independentes das regras de transporte de pacotes de energia na rede elétrica local.

## Condições Necessárias para Iniciar uma Receita

A máquina só pode iniciar uma receita se **potência nominal >= potência real da receita** e **nível de tensão >= potência base da receita**.

- Potência nominal muito baixa -> o controlador informa "Recipe requires more power." (A receita requer mais energia.)
- Nível de tensão muito baixo -> o controlador informa "Recipe requires higher voltage to start." (A receita requer tensão mais alta para iniciar.)

## Máquinas de Bloco Único

Máquinas de bloco único geralmente têm potência nominal igual a 1A x tensão padrão. As exceções incluem a Thermal Centrifuge com 2A, o Arc Furnace com 3A e o Mass Fabricator de bloco único, cuja corrente consumida varia de acordo com diferentes níveis de tensão, de 8A até 1A.

## Máquinas Multibloco

Multiblocos calculam a potência nominal de forma diferente dependendo se usam uma Válvula de Energia ou várias. Uma Válvula de Energia padrão tem potência nominal igual a 2A x tensão padrão. Uma Válvula Multi-Amp ou Laser tem potência nominal igual à sua amperagem x tensão padrão.

- **Apenas uma Válvula de Energia instalada**: a maioria das máquinas tem potência nominal = 1A x tensão padrão, o que é metade da potência nominal da Válvula de Energia. Algumas máquinas que suportam Válvulas Multi-Amp ou Laser usam diretamente a potência nominal total da válvula.
- **Múltiplas Válvulas de Energia instaladas**: a potência nominal é a soma da potência nominal de todas as Válvulas de Energia.

Com apenas uma Válvula de Energia instalada, o nível de tensão da máquina costuma estar um nível acima de sua potência nominal, uma diferença de 4x. Isso significa que a máquina ainda não tem potência nominal suficiente para executar receitas nesse nível de tensão mais alto. Para compensar essa potência nominal restante, você coloca mais Válvulas de Energia do mesmo nível, o que é **[pular níveis](tierskipping.md)**. Instalar duas Válvulas de Energia padrão do mesmo nível faz com que a potência nominal iguale o nível de tensão; isso é chamado de **pular níveis com válvula dupla**.

# Nível de Tensão

**Nível de tensão** é a maior potência base de receita que a máquina tem permissão para executar. Ele afeta apenas se uma receita tem permissão para iniciar, em conjunto com a potência nominal. O nível de tensão não tem nada a ver com **[overclock](overclocking.md)**.

## Máquinas de Bloco Único

O nível de tensão delas é o mesmo que sua potência nominal.

## Máquinas Multibloco

Existem quatro comportamentos diferentes de nível de tensão para multiblocos:

| Comportamento | Descrição | Máquinas Típicas |
|---------------|-----------|------------------|
| **Impulso de um nível** | 4A x tensão média das Válvulas de Energia. Este é o comportamento padrão para a maioria das máquinas. | Alto-Forno Elétrico e a maioria das outras |
| **Não pode impulsionar** | 1A x tensão da Válvula de Energia | <ItemLink id="gregtech:gt.blockmachines:810" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:32018" showIcon="left" /> |
| **Redução de um nível** | 1/4 A x tensão da Válvula de Energia | Modo Montador de Circuitos de <ItemLink id="gregtech:gt.blockmachines:12735" showIcon="left" /> |
| **Irrestrito** | A descrição diz "as long as enough energy is provided, this machine can run recipes of any tier" (desde que energia suficiente seja fornecida, esta máquina pode executar receitas de qualquer nível) | <ItemLink id="gregtech:gt.blockmachines:15517" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:1004" showIcon="left" /> |