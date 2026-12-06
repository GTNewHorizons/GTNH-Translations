---
item_ids:
- gregtech:gt.blockmachines:15752
navigation:
  title: L.A.T.E.X.
  parent: multis.md
  icon: gregtech:gt.blockmachines:15752
categories:
- New Multiblocks
author: Skorched
date: 2026-05-25
---

# L.A.T.E.X.
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15752" />
</GameScene>
O <Color id="GREEN">Laminated Application and Thermal Enclosure eXpert (LATEX)</Color>, por mais longo que seja esse nome, é um multiblock de nível HV para revestir cabos (coating cables). O <Color id="GREEN">LATEX</Color> é uma melhoria direta em relação ao montador de bloco único (singleblock assembler) para revestimento de cabos, pois funciona a <Color id="GREEN">200%</Color> de velocidade, usa apenas <Color id="RED">85%</Color> do EU/t normalmente exigido e oferece <Color id="BLUE">8</Color> paralelos por nível de tensão (voltage tier). Há também um desconto cumulativo de 6.25% de borracha com base no nível das carcaças de cano de item (item pipe casings) e a oportunidade exclusiva de inserir uma singularidade elástica (elastic singularity) dentro do controlador para dobrar a quantidade de paralelos, ganhar mais 25% de desconto de borracha e desbloquear a capacidade de usar escotilhas de energia multi-ampere e a laser. 
<br clear="all"/>

## Construção:
O LATEX possui um componente por nível (tiered). As carcaças de cano de item determinam o desconto geral de borracha da máquina. Barramentos/escotilhas podem substituir qualquer carcaça em qualquer parte da estrutura. O vidro precisa ser por nível para a estrutura se formar, mas não tem efeito na operação da máquina. Escotilhas de energia multi-ampere e a laser não são suportadas a menos que haja uma singularidade elástica no controlador, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" /><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com os subcanais "item_pipe" e "glass" para especificar o nível desses componentes. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15752" /><ItemImage id="gregtech:gt.blockmachines:15752"/>
- 14-36 <ItemLink id="gregtech:gt.blockcasings8" /> <ItemImage id="gregtech:gt.blockcasings8"/>
- 32 Vidro por Nível (qualquer) <ItemImage id="bartworks:BW_GlasBlocks:15"/>
- 16 <ItemLink id="gregtech:gt.blockframes:649"/><ItemImage id="gregtech:gt.blockframes:649"/>
- 6 Carcaça de Cano de Item (Por Nível)<ItemImage id="gregtech:gt.blockcasings11:5"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40"/>
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90"/>
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70"/>
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50"/>
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80"/>
### Compartilhamento de Paredes (Wallsharing):
Os <Color id="GREEN">LATEXs</Color> podem compartilhar cada uma de suas laterais para economizar carcaças, vidros, caixas de estrutura (frameboxes) e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso:
O <Color id="GREEN">LATEX</Color> é uma melhoria direta em relação ao montador de bloco único para revestimento de cabos, pois funciona a 200% de velocidade, usa apenas 85% do EU/t normalmente exigido e oferece 8 paralelos por nível de tensão, como visto na tabela a seguir. Há também um desconto cumulativo de 6.25% de polímero de borracha com base no nível das Carcaças de Cano de Item. 

### Paralelos:
|  | LV | MV | HV | EV | IV | LuV | ZPM | UV | UHV | UEV | UIV | UMV | UXV | MAX | MAX+ |
| --------------- | --------------- | --------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |--------------- |
|  | 8 | 16 | 24 | 32 | 40 | 48 | 56 | 64 | 72 | 80 | 88 | 96 | 104 | 112 | 120 |
| ES | 16 | 32 | 48 | 64 | 80 | 96 | 112 | 128 | 144 | 160 | 176 | 192 | 208 | 224 | 240 |

> [!NOTE]
> "ES" aqui significa que há uma Singularidade Elástica (Elastic Singularity) no controlador

| Carcaça de Cano de Item   | Desconto de Borracha    |
|--------------- | --------------- |
| Estanho (Tin)   | 6.25%   |
| Latão (Brass)   | 12.50%   |
| Electrum   | 18.75%   |
| Platina (Platinum)   | 25.00%   |
| Ósmio (Osmium)   | 31.25%   |
| Quantium   | 37.50%   |
| Electrum Fundido (Fluxed Electrum)   | 43.75%   |
| Plutônio Negro (Black Plutonium)   | 50.00%   |


## Singularidade Elástica
Insira uma singularidade elástica no controlador do <Color id="GREEN">LATEX</Color> para dobrar a quantidade de paralelos, ganhar mais 25% de desconto de borracha e desbloquear a capacidade de usar escotilhas de energia multi-ampere e a laser. Isso representa um máximo de 240 paralelos e um desconto de 75% de polímero de borracha. A singularidade elástica em si é fabricada em uma Mesa de Criação Direcional (Dire Crafting Table), mas as cinco singularidades que a compõem são todas feitas no Compressor de Neutrônio (Neutronium Compressor) ou no Campo de Contenção de Buraco Negro Pseudoestável (Pseudostable Black Hole Containment Field). Isso significa que a melhoria não pode ser instalada até UV e não há como compartilhar a singularidade entre máquinas. O custo de cada singularidade está listado abaixo (113,771,520L cada).

- Singularidade de Borracha (Rubber Singularity) - 12,345 chapas superdensas de borracha (superdense rubber sheets) ou 790,080 chapas individuais de borracha.
- Singularidade de Borracha de Silicone (Silicone Rubber Singularity) - 12,345 chapas superdensas de borracha de silicone ou 790,080 chapas individuais de borracha de silicone.
- Singularidade de Cloreto de Polivinila (Polyvinyl Chloride Singularity) - 12,345 chapas superdensas de cloreto de polivinila ou 790,080 chapas individuais de cloreto de polivinila.
- Singularidade de Borracha de Estireno-Butadieno (Styrene Butadiene Rubber Singularity) - 12,345 chapas superdensas de borracha de estireno-butadieno ou 790,080 chapas individuais de borracha de estireno-butadieno.
- Singularidade de Sulfeto de Polifenileno (Polyphenylene Sulfide Singularity) - 12,345 chapas superdensas de sulfeto de polifenileno ou 790,080 chapas individuais de sulfeto de polifenileno.