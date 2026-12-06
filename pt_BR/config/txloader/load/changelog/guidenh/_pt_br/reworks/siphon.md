---
item_ids:
- gregtech:gt.blockmachines:15559
navigation:
  title: Sifão de Gás Planetário
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15559
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Sifão de Gás Planetário
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15559"/>
</GameScene>
O <Color id="GREEN">Sifão de Gás Planetário (PGS)</Color> é um multibloco de nível IV para extrair uma quantidade infinita de gás dos gigantes gasosos Júpiter, Saturno, Urano e Netuno. O <Color id="GREEN">PGS</Color> é semelhante a uma Plataforma de Perfuração de Fluidos <ItemImage id="gregtech:gt.blockmachines:149"/>, exceto que opera a partir de uma estação espacial bem acima da superfície dos planetas. Cada gigante gasoso possui quatro gases diferentes, mas apenas um pode ser extraído por vez. Ajuste o valor do circuito programado no barramento de entrada para alterar a profundidade da <ItemImage id="gregtech:gt.blockmachines:149"/> e, portanto, qual gás extrair. Aumente a taxa de extração (L/s) da máquina aprimorando as bobinas de aquecimento e/ou a escotilha de energia. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> Níveis de Bobina: Bobinas de nível mais alto concedem +10% de bônus de velocidade por nível (aditivo)
> Velocidade Base Dobrada: A velocidade base de processamento foi dobrada em comparação à estrutura antiga
> Melhoria no WAILA: Passar o cursor sobre o controlador agora mostra seu bônus de velocidade atual e o nível da bobina

## Construção
O <Color id="GREEN">PGS</Color> possui um componente dividido por nível. As bobinas de aquecimento determinam o bônus de velocidade da máquina. Barramentos/escotilhas podem substituir qualquer carcaça de sifão em qualquer lugar da estrutura, mas deve haver exatamente um de cada, incluindo a escotilha de energia. Escotilhas de energia multi-ampere e a laser não são suportadas. Os tubos de mineração no barramento de entrada nunca são consumidos pelo controlador nem colocados no mundo, então o <Color id="GREEN">PGS</Color> não precisa de linha de visão direta para o gigante gasoso abaixo. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "coil" para especificar o nível das bobinas de aquecimento. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15559"/><ItemImage id="gregtech:gt.blockmachines:15559"/>
- 184 <ItemLink id="gtnhintergalactic:gassiphoncasing"/><ItemImage id="gtnhintergalactic:gassiphoncasing"/>
- 93 <ItemLink id="gregtech:gt.blockframes:316"/><ItemImage id="gregtech:gt.blockframes:316"/>
- 12 Bobina de Aquecimento (por Nível) <ItemLink id="gregtech:gt.blockcasings5:13"/><ItemImage id="gregtech:gt.blockcasings5:13"/>
- 6 <ItemLink id="bartworks:bw.werkstoffblockscasingadvanced.01:88"/><ItemImage id="bartworks:bw.werkstoffblockscasingadvanced.01:88"/>
- 1 Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
Os PGS podem compartilhar cada um de seus lados para economizar carcaças, bobinas de aquecimento e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> ou até <u>__quatro__</u> máquinas.

## Estações Espaciais
O <Color id="GREEN">PGS</Color> deve ser construído em uma estação espacial em órbita de um gigante gasoso. As <Color id="BLUE">Estações Espaciais</Color> são construídas lançando um foguete para o espaço, clicando em um planeta e pressionando o botão CREATE no lado direito da tela onde diz "A Space Station can be created here!". O custo da estação espacial para cada um dos gigantes gasosos está listado abaixo. O jogador deve ter os materiais necessários em seu inventário (não em uma mochila ou baú comprimido) para pressionar o botão. A estação espacial então aparece como um satélite orbitando o planeta no Mapa da Galáxia, de forma semelhante a uma lua.

- Júpiter - 1 Invólucro de Máquina EV, 4 Circuitos EV, 6 Painéis de Vidro, 231 Blocos Decorativos de Níquel
- Saturno - 1 Invólucro de Máquina LuV, 4 Circuitos LuV, 6 Painéis de Vidro, 231 Blocos Decorativos de Mithril
- Urano - 1 Invólucro de Máquina LuV, 4 Circuitos LuV, 6 Painéis de Vidro, 231 Blocos Decorativos de Tungstênio
- Netuno - 1 Invólucro de Máquina ZPM, 4 Circuitos ZPM, 6 Painéis de Vidro, 231 Blocos Decorativos de Adamantita

Embora não seja visível no NEI nem no Mapa da Galáxia, há um nível associado a cada gigante gasoso. O jogador não consegue ver nem navegar até a estação espacial de um gigante gasoso se o nível do foguete for baixo demais, apesar de poder criar uma estação espacial com qualquer foguete. 

As <Color id="BLUE">Estações Espaciais</Color> são inicialmente bem pequenas e têm um efeito de gravidade extremamente estranho. No entanto, o jogador pode torná-las tão grandes quanto quiser e construir algumas paredes/tetos para evitar sair flutuando para o espaço. Também não há oxigênio nas estações espaciais, portanto leve alguns tanques de oxigênio extras, ou um coletor de oxigênio e um compressor de oxigênio para uma solução mais permanente. Saia de uma estação espacial lançando um foguete de uma plataforma de lançamento. Um foguete abastecido tem combustível mais do que suficiente para um voo de ida e volta, mas pode não ser má ideia levar um carregador de combustível e um pouco de combustível de foguete extra por precaução. 

## Uso
O <Color id="GREEN">PGS</Color> extrai uma quantidade infinita de gás dos gigantes gasosos Júpiter, Saturno, Urano e Netuno. Porém, ele só pode extrair um gás por vez, há um nível mínimo de voltagem para cada gás e o overclocking só pode ser feito aprimorando a própria escotilha de energia. Ajuste o valor do circuito programado no barramento de entrada para alterar a profundidade do <Color id="GREEN">PGS</Color> e, portanto, qual gás extrair do gigante gasoso.

A profundidade também determina as entradas da máquina. A quantidade necessária de tubos de mineração no barramento de entrada é $$\text{Profundidade} \times 64$$ e o EU/t base é $$\text{Profundidade} \times 4^{T+2}$$, onde $$T$$ é o nível do gigante gasoso. Por exemplo, bombear hélio em Júpiter exige 128 tubos de mineração e o consumo base de energia é de 2.048 EU/t ou 1A EV. Overclocks sempre mantêm a quantidade de amperes igual, independentemente da voltagem.

A taxa (L/s) na qual o gás é extraído depende do gigante gasoso, do tipo de gás e da energia disponível, conforme visto nas tabelas a seguir. O <Color id="GREEN">PGS</Color> opera a 200% de velocidade e ganha um bônus de velocidade de +10% por nível de bobina de aquecimento, mas este último NÃO está incluído nas taxas listadas. 

| Bobina de Aquecimento | Velocidade |
| --------------- | --------------- |
| Cuproníquel | 210% |
| Kanthal | 220% |
| Nicromo | 230% |
| Liga TPV | 240% |
| HSS-G | 250% |
| HSS-S | 260% |
| Naquadah | 270% |
| Liga de Naquadah | 280% |
| Trínio | 290% |
| Electro Fundido | 300% |
| Dracônio Desperto | 310% |
| Infinito | 320% |
| Hipogênio | 330% |
| Eterno | 340% |