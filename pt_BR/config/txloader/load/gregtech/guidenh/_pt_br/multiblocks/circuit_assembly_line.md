---
item_ids:
- gregtech:gt.blockmachines:12735
- bartworks:gt.bwMetaGeneratedItem0:2
- bartworks:gt.bwMetaGeneratedItem0:3
- bartworks:gt.bwMetaGeneratedItem0:4
- bartworks:gt.bwMetaGeneratedItem0:5
- bartworks:gt.bwMetaGeneratedItem0:6
- bartworks:gt.bwMetaGeneratedItem0:7
- bartworks:gt.bwMetaGeneratedItem0:8
- bartworks:gt.bwMetaGeneratedItem0:9
- bartworks:gt.bwMetaGeneratedItem0:11
- bartworks:gt.bwMetaGeneratedItem0:12
- bartworks:gt.bwMetaGeneratedItem0:13
- bartworks:gt.bwMetaGeneratedItem0:14
- bartworks:gt.bwMetaGeneratedItem0:15
- bartworks:gt.bwMetaGeneratedItem0:16
- bartworks:gt.bwMetaGeneratedItem0:17
- bartworks:gt.bwMetaGeneratedItem0:18
- bartworks:gt.bwMetaGeneratedItem0:19
- bartworks:gt.bwMetaGeneratedItem0:20
- bartworks:gt.bwMetaGeneratedItem0:21
- bartworks:gt.bwMetaGeneratedItem0:22
- bartworks:gt.bwMetaGeneratedItem0:23
- bartworks:gt.bwMetaGeneratedItem0:24
- bartworks:gt.bwMetaGeneratedItem0:25
- bartworks:gt.bwMetaGeneratedItem0:26
- bartworks:gt.bwMetaGeneratedItem0:27
- bartworks:gt.bwMetaGeneratedItem0:28
- bartworks:gt.bwMetaGeneratedItem0:29
- bartworks:gt.bwMetaGeneratedItem0:30
- bartworks:gt.bwMetaGeneratedItem0:31
- bartworks:gt.bwMetaGeneratedItem0:32
- bartworks:gt.bwMetaGeneratedItem0:33
- bartworks:gt.bwMetaGeneratedItem0:34
- bartworks:gt.bwMetaGeneratedItem0:35
- bartworks:gt.bwMetaGeneratedItem0:36
- bartworks:gt.bwMetaGeneratedItem0:37
- bartworks:gt.bwMetaGeneratedItem0:38
- bartworks:gt.bwMetaGeneratedItem0:39
- bartworks:gt.bwMetaGeneratedItem0:40
bindings:
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKKQ=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKKA=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKLQ=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKLA=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKKw=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKLg=="}
- {type: "betterquesting", id: "AAAAAAAAAAAAAAAAAAAKKg=="}
navigation:
  title: Circuit Assembly Line
  parent: ./multiblocks_index.md
  icon: gregtech:gt.blockmachines:12735
  position: -6001
---
# Circuit Assembly Line
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:12735" />
</GameScene>

A <ItemLink id="gregtech:gt.blockmachines:12735" showIcon="left" />(CAL) é um multibloco de Nível LuV especializado na montagem de circuitos. 

A CAL é uma melhoria direta em relação ao Circuit Assembler monobloco, pois executa overclocks perfeitos e receitas em lote que custam em média 1/6 do valor para circuitos crystal, wetware, bioware e optical. No entanto, a CAL é construída como uma série de fatias (slices), semelhante à [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md) comum, e as entradas devem ser inseridas na ordem exata em que aparecem no NEI. 

A CAL também deve ser gravada (imprinted) permanentemente com um tipo específico de circuito, o que significa que não pode processar nada além daquilo; não há configuração universal e não existem data sticks/hatches. 

A CAL possui um modo alternativo de Circuit Assembler que permite fabricar receitas normais de Circuit Assembler sem inserir entradas em uma ordem específica ou distribuídas entre as diferentes fatias, embora só consiga processar receitas de nível $$\text{Nível da Energy Hatch}-1$$.

