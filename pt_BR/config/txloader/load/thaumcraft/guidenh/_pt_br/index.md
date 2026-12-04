---
item_ids:
- Thaumcraft:ItemThaumonomicon
navigation:
  title: Thaumcraft
  icon: 'Thaumcraft:ItemThaumonomicon'
  position: 40
---

# Thaumcraft

<Column width="600" align="center" gap="8">

<Column width="300" align="center" wrap="top-bottom" gap="0">
  <FloatingImage src="/assets/images/thaumcraft_logo.png" x="50" y="132" width="2078" height="445" displayWidth="300" wrap="inline" title="Thaumcraft" />
</Column>

<GameScene interactive={true} wrap="square" align="right" width="240" height="220" showBackground={false} allowLayerSlider={false} gridButtonEnabled={false}>
  <ImportStructure src="/assets/structures/infusion_altar.snbt" />
</GameScene>

**Thaumcraft 4** (TC4) é um dos principais mods de magia do GTNH e o primeiro mod mágico que você encontra.

Começando pela análise e pesquisa, você aprende gradualmente sobre os aspectos contidos em itens e criaturas. Por meio da alquimia e da infusão, é possível criar varinhas, ferramentas mágicas, equipamentos e sistemas de automação.

No NH, o Thaumcraft está intimamente ligado a materiais tecnológicos, à Twilight Forest e a outros mods de magia. Conforme sua pesquisa avança, você pode explorar Botania e Blood Magic, conectar sistemas mágicos ao AE ou usar magia para manter máquinas do GT.

Esta página fornece uma visão geral do mundo de Thaumcraft, conceitos básicos e mudanças específicas do NH, focando nos usos das instalações mágicas e nas diferenças entre <Color color="#B7A0D6">pontos de pesquisa, Vis e essência</Color>.

<br clear="all" />

## O Mundo de Thaumcraft

- **Tudo possui aspectos.** No Thaumcraft, os objetos têm mais do que aparência e propósito: eles também contêm <Color color="#B7A0D6">aspectos</Color> que você pode observar e estudar. Fogo, água, ordem, vida e metal podem todos ser descritos por meio de aspectos. Combinar aspectos produz propriedades mais complexas; compreender essas relações é fundamental para a pesquisa e a alquimia.

- **Conhecimento se torna infraestrutura.** O mundo também contém <Color color="#B7A0D6">nodos de aura</Color> que reúnem energia mágica. Varinhas podem extrair Vis dos nodos para fabricação arcana e focos de varinha. A essência extraída de itens é usada para alquimia, infusão e alguns dispositivos mágicos. Conforme seu conhecimento e suas instalações melhoram, você passa da pesquisa e fabricação manuais para o armazenamento, logística e produção automatizada de essência.

- **A exploração tem consequências.** Processar materiais mágicos pode poluir o ambiente ao redor, enquanto aprender conhecimento proibido pode dar Distorção ao jogador. Ao pesquisar uma nova habilidade, informe-se sobre seus usos, custos e efeitos em conjunto.

## O Thaumonomicon

O <ItemLink id="Thaumcraft:ItemThaumonomicon" showIcon="left" /> é sua principal fonte de conhecimento sobre Thaumcraft, contendo explicações de pesquisas, notas de pesquisa e receitas desbloqueadas. Suas entradas de pesquisa fornecem as instruções de operação para dispositivos individuais.

O livro possui abas separadas para diferentes tópicos e addons. As pesquisas têm pré-requisitos, e algumas entradas só aparecem após análises específicas ou o cumprimento de outras condições. **Uma entrada estar ausente não significa necessariamente que ela não exista.**

| Conteúdo no Livro | Informações Fornecidas |
| --- | --- |
| Ícones de pesquisa e conexões | Pré-requisitos entre entradas de pesquisa e dicas sobre como desbloqueá-las |
| <Color color="#B7A0D6">Notas de pesquisa</Color> | Pesquisas resolvidas em uma Mesa de Pesquisa, principalmente por meio de conexões de aspectos |
| Pesquisas que custam pontos de pesquisa | Os tipos de aspectos e pontos de pesquisa necessários para desbloqueá-las |
| Pesquisas concluídas | Usos dos dispositivos, instruções de operação e receitas |
| <Color color="#D5B77A">Marcadores de conhecimento proibido</Color> | Efeitos roxos e os avisos associados indicam que aprender esta pesquisa pode causar Distorção |

