---
navigation:
  title: Nerf no Cadinho Superlotado
  parent: magic.md
  icon: Thaumcraft:blockMetalDevice
categories:
- Magic Changes
date: 2026-06-10
---

O <ItemLink id="Thaumcraft:blockMetalDevice"/> <ItemImage id="Thaumcraft:blockMetalDevice"/> do Thaumcraft agora <Color id="RED">removerá essentia</Color> mais rapidamente quanto <Color id="RED">mais superlotado</Color> estiver. A partir de <Color id="BLUE">200</Color> de essentia total, ele agora perderá uma <Color id="RED">porcentagem da essentia total</Color>, com tendência a decompor aspectos compostos. Essa porcentagem aumenta lentamente até <Color id="RED">4,2%</Color> por segundo em <Color id="BLUE">1000</Color> de essentia total, 10x o limite suave original de <Color id="BLUE">100</Color>.

<FunctionGraph xMax="1200" width="380" title="Essentia Decomposta / s" xLabel="Essentia no Cadinho" yLabel="Essentia Decomposta / s">
  <Function expr="0.2" color="#4488FF" label="Decaimento sem transbordamento (0,2 / s)" domain="0..100"/>
  <Function expr="4.2" color="#44FF44" label="Decaimento de transbordamento original (4,2 / s)" domain="100..200"/>
  <Function expr="4.2 + 0.000042x^2" color="#FFFF22" label="Decaimento de transbordamento escalonado (4,2 + 0,000042x^2 / s)" domain="200..1000"/>
  <Function expr="4.2 + 0.042x" color="#FF2222" label="Decaimento máximo de transbordamento (4,2 + 0,042x / s)" domain="1000..1200"/>
</FunctionGraph>