A CAL é substituída pelo [<ItemLink id="gregtech:gt.blockmachines:9500" showIcon="left" />](./nanochip_assembly_complex.md) em UEV.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | LuV |
| Tamanho da Estrutura (CxLxA) | 3x2-7x3 |
| Energia | Regular |
| Overclocks | Perfeito |
| Manutenção | Exige Manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação

<RecipesFor id="gregtech:gt.blockmachines:12735" handlerId="gt.recipe.fakeAssemblylineProcess"  />

<RecipesFor id="gregtech:gt.blockcasings3:10" />

<RecipesFor id="gregtech:gt.blockcasings2" handlerBlacklist="codechicken.nei.recipe.ShapelessRecipeHandler" />

<RecipesFor id="gregtech:gt.blockcasings2:5" />

### Estrutura
A CAL é construída como uma série de fatias (slices) com um Input Bus no centro inferior de cada uma.  
Cada fatia só pode ter 1 tipo de item quando a CAL opera no modo Circuit Assembly Line. Por esse motivo, a CAL precisa de tantas fatias quantos tipos de itens a receita tiver para processar uma receita de CAL.  
Por exemplo, o crystal processor tem seis entradas sólidas e, portanto, precisa de sete fatias para ser fabricado (a última é para o Output Bus).

Se a CAL operar no modo Circuit Assembler, essa restrição não se aplica, mas a CAL precisa ter **pelo menos 5 fatias de comprimento para operar**.

A CAL pode ser girada ou espelhada. A fatia com o controlador é sempre a frente e, portanto, o local da primeira entrada. 

O vidro precisa ser apenas EV+ e não tem efeito sobre o funcionamento da máquina. 

Escotilhas de energia multi-amp e a laser não são suportadas e só pode haver **UMA** escotilha de energia regular. Diferente da Assembly Line comum, o Output Bus deve ficar no centro inferior da última fatia. 

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura com o subcanal "glass" para especificar o nível do vidro e o tamanho da pilha do projetor para especificar o comprimento da máquina, até o máximo de sete blocos de comprimento.

#### Estrutura Base (Requisitos mínimos)
| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:12735" showIcon="left" /> | 1, Primeira fatia, 3ª camada |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer Vidro Escalonado (Tiered Glass) | 4, Ambos os lados da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 4, 3ª camada |
| <ItemLink id="gregtech:gt.blockcasings2" showIcon="left" /> | 0-3, Ambos os lados da 1ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:5" showIcon="left" /> | 2, Centro da 2ª camada |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Energy Hatch">Apenas Escotilhas Regulares permitidas</Tooltip> | 1, Qualquer Revestimento da 3ª camada |
| <ItemImage id="gregtech:gt.blockmachines:90" noTooltip />Maintenance Hatch | 1+, Quaisquer revestimentos laterais da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Input Bus | 1, Centro da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Input Hatch | 0+, Quaisquer revestimentos laterais da 1ª camada |
| <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Output Bus | 1, Centro da 1ª camada, na última fatia |

#### Cada Fatia Adicional

<GameScene interactive={true} wrap="square" align="right" width="170" height="130">
  <Block id="gregtech:gt.blockmachines:71" />
  <Block id="gregtech:gt.blockcasings2" x="-1"/>
  <Block id="gregtech:gt.blockcasings2" x="1"/>
  <Block id="gregtech:gt.blockcasings2:5" y="1" />
  <Block id="gregtech:gt.blockglass1:10" y="1" x="-1" />
  <Block id="gregtech:gt.blockglass1:10" y="1" x="1" />
  <Block id="gregtech:gt.blockcasings3:10" y="2" />
  <Block id="gregtech:gt.blockcasings3:10" y="2" x="-1" />
  <Block id="gregtech:gt.blockcasings3:10" y="2" x="1" />
</GameScene>

