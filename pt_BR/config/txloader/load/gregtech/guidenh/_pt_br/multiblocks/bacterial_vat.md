---
item_ids:
- gregtech:gt.blockmachines:12712
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKAQ=="}
navigation:
  title: Bacterial Vat
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:12712
  position: -3001
---
# Bacterial Vat

<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:12712" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:12712" showIcon="left" /> (BV) é um multibloco de Nível HV para fermentar fluidos em massa.

As bactérias contidas dentro da cuba decompõem compostos orgânicos em algo novo, como a *Saccharomyces Escherichia* transformando suco de uva em vinho. A espécie de bactéria e, portanto, a receita, é determinada colocando uma placa de Petri com uma cultura dentro do bloco controlador da máquina.

O processo de fermentação em si está intimamente ligado à capacidade de suporte (carrying capacity) do ambiente, o que significa que a escotilha de saída deve permanecer o mais próximo possível de 50% da capacidade para máximo crescimento e produtividade.

Embora a BV seja obrigatória para a progressão em UV, o jogador pode posteriormente fabricar todos os fluidos necessários no [<ItemLink id="gregtech:gt.blockmachines:31151" showIcon="left" />](./quantum_force_transformer.md).

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | HV |
| Tamanho da Estrutura (CxLxA) | 5x5x4 |
| Energia | Regular |
| Overclocks | Imperfeitos |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção

### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:12712" />

<RecipesFor id="gregtech:gt.blockcasings4:1" />

A <ItemLink id="gregtech:gt.blockmachines:12713" showIcon="left" /> é dispensável e só é necessária para receitas que exigem radiação.

<RecipesFor id="gregtech:gt.blockmachines:12713" />

### Estrutura

A BV possui um componente escalonado por nível. O vidro determina o **nível máximo da receita, mas não o nível máximo da escotilha de energia**.

A BV pode ser girada ou espelhada.

Escotilhas de energia multi-amp e a laser não são suportadas, mas pode haver múltiplas escotilhas de energia regulares para overclocking.

Apenas uma escotilha de saída e uma escotilha de rádio (radio hatch) são permitidas.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:12712" showIcon="left" /> | 1, Centro inferior frontal |
| <ItemLink id="gregtech:gt.blockcasings4:1" showIcon="left" /> | 19-45, 1ª e 4ª camadas inteiras |
| <ItemImage id="bartworks:BW_TieredGlass" /><Color id="blue">Vidro</Color> Escalonado | 32, 2ª e 3ª camadas com centro oco |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Apenas Escotilhas Regulares permitidas</Tooltip> | 1+, Pode substituir qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Escotilha de Manutenção | 1+, Pode substituir qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Barramento de Entrada | 0+, Pode substituir qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Escotilha de Entrada | 1+, Pode substituir qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Barramento de Saída | 0+, Pode substituir qualquer revestimento |
| <ItemImage id="gregtech:gt.blockmachines:61" noTooltip />Escotilha de Saída | 1, Pode substituir qualquer revestimento |
| <ItemLink id="gregtech:gt.blockmachines:12713" showIcon="left" /> | 0-1, Pode substituir qualquer revestimento |

### Compartilhamento de Paredes (Wallsharing)

BVs podem compartilhar paredes em cada um de seus lados para economizar vidro, revestimentos e barramentos/escotilhas. Isso inclui tanto a escotilha de saída quanto a escotilha de rádio, o que ajuda a simplificar configurações de automação e economizar materiais radioativos. Se compartilhar entre quatro máquinas, uma escotilha pode ir em cima e a outra embaixo.

Nenhuma receita usa mais de 1A de energia, então é possível compartilhar uma escotilha de energia entre duas máquinas.

## Uso
As receitas da BV têm 4 Requisitos para funcionar: Nível do Vidro, Tensão, Cultura e Radioatividade.