Pesquisas concluídas devem ser lidas para desbloquear seu conteúdo. **Desbloqueios de pesquisa e requisitos de materiais são independentes:** ver uma receita no livro não significa que sua tecnologia e suas instalações mágicas já consigam produzi-la.

## Aspectos, Pontos de Pesquisa, Vis e Essência

Esses conceitos costumam usar os mesmos ícones de aspectos, mas servem a propósitos diferentes. Ao ver um ícone, primeiro verifique se ele aparece em uma Mesa de Pesquisa, em uma varinha ou em um recipiente de essência.

| Conceito | Significado | Principais Usos |
| --- | --- | --- |
| <Color color="#B7A0D6">Aspectos</Color> | Propriedades que descrevem itens, criaturas e fenômenos mágicos | Compreender combinações de pesquisa e identificar qual essência um item pode fornecer |
| <Color color="#B7A0D6">Pontos de pesquisa</Color> | Recursos de pesquisa acumulados pelo jogador, contabilizados separadamente para cada aspecto | Conectar notas de pesquisa, combinar aspectos e desbloquear algumas pesquisas |
| <Color color="#B7A0D6">Vis</Color> | Energia mágica armazenada em uma varinha, contabilizada separadamente para cada aspecto primal | Fabricação em uma Bancada de Trabalho Arcana, uso de focos de varinha e operações semelhantes |
| <Color color="#B7A0D6">Essência</Color> | Aspectos extraídos de itens que podem ser armazenados e transportados | Alquimia, infusão e alguns dispositivos mágicos |

## Aspectos e Pontos de Pesquisa

Os seis <Color color="#B7A0D6">aspectos primais</Color> são <ItemImage id='aspectrecipeindex:aspect:1:{Aspect:"aer"}' scale="0.75" />Ar (Aer), <ItemImage id='aspectrecipeindex:aspect:1:{Aspect:"terra"}' scale="0.75" />Terra (Terra), <ItemImage id='aspectrecipeindex:aspect:1:{Aspect:"ignis"}' scale="0.75" />Fogo (Ignis), <ItemImage id='aspectrecipeindex:aspect:1:{Aspect:"aqua"}' scale="0.75" />Água (Aqua), <ItemImage id='aspectrecipeindex:aspect:1:{Aspect:"ordo"}' scale="0.75" />Ordem (Ordo) e <ItemImage id='aspectrecipeindex:aspect:1:{Aspect:"perditio"}' scale="0.75" />Entropia (Perditio). Aspectos compostos são formados a partir de dois outros aspectos; os addons do NH também expandem o sistema de aspectos.

Analisar itens, criaturas e outros alvos pode revelar aspectos e conceder pontos de pesquisa. Alguns alvos exigem que você conheça seus aspectos componentes antes que possam ser analisados. Combinar aspectos em uma Mesa de Pesquisa também pode ajudar a descobrir novos aspectos compostos. Se faltarem pontos de pesquisa, você precisa reabastecer seus recursos de pesquisa; carregar uma varinha não resolverá esse problema.

## Vis e Essência

O Vis em uma varinha é contabilizado separadamente para os seis aspectos primais. Verifique a quantidade armazenada de cada aspecto exigido por uma receita arcana; ter um aspecto totalmente carregado não compensa a falta de outro.

A essência geralmente é extraída de itens usando uma Fornalha Alquímica ou instalações semelhantes e, em seguida, coletada em potes ou outros recipientes. Uma receita que exige aspectos compostos, como metal ou vida, geralmente pede a essência correspondente em vez de Vis em uma varinha.

O Vis de Aer exigido por uma Bancada de Trabalho Arcana e a essência de Metallum exigida pela infusão vêm de uma varinha e de um sistema de fornecimento de essência, respectivamente. **Pontos de pesquisa, Vis de varinha e essência em potes não podem substituir uns aos outros.**