Cada fatia adicional (1 de comprimento) exige estes blocos:

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemImage id="bartworks:BW_TieredGlass" />Qualquer Vidro Escalonado (Tiered Glass) | 2, Ambos os lados da 2ª camada |
| <ItemLink id="gregtech:gt.blockcasings3:10" showIcon="left" /> | 3, 3ª camada |
| <ItemLink id="gregtech:gt.blockcasings2" showIcon="left" /> | 0-2, Ambos os lados da 1ª camada |
| <ItemLink id="gregtech:gt.blockcasings2:5" showIcon="left" /> | 1, Centro da 2ª camada |
| <ItemImage id="gregtech:gt.blockmachines:71" noTooltip />Input Bus | 1, Centro da 1ª camada |

Note que o <ItemImage id="gregtech:gt.blockmachines:81" noTooltip />Output Bus deve ser movido para a última fatia quando você estender as fatias da CAL.

### Compartilhamento de Paredes (Wallsharing)
<GameScene interactive={true} wrap="square" align="right" width="220" height="200" rotateY="315" rotateX="30" >
  <ImportStructure src="/assets/structures/cal_wallshare.snbt" />
</GameScene>

As CALs podem compartilhar paredes em cada um de seus lados para economizar revestimentos, vidro e barramentos/escotilhas. 

Toda receita (exceto receitas de mainframe) consome 0,5A de energia ou menos, o que significa que uma escotilha de energia pode ser compartilhada entre quatro CALs ao mesmo tempo. Receitas de mainframe consomem quase 1A de energia, então verifique a amperagem ao compartilhar a mesma escotilha de energia. 

Clique com o botão direito nos barramentos/escotilhas ME com alicates de corte (wire cutters) para permitir conexões de qualquer lado e compartilhar paredes entre até oito máquinas simultaneamente. O exemplo à direita mostra quatro CALs compartilhando paredes com barramentos/escotilhas de entrada ME conectados, mas outro conjunto de quatro pode ser construído diretamente em cima sem nenhum barramento/escotilha adicional.

## Uso
A Circuit Assembly Line pode operar em 2 modos: Circuit Assembly Line e Circuit Assembler.

### Modo Circuit Assembler
No modo Circuit Assembler, a CAL funciona como um [Circuit Assembler](/singleblock/circuit_assembler.md) normal.  
Ela não tem nenhum benefício de velocidade em comparação ao monobloco; no entanto, a CAL pode processar receitas de [<ItemLink id="gregtech:gt.blockmachines:1172" showIcon="left">Cleanroom</ItemLink>](./cleanroom.md), executar overclocks perfeitos e rodar receitas de níveis mais altos apenas atualizando sua escotilha, sem construir novas máquinas monobloco. 

No modo Circuit Assembler, apenas receitas de nível $$\text{Nível da Escotilha} - 1$$ podem ser processadas, portanto pelo menos uma máquina monobloco ainda é necessária para progredir entre os níveis (semelhante ao [<ItemLink id="gregtech:gt.blockmachines:32018" showIcon="left" />](./precise_auto_assembler_mt_3662.md) - nenhum dos dois suporta tier skipping).

Você pode usar Separação de Entrada (Input Separation)<FloatingImage src="gregtech:textures/gui/overlay_button/input_separation_on.png" wrap="inline" x={0} y={0} w={16} h={16} scaleX={3.0} scaleY={3.0} /> para fazer uma única CAL processar múltiplas receitas com circuitos programados diferentes.  
Isso torna o modo Circuit Assembler adequado para montar vários componentes de armazenamento do AE2, componentes de OpenComputers, Forestry Electron Tubes para abelhas/árvores e até alguns componentes de dados do GT, como <ItemLink id="gregtech:gt.metaitem.01:32708" showIcon="left" />.

### Modo Circuit Assembly Line
No modo Circuit Assembly Line, a CAL funciona de forma semelhante à [<ItemLink id="gregtech:gt.blockmachines:1170" showIcon="left" />](./assembly_line.md). Para processar receitas de CAL, todos os itens devem ser inseridos na ordem exata em que aparecem no NEI.

