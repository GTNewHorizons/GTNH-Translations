---
item_ids:
- gregtech:gt.blockmachines:15543
navigation:
  title: Forno de Coque Industrial
  parent: reworks.md
  icon: gregtech:gt.blockmachines:15543
categories:
- Structure Reworks
author: Skorched
date: 2026-05-27
---

# Forno de Coque Industrial

<GameScene wrap="square" align="right">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15543"/>
</GameScene>
O <Color id="GREEN" >Forno de Coque Industrial (ICO)</Color> é um multibloco de nível EV para queimar troncos em massa transformando-os em carvão vegetal e um subproduto fluido (gás de carvão, gás de madeira, vinagre de madeira, alcatrão de madeira ou subprodutos de carvão vegetal). Os subprodutos fluidos são úteis para produzir compostos orgânicos como etileno, benzeno e tolueno. O <Color id="GREEN">ICO</Color> é uma melhoria direta do Forno de Pirólise <ItemImage id="gregtech:gt.blockmachines:15546"/> e do Forno de Coque Avançado <ItemImage id="Railcraft:machine.alpha:12"/> porque ganha um desconto de energia de <Color id="RED">2%</Color> por nível de bobina de aquecimento (multiplicativo) e oferece <Color id="BLUE">32</Color> paralelos mais <Color id="BLUE">16</Color> por fatia adicional adicionada à estrutura. As fatias adicionais são limitadas a 15 (16 no total, incluindo a estrutura base) para todos os níveis de bobina de aquecimento, exceto eterno, que não tem limite. O <Color id="GREEN">ICO</Color> também desbloqueia a capacidade de usar uma <Color id="GREEN">Escotilha de Energia Multi-Ampere</Color> com bobinas de aquecimento de infinito ou superiores. 

<br clear="all"/>

> [!NOTE]
> As seguintes alterações foram feitas no multibloco (além da estrutura):
> - "Arquitetura de Fatias": O ICO agora pode ter "fatias" adicionais, cada uma concedendo +8/16 paralelos dependendo do nível da estrutura (máx. 15 fatias, bobinas eternas desbloqueiam fatias ilimitadas)
> - Suporte Multi-Ampere: Usar Bobinas de Infinito ou superiores desbloqueia o uso de Escotilhas Multi-Ampere únicas!
> - Economia de EU: Em vez de -4% de EU/t por Nível de Voltagem, agora usa -2% de EU/t por Bobina de Aquecimento (multiplicativo)

## Construção
O <Color id="GREEN">ICO</Color> possui dois componentes divididos por nível. As carcaças de forno de coque determinam tanto o número base de paralelos quanto o número adicional de paralelos por fatia. As bobinas de aquecimento determinam o desconto de energia da máquina. Barramentos/escotilhas podem substituir qualquer carcaça estrutural de forno de coque na estrutura base — NÃO nas fatias adicionais. Escotilhas de energia a laser não são suportadas, mas pode haver várias escotilhas de energia comuns para overclocking ou uma escotilha de energia multi-ampere se as bobinas de aquecimento forem de infinito ou superiores. Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger"/><ItemImage id="structurelib:item.structurelib.constructableTrigger"/> para visualizar/construir a estrutura com os subcanais "coke_oven_casing" e "coil" para especificar o nível desses componentes e o subcanal "length" para especificar o número total de fatias. 

