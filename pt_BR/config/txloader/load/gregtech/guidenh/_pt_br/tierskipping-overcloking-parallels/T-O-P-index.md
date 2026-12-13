---
navigation:
  title: "Salto de Nível, Overclocking e Paralelos"
  icon: OpenComputers:item:27
  parent: /index.md
---

# Salto de Nível, Overclocking e Paralelos


O comportamento das máquinas multibloco é determinado pelos seguintes conceitos fundamentais: **[salto de nível](tierskipping.md)**, **[overclocking](overclocking.md)**, **[paralelos](parallels.md)**, além da **potência nominal** e do **nível de voltagem** discutidos nesta página.

**[Salto de nível](tierskipping.md)** é a capacidade de um multibloco usar Válvulas de Energia de nível inferior para executar receitas com uma potência base de receita mais alta, geralmente instalando duas Válvulas de Energia do mesmo nível.

**[Overclocking](overclocking.md)** significa aumentar a potência nominal para que a máquina possa concluir uma receita em menos tempo. Na maioria dos casos, isso usa overclocks imperfeitos 4/2, embora algumas máquinas suportem overclocks perfeitos 4/4.

**[Paralelos](parallels.md)** são a capacidade de uma máquina multibloco processar múltiplas cópias da mesma receita no mesmo intervalo de tempo.

# Receitas e Potência

Toda receita tem uma **potência base da receita**, ou seja, a potência exibida no NEI antes do overclocking e antes de qualquer desconto ser aplicado. Muitos multiblocos, como <ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:687" showIcon="left" />, podem aplicar descontos especiais de potência às receitas. A potência após os descontos, mas antes do overclocking, é chamada de **potência real da receita**. Quando as descrições (tooltips) mencionam "nível da receita", elas se referem à potência base da receita, não à potência real da receita.

# Potência Nominal

**Potência nominal** é a potência máxima que a máquina pode consumir durante a operação. Ela é a entrada principal para **[overclocking](overclocking.md)** e **[paralelos](parallels.md)**. Ela determina tanto se a máquina pode executar uma receita quanto como ela executa essa receita. A potência nominal e o nível de voltagem são propriedades da própria máquina e independem das regras de transporte de pacotes de energia na rede elétrica local.

## Condições Necessárias para Iniciar uma Receita

A máquina só pode iniciar uma receita se **potência nominal >= potência real da receita** e **nível de voltagem >= potência base da receita**.

- Potência nominal muito baixa -> o controlador informa "Recipe requires more power." (A receita requer mais potência.)
- Nível de voltagem muito baixo -> o controlador informa "Recipe requires higher voltage to start." (A receita requer uma voltagem maior para iniciar.)

## Máquinas de Bloco Único

Máquinas de bloco único geralmente têm potência nominal igual a 1A x voltagem padrão. As exceções incluem a Centrífuga Térmica com 2A, o Forno a Arco com 3A, e o Fabricador de Massa de bloco único, cuja corrente consumida varia de acordo com os diferentes níveis de voltagem, de 8A até 1A.

## Máquinas Multibloco

Os multiblocos calculam a potência nominal de forma diferente dependendo se usam uma Válvula de Energia ou várias. Uma Válvula de Energia padrão tem potência nominal igual a 2A x voltagem padrão. Uma Válvula Multi-Ampère ou a Laser tem potência nominal igual à sua amperagem x voltagem padrão.

- **Apenas uma Válvula de Energia instalada**: a maioria das máquinas tem potência nominal = 1A x voltagem padrão, o que equivale à metade da potência nominal da Válvula de Energia. Algumas máquinas que suportam Válvulas Multi-Ampère ou a Laser usam diretamente a potência nominal total da válvula.
- **Múltiplas Válvulas de Energia instaladas**: a potência nominal é a soma da potência nominal de todas as Válvulas de Energia.

Com apenas uma Válvula de Energia instalada, o nível de voltagem da máquina costuma ficar um nível acima de sua potência nominal, uma diferença de 4x. Isso significa que a máquina ainda não tem potência nominal suficiente para executar receitas nesse nível de voltagem mais alto. Para compensar essa potência nominal faltante, você instala mais Válvulas de Energia do mesmo nível, o que é o **[salto de nível](tierskipping.md)**. Instalar duas Válvulas de Energia padrão do mesmo nível faz com que a potência nominal se iguale ao nível de voltagem; isso é chamado de **salto de nível com válvula dupla**.

# Nível de Voltagem

**Nível de voltagem** é a maior potência base de receita que a máquina tem permissão para executar. Ele afeta apenas se uma receita pode ou não ser iniciada, em conjunto com a potência nominal. O nível de voltagem não tem relação com **[overclocking](overclocking.md)**.

## Máquinas de Bloco Único

Seu nível de voltagem é o mesmo que sua potência nominal.

## Máquinas Multibloco

Existem quatro comportamentos diferentes de nível de voltagem para multiblocos:

| Comportamento | Descrição | Máquinas Típicas |
|----------|-------------|------------------|
| **Aumento de um nível** | 4A x voltagem média das Válvulas de Energia. Este é o comportamento padrão para a maioria das máquinas. | Alto-Forno Elétrico e a maioria das outras |
| **Sem aumento** | 1A x voltagem da Válvula de Energia | <ItemLink id="gregtech:gt.blockmachines:810" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:32018" showIcon="left" /> |
| **Redução de um nível** | 1/4 A x voltagem da Válvula de Energia | Modo Montadora de Circuitos da <ItemLink id="gregtech:gt.blockmachines:12735" showIcon="left" /> |
| **Irrestrito** | A descrição diz "desde que energia suficiente seja fornecida, esta máquina pode executar receitas de qualquer nível" | <ItemLink id="gregtech:gt.blockmachines:12730" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:1004" showIcon="left" /> |