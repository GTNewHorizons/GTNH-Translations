---
navigation:
  title: Cruzamento de Cultivos
  parent: crops.md
  icon: cropsnh:genericSeed
categories:
- crops
author: Skorched
date: 2026-05-20
---

# Cruzamento de Cultivos
Há apenas um limite de sementes que podem ser feitas apenas plantando uma semente vanilla em estacas de cultivo. Existem três formas principais de gerar outras sementes, e isso será abordado nesta seção. Para os métodos de cruzamento que ocorrem "no mundo", há uma chance de 50/50 de o cultivo [espalhar](spreading.md) ou cruzar (assumindo uma configuração de cruzamento válida)

## Cruzamento Determinístico
<FloatingImage src="../assets/crops/determine.png" displayWidth="128" wrap="square" align="left">
  <ImageAnnotation>
    Um exemplo de cruzamento determinístico
  </ImageAnnotation>
</FloatingImage>
O Cruzamento Determinístico é quando a semente desejada tem uma espécie de "receita". Nesse caso, basta configurar duas plantas maduras conforme exigido na receita e colocar estacas de cultivo duplas no centro com as condições de cultivo válidas para o cultivo desejado. Se houver um caso válido de cruzamento determinístico, a nova planta será sempre um cultivo espalhado de qualquer um dos pais ou o cultivo desejado. Mutações de pool não ocorrerão
<br clear="all">

## Cruzamento por Pool
<FloatingImage src="../assets/crops/pools.png" displayWidth="128" wrap="square" align="left">
  <ImageAnnotation>
    Um exemplo de Pool de Mutação de Cultivos
  </ImageAnnotation>
</FloatingImage>

Para a maioria dos cultivos, o cruzamento da semente base é feito através do <Color id="GREEN">Cruzamento por Pool</Color>. Ao pesquisar os usos de qualquer cultivo escaneado, a página mostrada aqui pode ser encontrada, exibindo todos os "pools" aos quais a semente pertence. Para que qualquer cultivo desejado seja gerado dessa forma, você deve ter dois pais maduros de dentro do mesmo pool que o cultivo desejado em cada lado e seguir os mesmos passos básicos de configuração do cruzamento determinístico. Esse costuma ser um método bem menos "preciso", pois sem o planejamento certo, o pool válido de cultivos de "saída" será maior do que apenas o cultivo que você deseja
<br clear="all">

## Máquina de Cruzamento de Cultivos
Para cultivos mais avançados, você deve usar uma <Color id="BLUE">Máquina de Cruzamento de Cultivos</Color> <ItemImage id="gregtech:gt.blockmachines:28025" />. Elas são totalmente determinísticas em suas saídas, mas têm uma chance de anular saídas dependendo do nível de tensão da máquina usada, começando em 40% de sucesso no LV e 100% em ZPM+.

Todas as receitas nas máquinas de cruzamento de cultivos exigem um conjunto de entradas (geralmente apenas duas sementes, mas podem ser mais) e uma quantidade de <Color id="GREEN">Fertilizante Enriquecido</Color>. A receita para isso pode ser um tanto enganosa, pois depende tanto do nível quanto dos atributos da semente de saída.

Como exemplo, digamos que estamos tentando produzir uma <Color id="RED">Semente de Bauxia</Color>. A receita informada no NEI é Semente de Galvania + Semente de Nickelback + Minério de Bauxita + <Color id="GREEN">7560L de Fertilizante Enriquecido</Color>.

A quantidade real de fertilizante pode variar bastante dependendo dos atributos da entrada, conforme mostrado abaixo:
- entradas 1/1/1: <Latex formula="\text{Fertilizante} = 6 \times 144 + (1 + 1 + 1) \times 72 = 1080L" />
- entradas 31/31/31: <Latex formula="\text{Fertilizante} = 6 \times 144 + (31 + 31 + 31) \times 72 = 7560L" />

Isso é particularmente importante quando você considera que, como exemplo, uma Máquina de Cruzamento de Cultivos MV só pode armazenar 6.400L em seu slot de fluido de entrada.

Por conta disso, pode ser necessário "reduzir os atributos" das sementes para esse fim específico