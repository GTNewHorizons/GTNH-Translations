---
item_ids:
- gregtech:gt.blockmachines:15546
navigation:
  title: Forno de Pirólise
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15546
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Forno de Pirólise
<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15546"/>
</GameScene>
O <Color id="GREEN">Forno de Pirólise (PO)</Color> é um multibloco de nível MV para queimar troncos em carvão vegetal com a opção de um subproduto fluido (ex.: gás de carvão, gás de madeira, vinagre de madeira, alcatrão de madeira, subprodutos de carvão vegetal). O <Color id="GREEN">Forno de Pirólise</Color> é uma melhoria direta do Forno de Coque básico <ItemImage id="gregtech:gt.blockmachines:236"/> porque funciona com eletricidade e pode fazer overclock com energia suficiente. Ele também ganha um bônus de velocidade que escala linearmente com o nível das bobinas de aquecimento. Os subprodutos fluidos são úteis para produzir compostos orgânicos como etileno, benzeno e tolueno. Embora mais lento inicialmente, o Forno de Pirólise é geralmente recomendado em relação ao Forno de Coque Avançado <ItemImage id="Railcraft:machine.alpha:12"/> porque escala melhor e os subprodutos fluidos são cruciais para a progressão. Ambos são substituídos pelo Forno de Coque Industrial <ItemImage id="gregtech:gt.blockmachines:15543"/> em EV. 
<br clear="all"/>

> [!NOTE]
> A única alteração neste multibloco é na própria estrutura

## Construção
O <Color id="GREEN">Forno de Pirólise</Color> possui um componente dividido por nível. As bobinas de aquecimento determinam a capacidade térmica da máquina e devem ser todas do mesmo nível para que a estrutura seja formada. A escotilha de energia, a escotilha de manutenção e o barramento/escotilha de saída podem substituir qualquer carcaça de forno de pirólise na camada inferior da estrutura. A escotilha de silenciador e o barramento/escotilha de entrada podem substituir qualquer carcaça de forno de pirólise na camada superior da estrutura. <Color id="RED">Escotilhas de Energia Multi-Ampere e a Laser</Color> não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking — de forma semelhante ao EBF e a quase todo multibloco do GregTech. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com o subcanal "coil" para especificar o nível das bobinas de aquecimento. 

### Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15546"/><ItemImage id="gregtech:gt.blockmachines:15546"/>
- 60-68 <ItemLink id="gregtech:gt.blockcasingsNH:2"/><ItemImage id="gregtech:gt.blockcasingsNH:2"/>
- 12 Bobina de Aquecimento (por nível) <ItemImage id="gregtech:gt.blockcasings5:11"/>
- 8 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>
- 4 <ItemLink id="gregtech:gt.blockcasings3:14"/><ItemImage id="gregtech:gt.blockcasings3:14"/>
- 2 <ItemLink id="gregtech:gt.blockframes:305"/><ItemImage id="gregtech:gt.blockframes:305"/>
- 1+ Escotilha de Energia (qualquer carcaça da camada inferior) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça da camada inferior) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça da camada superior) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça da camada superior) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça da camada superior) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça da camada inferior) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça da camada inferior) <ItemImage id="gregtech:gt.blockmachines:60" />

### Compartilhamento de Paredes
Os <Color id="GREEN">Fornos de Pirólise</Color> podem compartilhar cada um de seus lados para economizar carcaças, caixas de estrutura e barramentos/escotilhas. Isso inclui até metade das bobinas de aquecimento, conforme visto na imagem acima. Isso é altamente recomendado porque as bobinas de aquecimento são a parte mais cara da estrutura. 

## Uso
O <Color id="GREEN">Forno de Pirólise</Color> ganha um bônus de velocidade que escala linearmente com o nível de suas bobinas de aquecimento. Mais especificamente, a velocidade de processamento começa em 50% com bobinas de cuproníquel e aumenta em 50% a cada nível de bobina de aquecimento acima disso, conforme visto na tabela a seguir. A duração de uma receita com tempo base de processamento de 16 segundos e sem overclocks é fornecida como referência. O bônus de velocidade NÃO aumenta o consumo de energia do Forno de Pirólise, pois o EU/t permanece o mesmo. Em vez disso, ele na verdade reduz o EU total consumido porque a máquina funciona por menos tempo. 

| Bobina de Aquecimento | Velocidade | Exemplo | EU Total |
| --------------- | --------------- | --------------- | --------------- |
| Cuproníquel | 50% | 32,00s | 200% |
| Kanthal | 100% | 16,00s | 100% |
| Nicromo | 150% | 10,67s | 66,7% |
| Liga TPV | 200% | 8,00s | 50,0% |
| HSS-G | 250% | 6,40s | 40,0% |
| HSS-S | 300% | 5,33s | 33,3% |
| Naquadah | 350% | 4,57s | 28,6% |
| Liga de Naquadah | 400% | 4,00s | 25,0% |
| Trínio | 450% | 3,56s | 22,2% |
| Electro Fundido | 500% | 3,20s | 20,0% |
| Dracônio Desperto | 550% | 2,91s | 18,2% |
| Infinito | 600% | 2,67s | 16,7% |
| Hipogênio | 650% | 2,46s | 15,4% |
| Eterno | 700% | 2,29s | 14,3% |

O <Color id="GREEN">Forno de Pirólise</Color> é usado principalmente para queimar troncos em carvão vegetal com a opção de UM subproduto fluido — determinado pelo circuito programado no barramento de entrada ou no controlador. A escolha mais comum são os subprodutos de carvão vegetal, porque se decompõem em dimetilbenzeno, gás de madeira, vinagre de madeira e alcatrão de madeira em uma Torre de Destilação <ItemImage id="gregtech:gt.blockmachines:1126"/>. Outra escolha comum é o alcatrão de madeira para produzir nitrobenzeno de forma mais direta/eficiente. Há também a opção de usar 1.000L de gás nitrogênio a cada 16 troncos para dobrar a velocidade de processamento da máquina, o que também é determinado pelo circuito programado no barramento de entrada ou no controlador.