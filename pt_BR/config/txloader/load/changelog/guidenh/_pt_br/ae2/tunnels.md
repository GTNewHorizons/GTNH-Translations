---
item_ids:
- appliedenergistics2:item.ItemTunnelPattern
navigation:
  title: Padrões de Túnel
  parent: ae2.md
  icon: appliedenergistics2:item.ItemTunnelPattern
categories:
- Applied Energistics 2
author: Skorched
date: 2026-05-27
---

# Padrões de Túnel
Cansado de atualizar placas de circuito ou gás protetor do EBF em todos os seus padrões quando consegue uma melhoria? Há uma nova maneira de lidar com isso chegando na 2.9:

## Padrões de Túnel do AE2!

Os <Color id="GREEN">Padrões de Túnel</Color> são um novo tipo de padrão **somente de entrada**. Eles foram projetados para reduzir a repetição e manter configurações com grande quantidade de padrões mais fáceis de gerenciar. Quando você codifica um padrão de processamento com entradas, mas sem saídas, ele se torna um Padrão de Túnel. Cada um recebe um ID exclusivo para que possa ser referenciado de forma confiável.

Eles podem ser usados como blocos de construção modulares de padrões ao colocar um <Color id="GREEN">Padrão de Túnel</Color> nas __entradas de outro padrão__. Durante a fabricação, se o seu sistema ME encontrar um Padrão de Túnel nas entradas de um padrão, ele procura pelo Padrão de Túnel nas Interfaces ME da sua rede e __adiciona suas entradas à receita atual__. Se o padrão não for encontrado, ele recorre ao próprio item do Padrão de Túnel.

Você também pode __encadear__ Padrões de Túnel: é possível definir uma mistura de quantos Padrões de Túnel e ingredientes comuns desejar como entradas para outro Padrão de Túnel. Isso permite definir __grupos de entradas reutilizáveis__ que podem ser compartilhados entre várias receitas e facilmente modificados depois. Você pode renomear ou modificar livremente os ingredientes do Padrão de Túnel sem precisar alterar <u>__nenhum__</u> dos padrões que fazem referência a ele!

Um ótimo exemplo de como usar esse recurso é incluí-lo para adicionar vidros por nível, bobinas ou conjuntos completos de escotilhas e barramentos de entrada/saída em receitas de pseudofabricação de multiblocos, ou para incluir gases nobres em fabricações do EBF. Mais casos de uso ainda estão sendo descobertos!