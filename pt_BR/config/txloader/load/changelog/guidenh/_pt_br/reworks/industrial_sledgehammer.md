---
item_ids:
- gregtech:gt.blockmachines:15555
navigation:
  title: Marreta Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15555
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---
# Marreta Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15555"/>
</GameScene>
A <Color id="GREEN">Marreta Industrial</Color> é um multibloco de nível IV para forjar metais em uma bigorna. A <Color id="GREEN">Marreta Industrial</Color> é uma melhoria direta do martelo de forja de bloco único e do Prensador a Vapor <ItemImage id="gregtech:gt.blockmachines:31083"/> porque opera a 200% de velocidade e oferece $$\text{Voltage Tier} \times \text{Solenoid Tier} \times 6$$ paralelos (máx. 1.080). 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):

## Construção
A <Color id="GREEN">Marreta Industrial</Color> possui um componente dividido por nível. As bobinas solenoides determinam o número total de paralelos. Barramentos/escotilhas podem substituir qualquer carcaça de forja em qualquer lugar da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "solenoid" para especificar o nível das bobinas solenoides. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15555"/><ItemImage id="gregtech:gt.blockmachines:15555"/>
- 10-29 <ItemLink id="miscutils:gtplusplus.blockcasings.5:6"/><ItemImage id="miscutils:gtplusplus.blockcasings.5:6"/>
- 20 <ItemLink id="bartworks:bw.werkstoffblockscasingadvanced.01:32100"/><ItemImage id="bartworks:bw.werkstoffblockscasingadvanced.01:32100"/>
- 3 Bobina Supercondutora de Solenoide (por Nível) <ItemImage id="gregtech:gt.blockcasings.cyclotron_coils:10"/>
- 2 <ItemLink id="gregtech:gt.blockcasings13:4"/><ItemImage id="gregtech:gt.blockcasings13:4"/>
- 1+ Escotilha de Energia (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
As <Color id="GREEN">Marretas Industriais</Color> podem compartilhar cada um de seus lados para economizar carcaças e barramentos/escotilhas. Nenhuma receita usa mais de 1A de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
A Marreta Industrial é uma melhoria direta do martelo de forja de bloco único e do Prensador a Vapor porque opera a 200% de velocidade e oferece $$\text{Voltage Tier} \times \text{Solenoid Tier} \times 6$$ paralelos