Você pode verificar esses requisitos no NEI. Por exemplo, a receita abaixo exige:
- Nível de Vidro EV+
- Tensão HV+
- Exige pelo menos 83 sievert
- Exige <ItemImage id="bartworks:BioLabParts" nbt='tag:{Name:"Binni Bacteria"}' label="right" />

<RecipeFor id="NotEnoughItems:neiFluidDisplay:94" />

Observe que esta é uma receita HV, embora exija vidro de nível pelo menos EV para funcionar.

### Cultura
Todas as receitas da BV exigem uma placa de Petri específica com uma cultura dentro do bloco controlador. Placas de Petri são obtidas no [<ItemImage id="gregtech:gt.blockmachines:12699" noTooltip />Bio Lab](/singleblock/bio_lab.md), uma máquina de bloco único de Nível HV+ para todas as receitas relacionadas à biotecnologia.

Você pode consultar o guia do [<ItemImage id="gregtech:gt.blockmachines:12699" noTooltip />Bio Lab](/singleblock/bio_lab.md) para mais informações sobre como produzir uma placa de Petri com uma cultura.

### Escotilha de Rádio
Algumas espécies exóticas e alienígenas de bactérias exigem radiação para sobreviver, que é fornecida por meio de uma escotilha de rádio contendo hastes ou hastes longas de materiais radioativos.

Uma <ItemLink id="gregtech:gt.blockmachines:12713" showIcon="left" /> é semelhante a um barramento de entrada, exceto que consome itens continuamente, independentemente de uma receita estar rodando ou não. Felizmente, a escotilha de rádio pode ser desativada a qualquer momento com uma tampa de controlador de máquina.

O material radioativo dentro da escotilha de rádio determina a intensidade da radiação em sieverts (sv), mas o obturador de radiação integrado pode reduzir isso em uma quantidade personalizada. Não há benefício em reduzir os sieverts além de precisar ter uma quantidade exata para uma receita específica, já que materiais com sieverts altos geralmente têm vida útil mais curta.

Você pode controlar o obturador de radiação clicando no botão de chave de fenda<FloatingImage src="gregtech:textures/gui/overlay_button/screwdriver.png" wrap="inline" x={0} y={0} w={16} h={16} scaleX={4.0} scaleY={4.0} /> no canto superior esquerdo da interface da escotilha de rádio.

Materiais diferentes também têm vidas úteis diferentes, mas a maioria é bem curta. A tabela a seguir lista alguns dos muitos materiais radioativos por sua intensidade, vida útil e massa.