## Nodos e Fontes de Energia Mágica

**Nodos de aura** são concentrações de energia mágica no mundo. Ferramentas de observação revelam seus aspectos, e varinhas podem extrair Vis deles. A maioria dos nodos regenera sua energia gradualmente, portanto encontrar e gerenciar nodos é uma parte importante do fornecimento inicial de energia mágica.

Os nodos possuem diferentes tipos, qualidades e composições de aspectos. Depois de compreendê-los, você pode pesquisar formas de movê-los, preservá-los e modificá-los, usando o que encontrar enquanto explora para abastecer as instalações mágicas da sua base.

> [!WARNING]
> Ao extrair energia de um nodo com uma varinha inicial, evite drenar um aspecto até zero sem cuidado. <Color color="#D5B77A">Drenar um nodo completamente</Color> pode danificá-lo e afetar sua capacidade de fornecer energia posteriormente. Aprenda primeiro quais proteções sua varinha e suas pesquisas concluídas oferecem.

Mais tarde, você também encontrará o <Color color="#B7A0D6">Centi-Vis</Color>: nodos modificados podem abastecer dispositivos compatíveis com essa forma de energia. Armazenar Vis em uma varinha e construir uma rede de fornecimento de Centi-Vis são duas formas de abastecimento energético que você precisa compreender separadamente.

## Custos e Descontos de Vis

A <Color color="#B7A0D6">capacidade da varinha</Color> determina quanto Vis de cada aspecto primal a varinha pode armazenar, enquanto os <Color color="#B7A0D6">descontos de Vis</Color> reduzem a energia efetivamente consumida por uma operação. Ponteiras de varinha e alguns equipamentos fornecem descontos. Para receitas mais exigentes, considere tanto a capacidade da varinha quanto os descontos disponíveis para você.

Por exemplo, suponha que uma receita arcana tenha um requisito base de 100 de Vis de um aspecto, com um desconto total aplicável de 20%. O requisito real passa a ser 80 de Vis desse aspecto. Isso permite que uma varinha com capacidade de 80 atenda a uma receita que originalmente exigia 100, mas a capacidade da varinha permanece 80.

| Problema | O que Verificar |
| --- | --- |
| A varinha tem capacidade suficiente, mas falta energia armazenada | Reabasteça todos os tipos de Vis exigidos pela receita |
| Uma varinha totalmente carregada ainda não atende aos requisitos da receita | Melhore a varinha ou aumente os descontos aplicáveis a essa fabricação |
| Você tem equipamentos com descontos, mas ainda não consegue fabricar | Verifique os requisitos reais, se o equipamento está equipado e a quantidade armazenada de cada aspecto |
| Falta essência na infusão | Prepare um fornecimento de essência; descontos de Vis não podem substituir ingredientes de essência |

## Fluxo, Mácula e Distorção

Problemas ambientais e efeitos sobre o jogador precisam ser compreendidos separadamente.

| Conceito | Alvo Principal | O que Saber |
| --- | --- | --- |
| <Color color="#D5B77A">Fluxo</Color> | O ambiente ao redor | O processamento mágico inadequado pode liberar poluição; vigie suas instalações de alquimia e os arredores |
| <Color color="#D5B77A">Mácula</Color> | Terreno, blocos e criaturas | Um perigo ambiental que exige tratamento dedicado; investigue sua origem e métodos de controle ao encontrá-la |
| <Color color="#D5B77A">Distorção</Color> | O jogador | Pesquisas proibidas e algumas ações causam Distorção, o que pode desencadear eventos relacionados |

Limpar a poluição ambiental não remove a Distorção do jogador, e lidar com a Distorção não substitui o tratamento de uma área maculada. Procure avisos de conhecimento proibido ao ler novas pesquisas e considere o controle de poluição ao preparar novas instalações de alquimia.

