---
navigation:
  title: Mudanças no Terminal de Interfaces
  parent: ae2.md
  icon: appliedenergistics2:item.ItemMultiPart:480
categories:
- Applied Energistics 2
author: Skorched
date: 2026-05-27
---

# Mudanças no Terminal de Interfaces
Gerenciar uma grande rede ME com dezenas de interfaces sempre foi meio que um jogo de adivinhação. Tudo parece idêntico, e a bagunça é quase inevitável. Para combater isso, foram feitas as seguintes alterações:
- __Ícones de Bloco nos cabeçalhos de seção__: Cada grupo de interfaces agora exibe um pequeno ícone do bloco de interface real, para que você possa diferenciar entre Interfaces Normais <ItemImage id="appliedenergistics2:tile.BlockInterface"/> e Interfaces Duplas <ItemImage id="ae2fc:fluid_interface"/> de relance.
- __Dicas de Prioridade__: Passe o cursor sobre o ícone da interface para ver o nome do bloco, a prioridade atual e quantas interfaces existem nesse grupo
- __Destaque de Padrão de Tipo Errado__: Se você colocar acidentalmente um padrão de fluido em uma Interface ME normal, o slot acende em vermelho tanto na GUI da Interface ME quanto no Terminal de Interfaces
- __Ocultar Interfaces do Terminal__: Alt + Clique no botão de destaque em qualquer entrada de interface para alternar a visibilidade dela. Assim como na forma anterior de ocultá-las, elas continuam conectadas à sua rede, apenas ocultas da bagunça!
- __Alternar Exibir Ocultos__: Um novo botão na barra lateral permite revelar todas as interfaces ocultas de uma vez, para que você possa gerenciá-las sem ir a cada uma individualmente
- __Circuitos Fantasmas e Não-Consumíveis__: Máquinas GT e Barramentos/Buffers de Entrada de Fabricação agora incluem suas configurações de receita no nome do terminal da seguinte forma: <Color id="GREEN">_Nome da Máquina_ [24] {Forma de Extrusora (Haste)}</Color>. Isso é totalmente configurável em `config/GregTech/Machines`