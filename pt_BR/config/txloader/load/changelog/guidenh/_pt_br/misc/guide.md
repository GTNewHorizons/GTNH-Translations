---
navigation:
  title: GuideNH
  parent: misc.md
  icon: minecraft:book
categories:
- Mudanças Diversas
author: Skorched
date: 2026-05-27
---

# GuideNH
O GuideNH é um mod totalmente novo na 2.9, projetado para fornecer informações mais acessíveis dentro do jogo que antes ficavam escondidas no livro de missões ou em sites externos, como a wiki.

> [!IMPORTANT]
> Isso não tem a intenção de __substituir__ a wiki, mas sim fornecer informações vitais dentro do jogo para começar

## Uso
Passar o mouse no lado esquerdo abre a barra de "Navegação". Ela mostrará as categorias de "nível superior" definidas pelos guias. Os guias geralmente são divididos nos mods relevantes (por exemplo, guias de AE2 em AppliedEnergistics2), mas há algumas exceções, como o registro de alterações que você está lendo agora!

A partir daqui, essas categorias se expandem para mostrar os guias dentro daquela categoria. A página inicial da categoria também pode ser clicada para obter uma visão geral básica da categoria e links para todas as subpáginas

As páginas podem ser marcadas como favoritas no lado direito da barra de Navegação, e a página inicial (acessada na barra superior) mostrará quaisquer guias recomendados, junto com o seu histórico!

A busca também é integrada, permitindo que você encontre o que precisa sem precisar procurar por fora.

Os autores dos guias também podem definir um item ou bloco como o "item_id" da página, permitindo que você "Segure [G] para abrir o guia" tanto no inventário quanto no próprio NEI.

## Recursos
A lista de recursos é francamente longa demais para ser listada adequadamente aqui, então aceite esta seleção semialeatória de coisas simplesmente para mostrar a variedade de ideias que podem ser renderizadas neste mod:

<Color id="GREEN">Este _é_ um __exemplo__ dos ~~mesmos~~ <u>diferentes</u> ___formatos___</Color>

<GameScene width="420" height="280" zoom={3} interactive={true}>
  <ImportStructure src="../assets/reworks/coke_oven.snbt" />
  <ImportPonder src="../assets/reworks/coke_oven.json"/>
</GameScene>

<br clear="all"/>

<Latex tooltip="Olha mãe! Uma dica de ferramenta!" color="FF55FF" formula="\text{EU/t} (\leq \dot{m}^*) = \dot{m} \times \Biggl( 1 - \frac{|\dot{m} - \dot{m}^*|}{\dot{m}^*} \Biggr) \times 1.0 \times \eta">
- $$\dot{m}$$: Taxa de <Color id="GREEN">Fluxo</Color> Atual
- $$\dot{m}^*$$: Taxa de Fluxo Ideal
- $$\eta$$: Eficiência
</Latex>

<br clear="all"/>

<FunctionGraph title="Eficiência dos Combustíveis Baseada na Proporção do Promotor" xRange="0..2" domain="0..2" xLabel="Proporção de Promotor de Combustão para Combustível ($$R$$)" yLabel="Eficiência (%)"> <Plot expr="1.5*e^((-0.04)/x)*100" color="#ff55ff" label="Combustíveis a Gás/Diesel (C=0.04)"/>
<Plot expr="1.5*e^((-0.005)/x)*100" color="#ffff55" label="Combustíveis de Foguete (C=0.005)"/>
</FunctionGraph>

<br clear="all"/>

<RecipeFor id="gregtech:gt.blockmachines:15529" input="gregtech:gt.blockmachines:1246"/>

<br clear="all"/>

<GameScene>
  <ImportStructureLib controller="gregtech:gt.blockmachines:9500" />
</GameScene>

## Detalhes Técnicos
O GuideNH funciona usando páginas em <Color id="GREEN">Markdown</Color>, com frontmatter YAML e tags de execução no estilo MDX. As páginas são especificadas como pertencentes a um determinado idioma ao serem colocadas em uma pasta de idioma, como `_en_us`.

Para uma lista completa de tags e como os detalhes de navegação e outros recursos são tratados, confira a [Wiki!](https://github.com/ABKQPO/GuideNH)