<Column width="380">
  | Material | Intensidade | Vida Útil | Massa |
  |----------|----------|-----------|------|
  | <ItemLink id="gregtech:gt.metaitem.01:23090" showIcon="left" /> | 83 sv | 198,80 s | 1 kg |
  | <ItemLink id="gregtech:gt.metaitem.02:22090" showIcon="left" /> | ^^ | 397,60 s | 2 kg |
  | <ItemLink id="gregtech:gt.metaitem.01:23096" showIcon="left" /> | 90 sv | 98,75 s | 1 kg |
  | <ItemLink id="gregtech:gt.metaitem.02:22096" showIcon="left" /> | ^^ | 197,50 s | 2 kg |
  | <ItemLink id="gregtech:gt.metaitem.01:23097" showIcon="left" /> | 92 sv | 80,850 s | 1 kg |
  | <ItemLink id="gregtech:gt.metaitem.01:23098" showIcon="left" /> | ^^ | ^^ | ^^ |
  | <ItemLink id="gregtech:gt.metaitem.02:22097" showIcon="left" /> | ^^ | 161,70 s | 2 kg |
  | <ItemLink id="gregtech:gt.metaitem.02:22098" showIcon="left" /> | ^^ | ^^ | ^^ |
  | <ItemLink id="gregtech:gt.metaitem.01:23100" showIcon="left" /> | 94 sv | 66,20 s | 1 kg |
  | <ItemLink id="gregtech:gt.metaitem.01:23101" showIcon="left" /> | ^^ | ^^ | ^^ |
  | <ItemLink id="gregtech:gt.metaitem.02:22100" showIcon="left" /> | ^^ | 132,40 s | 2 kg |
  | <ItemLink id="gregtech:gt.metaitem.02:22101" showIcon="left" /> | ^^ | ^^ | ^^ |
  | <ItemLink id="gregtech:gt.metaitem.01:23103" showIcon="left" /> | 95 sv | 59,90 s | 1 kg |
  | <ItemLink id="gregtech:gt.metaitem.02:22103" showIcon="left" /> | ^^ | 119,80 s | 2 kg |
  | <ItemLink id="gregtech:gt.metaitem.01:23324" showIcon="left" /> | 130 sv | 14,40 s | 1 kg |
  | <ItemLink id="gregtech:gt.metaitem.02:22324" showIcon="left" /> | ^^ | 28,80 s | 2 kg |
  | <ItemLink id="gregtech:gt.metaitem.01:23326" showIcon="left" /> | 140 sv | 10,65 s | 1 kg |
  | <ItemLink id="gregtech:gt.metaitem.02:22326" showIcon="left" /> | ^^ | 21,70 s | 2 kg |
  | <ItemLink id="gregtech:gt.metaitem.01:23327" showIcon="left" /> | 150 sv | 7,85 s | 1 kg |
  | <ItemLink id="gregtech:gt.metaitem.02:22327" showIcon="left" /> | ^^ | 15,70 s | 2 kg |
  {: widths="200, 60, 60, 60"}
</Column>

Você pode ativar o abafamento de som clicando no botão de som na interface da escotilha ou clicando com o botão direito na escotilha de rádio com um martelo.

### Taxa de Saída

A BV é um sistema fechado com uma capacidade de suporte (K) limitada para o crescimento das bactérias. Todos os sistemas fechados seguem uma curva populacional sigmoide, o que significa que a taxa de crescimento é inicialmente lenta devido a uma população inicial pequena, aumenta conforme a população cresce e depois diminui novamente à medida que os recursos finitos no ambiente se tornam um fator limitante. **O crescimento máximo em um sistema fechado ocorre em K/2**.

O tamanho da escotilha de saída na BV é equivalente à capacidade de suporte (K) da cultura bacteriana. Muito pouco crescimento ocorre quando a escotilha de saída está vazia ou quando a escotilha de saída está perto de encher. Idealmente, a escotilha de saída permanece o mais próximo possível de 50% da capacidade para máximo crescimento e produtividade. Mais especificamente, tanto os fluidos de entrada QUANTO os de saída são multiplicados em até x1.001 com base na proximidade da escotilha de saída em relação a K/2 ou metade da capacidade. Os ingredientes sólidos e a cultura não são afetados. O multiplicador (m) é calculado com a equação a seguir, onde Fill% é o nível atual de fluido em relação à capacidade máxima.

<Latex formula="m=\lceil -4,000\times(\text{Fill}\% - 0.5)^2\rceil + 1,001" />

Esta equação é quadrática para refletir a derivada da curva populacional sigmoide. O operador de teto (ceiling), no entanto, adiciona uma pequena margem ao redor de K/2 que arredonda para cima valores próximos ao multiplicador máximo, o que significa que a escotilha de saída não precisa estar perfeitamente a 50% da capacidade para atingir o ganho de x1.001. Escotilhas de saída maiores têm uma margem maior, mas inicialmente exigem mais fluido para atingir K/2. Recomenda-se começar com uma escotilha de saída bem pequena e avançar para tamanhos maiores conforme mais fluido de saída for obtido. A tabela a seguir lista as diferentes escotilhas de saída e seus limites para obter o multiplicador máximo (m) de x1.001. O gráfico representa visualmente a relação geral com base no percentual de preenchimento.

<Row>
  <Column width="310">