> [!WARNING]
> O Warp Theory adiciona mais eventos de Distorção no NH. <Color color="#D5B77A">Distorção alta</Color> pode desencadear eventos perigosos que danificam sua base. Antes de buscar pesquisas proibidas, informe-se sobre esses eventos e como responder a eles, e tome as devidas precauções para instalações e itens valiosos.

## Mudanças Específicas do NH e Integração de Mods

O NH faz muitas alterações na progressão de materiais, na pesquisa e na experiência do usuário do Thaumcraft, principalmente nas seguintes áreas.

| Tópico | O que Observar no NH |
| --- | --- |
| Materiais de varinha | A progressão usual de varinhas envolve materiais de chefes da Twilight Forest; verifique as receitas atuais e as fontes de materiais antes de fabricar |
| Melhorias de varinha | Capacidade e descontos de Vis precisam evoluir juntos; após concluir a pesquisa relevante, você também pode substituir hastes e ponteiras de varinha |
| Consulta de receitas | Use o Thaumonomicon para pesquisas e instruções de operação, e o NEI para verificar as receitas atuais; o livro de missões direciona explicitamente ao NEI para algumas receitas de varinha |
| Conveniências de análise | Você pode analisar itens no seu inventário; analisar um baú inteiro ainda exige a pesquisa correspondente |
| Assistência de pesquisa e aspectos | O Aspect Recipe Index e recursos semelhantes ajudam a encontrar fontes de aspectos, combinações e receitas relacionadas |
| Automação mágica | Golens, Automagy e conteúdos relacionados fornecem instalações de logística e automação; o Thaumic Energistics conecta o armazenamento e fornecimento de essência ao AE |
| Integração entre tecnologia e magia | Addons como EMT fornecem ferramentas e dispositivos; o GT também possui instalações como o Concluidor de Pesquisa e a Escotilha de Manutenção de Vis |
| Outros caminhos mágicos | Botania e Blood Magic também possuem conexões com pesquisas e materiais do Thaumcraft |

A magia oferece ferramentas de movimentação e construção, equipamentos e encantamentos, reparo de durabilidade, processamento de materiais e automação de itens e essência. Escolha uma direção de pesquisa com base nas suas necessidades atuais e siga seus pré-requisitos para desenvolver as instalações necessárias.

## Tópicos

Esta categoria organiza os guias por tópico, com cada página de tópico diretamente sob Thaumcraft. Os guias focam em uma visão geral das mecânicas, usos das instalações, relações entre recursos e mudanças específicas do NH. O Thaumonomicon e o NEI fornecem instruções detalhadas de operação e receitas.

| Capítulo | Conteúdo Principal |
| --- | --- |
| [Básico de Thaumcraft](./thaumcraft_basics.md) | O Thaumonomicon, aspectos, nodos, Distorção, Vis, descontos de Vis e uma visão geral do mundo |
| [Aspectos, Análise e Pesquisa](./aspects_scanning_research.md) | O sistema de aspectos, condições de análise, pontos de pesquisa, notas de pesquisa e pré-requisitos |
| [Varinhas, Vis e Nodos](./wands_vis_nodes.md) | Fabricação e descontos de varinhas, fontes de Vis, tipos e cultivo de nodos, e fornecimento de Centi-Vis |
| [Alquimia e Essência](./alchemy_essentia.md) | Cadinhos e dispositivos de alquimia, produção e distribuição de essência, controle de poluição |
| [Fabricação por Infusão](./infusion_crafting.md) | Componentes do altar, recursos de receitas, estabilidade e integração com outros dispositivos |
| [Automação Mágica](./magic_automation.md) | Logística de itens, controle de inventário, dispositivos de fluidos, suporte à produção e usos de golens |
| [Distorção e Conhecimento Arcano](./warp_eldritch.md) | Gerenciamento de Distorção, pesquisa Eldritch, Abrindo o Olho e exploração das Terras Exteriores |
| [Thaumic Tinkerer](./thaumic_tinkerer.md) | Encantamento personalizado, reparo de durabilidade, plantações infundidas, fogo elemental e dispositivos KAMI |
| Addons e Integração com GT | Thaumic Energistics, outras instalações de addons e dispositivos mágicos e conexões de materiais do GT |

</Column>