### A Estrutura Base Requer:
- 1 <ItemLink id="gregtech:gt.blockmachines:15543"/><ItemImage id="gregtech:gt.blockmachines:15543"/>
- 35-48 <ItemLink id="miscutils:miscutils.blockcasings:1"/><ItemImage id="miscutils:miscutils.blockcasings:1"/>
- 10 <ItemLink id="gregtech:gt.blockframes:305"/><ItemImage id="gregtech:gt.blockframes:305"/>
- 8 Bobina de Aquecimento (por Nível) <ItemImage id="gregtech:gt.blockcasings5:3"/>
- 8 Carcaça de Forno de Coque Resistente/à Prova de Calor <ItemImage id="miscutils:miscutils.blockcasings:2"/> / <ItemImage id="miscutils:miscutils.blockcasings:3"/>
- 1+ Escotilha de Energia (qualquer carcaça estrutural) <ItemImage id="gregtech:gt.blockmachines:40" />
- 1 Escotilha de Manutenção (qualquer carcaça estrutural) <ItemImage id="gregtech:gt.blockmachines:90" />
- 1 Escotilha de Silenciador (qualquer carcaça estrutural) <ItemImage id="gregtech:gt.blockmachines:91" />
- 0+ Barramento de Entrada (qualquer carcaça estrutural) <ItemImage id="gregtech:gt.blockmachines:70" />
- 0+ Escotilha de Entrada (qualquer carcaça estrutural) <ItemImage id="gregtech:gt.blockmachines:50" />
- 0+ Barramento de Saída (qualquer carcaça estrutural) <ItemImage id="gregtech:gt.blockmachines:80" />
- 0+ Escotilha de Saída (qualquer carcaça estrutural) <ItemImage id="gregtech:gt.blockmachines:60" />

### Cada Fatia Adicional Requer:
- 19 <ItemLink id="miscutils:miscutils.blockcasings:1"/><ItemImage id="miscutils:miscutils.blockcasings:1"/>
- 10 <ItemLink id="gregtech:gt.blockframes:305"/><ItemImage id="gregtech:gt.blockframes:305"/>
- 8 Bobina de Aquecimento (por Nível) <ItemImage id="gregtech:gt.blockcasings5:3"/>
- 5 Carcaça de Forno de Coque Resistente/à Prova de Calor <ItemImage id="miscutils:miscutils.blockcasings:2"/> / <ItemImage id="miscutils:miscutils.blockcasings:3"/>
- 3 <ItemLink id="gregtech:gt.blockcasings2:13"/><ItemImage id="gregtech:gt.blockcasings2:13"/>

### Compartilhamento de Paredes
Os <Color id="GREEN">ICOs</Color> podem compartilhar quase toda a sua estrutura com outro na extremidade oposta e invertido horizontalmente. Isso é altamente recomendado porque economiza uma quantidade incrível de carcaças, caixas de estrutura e bobinas de aquecimento — a segunda máquina sai praticamente de graça. No entanto, barramentos/escotilhas são limitados à estrutura base e, portanto, não podem ser compartilhados nessa configuração. Nenhuma receita usa mais de 1A de energia, independentemente do desconto de energia, então é possível compartilhar <u>__uma__</u> escotilha de energia entre <u>__duas__</u> máquinas. 

## Uso
O <Color id="GREEN">ICO</Color> é uma melhoria direta do Forno de Pirólise e do Forno de Coque Avançado porque ganha um desconto de energia de 2% por nível de bobina de aquecimento (multiplicativo) e oferece 32 paralelos mais 16 por fatia adicional adicionada à estrutura, conforme visto nas tabelas a seguir. As fatias adicionais são limitadas a 15 (16 no total, incluindo a estrutura base) para todos os níveis de bobina de aquecimento, exceto eterno, que não tem limite. 

O <Color id="GREEN">ICO</Color> é usado principalmente para queimar troncos em carvão vegetal com a opção de UM subproduto fluido — determinado pelo circuito programado no barramento de entrada ou no controlador. A escolha mais comum são os subprodutos de carvão vegetal, porque se decompõem em dimetilbenzeno, gás de madeira, vinagre de madeira e alcatrão de madeira em uma Torre de Destilação <ItemImage id="gregtech:gt.blockmachines:1126"/>. Outra escolha comum é o alcatrão de madeira para produzir nitrobenzeno de forma mais direta/eficiente. Há também a opção de usar 250L de gás nitrogênio a cada 4 troncos para dobrar a velocidade de processamento da máquina, o que também é determinado pelo circuito programado no barramento de entrada ou no controlador.