| Escotilha | Mínimo | K/2 | Máximo | Faixa |
| --- | --- | --- | --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:60" showIcon="left" scale="0.8"> ULV</ItemLink> | 3.874 L | 4.000 L | 4.126 L | 252 L |
| <ItemLink id="gregtech:gt.blockmachines:61" showIcon="left" scale="0.8"> LV</ItemLink> | 7.748 L | 8.000 L | 8.252 L | 504 L |
| <ItemLink id="gregtech:gt.blockmachines:62" showIcon="left" scale="0.8"> MV</ItemLink> | 15.495 L | 16.000 L | 16.505 L | 1.010 L |
| <ItemLink id="gregtech:gt.blockmachines:63" showIcon="left" scale="0.8"> HV</ItemLink> | 30.989 L | 32.000 L | 33.011 L | 2.022 L |
| <ItemLink id="gregtech:gt.blockmachines:64" showIcon="left" scale="0.8"> EV</ItemLink> | 61.977 L | 64.000 L | 66.023 L | 4.046 L |
| <ItemLink id="gregtech:gt.blockmachines:65" showIcon="left" scale="0.8"> IV</ItemLink> | 123.953 L | 128.000 L | 132.047 L | 8.094 L |
| <ItemLink id="gregtech:gt.blockmachines:66" showIcon="left" scale="0.8"> LuV</ItemLink> | 247.905 L | 256.000 L | 264.095 L | 16.190 L |
| <ItemLink id="gregtech:gt.blockmachines:67" showIcon="left" scale="0.8"> ZPM</ItemLink> | 495.810 L | 512.000 L | 528.190 L | 32.380 L |
| <ItemLink id="gregtech:gt.blockmachines:68" showIcon="left" scale="0.8"> UV</ItemLink> | 991.619 L | 1.024.000 L | 1.056.381 L | 64.762 L |
| <ItemLink id="gregtech:gt.blockmachines:69" showIcon="left" scale="0.8"> UHV</ItemLink> | 1.983.237 L | 2.048.000 L | 2.112.763 L | 129.526 L |
| <ItemLink id="gregtech:gt.blockmachines:12103" showIcon="left" scale="0.8"> UEV</ItemLink> | 3.966.474 L | 4.096.000 L | 4.225.526 L | 259.052 L |
| <ItemLink id="gregtech:gt.blockmachines:12104" showIcon="left" scale="0.8"> UIV</ItemLink> | 7.932.947 L | 8.192.000 L | 8.451.053 L | 518.106 L |
| <ItemLink id="gregtech:gt.blockmachines:12105" showIcon="left" scale="0.8"> UMV</ItemLink> | 15.865.893 L | 16.384.000 L | 16.902.107 L | 1.036.214 L |
| <ItemLink id="gregtech:gt.blockmachines:12106" showIcon="left" scale="0.8"> UXV</ItemLink> | 31.731.785 L | 32.768.000 L | 33.804.215 L | 2.072.430 L |
| <ItemLink id="gregtech:gt.blockmachines:12737" showIcon="left" scale="0.8"> Giant</ItemLink> | 48.418.862 L | 50.000.000 L | 51.581.138 L | 3.162.276 L |
{: widths="55, 85, 85, 85, 75"}
</Column>
<FunctionGraph xRange="0..100" xLabel="Preenchimento %" yLabel="Multiplicador" width="220">
  <Plot expr="(-4000 * (x/100 - 0.5)^2) + 1001" />
</FunctionGraph>
</Row>

Observe que o multiplicador (m) é calculado bem no início de uma receita. Isso é importante quando a BV está rodando continuamente, pois a saída da receita anterior entra no cálculo do multiplicador (m) da próxima. Idealmente, a faixa de produção ideal deve ser maior do que a quantidade de fluido de saída para garantir o multiplicador máximo.

## Referências
- [Wiki do GTNH - Bacterial Vat](https://wiki.gtnewhorizons.com/wiki/Bacterial_Vat)