A CAL também deve ser gravada (imprinted) permanentemente com um tipo específico de circuito, o que significa que não pode processar nada além daquilo; não há configuração universal e não existem data sticks/hatches. Reconstruir a máquina também não redefinirá seu comportamento gravado.  
Insira um Circuit Imprint no controlador para gravar uma CAL; alternativamente, você pode fabricar um controlador gravado com um controlador em branco e um Circuit Imprint.

Variantes diferentes do mesmo nível de circuito (ex.: <ItemLink id="gregtech:gt.metaitem.03:32087" showIcon="left" /> e <ItemLink id="gregtech:gt.metaitem.03:32096" showIcon="left" />) não são iguais e exigem imprints diferentes. Mas não há problema em usar a mesma CAL gravada com receitas diferentes - por exemplo, a receita de diodo SMD e a receita de diodo SMD Avançado do Quantum Supercomputer podem ser processadas na mesma CAL.


Fabricar circuit imprints exige alguns materiais raros, listados abaixo.

> [!NOTE]
> Pressione <KeyBind action="nei.options.keys.recipe.recipe" /> para verificar as fontes de obtenção e receitas de cada item.

<br>{/* Para adicionar espaço entre o aviso e a lista - sem isso o aviso ficará colado à lista abaixo */}

1. <ItemLink id="bartworks:gt.bwMetaGeneratedgem:35" showIcon="left" scale="0.7" /> : Material para fabricar <ItemLink id="bartworks:gt.bwMetaGeneratedgemExquisite:35" showIcon="left" /> e <ItemLink id="bartworks:gt.bwMetaGenerateddust:36" showIcon="left" />.  
  Mais comumente obtido por meio de meteoros do Blood Magic usando <ItemLink id="gregtech:gt.blockmachines:406" showIcon="left" /> como catalisador, ou fundindo quartzite e amethyst juntos em um [<ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" />](./electric_blast_furnace.md) para fazer gemas imperfeitas (flawed gems). A qualidade das gemas imperfeitas pode ser aumentada usando [<ItemImage id="gregtech:gt.blockmachines:594" noTooltip />Laser Engravers EV+](/singleblock/laser_engraver.md) ou [<ItemLink id="gregtech:gt.blockmachines:1001" showIcon="left" />](./implosion_compressor.md) - apenas note que você também precisa da versão em pó (dust) para criar Magneto Resonatic Dust.
1. <ItemLink id="bartworks:gt.bwMetaGenerateddust:4" showIcon="left" /> : Material para fabricar <ItemLink id="bartworks:gt.bwMetaGenerateddust:36" showIcon="left" />.  
  <ItemLink id="bartworks:gt.bwMetaGeneratedgemFlawed:4" showIcon="left" /> pode ser obtida fundindo <ItemLink id="bartworks:gt.bwMetaGenerateddust:3" showIcon="left" /> com <ItemLink id="bartworks:gt.bwMetaGenerateddust:6" showIcon="left" /> em um [<ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" />](./electric_blast_furnace.md). Yttrium Oxide não é consumido nesse processo.  
1. <ItemLink id="gregtech:gt.metaitem.01:2059" showIcon="left" /> : Material para fabricar <ItemLink id="bartworks:gt.bwMetaGenerateddust:36" showIcon="left" />.  
  <ItemLink id="gregtech:gt.metaitem.01:9059" showIcon="left" /> pode ser obtida fundindo minério de chumbo triturado (crushed lead ore) em um [<ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" />](./electric_blast_furnace.md). Você também pode obter a dust diretamente eletrolisando <ItemLink id="miscutils:itemDustAlburnite" showIcon="left" />, que pode ser obtida no veio de minério de cerite na dimensão [<ItemLink id="gtneioreplugin:blockDimensionDisplay_Eg" showIcon="left" />](/dimensions/toxic_overglades.md).

## Referências
- [Wiki do GTNH : Circuit Assembly Line](https://wiki.gtnewhorizons.com/wiki/Circuit_Assembly_Line)