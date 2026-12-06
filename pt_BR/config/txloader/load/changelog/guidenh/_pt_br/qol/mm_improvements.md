---
navigation:
  title: Melhorias no Manipulador de Matéria
  parent: qol.md
  icon: matter-manipulator:itemMatterManipulator3
categories:
- Quality Of Life
author: Skorched
date: 2026-05-16
---

# Melhorias no Manipulador de Matéria
Algumas mudanças bem-vindas foram feitas na forma como o <Color id="GREEN">Manipulador de Matéria (Matter Manipulator)</Color> <ItemImage id="matter-manipulator:itemMatterManipulator3" /> funciona! Elas estão descritas abaixo

# Opções Avançadas de Cópia (Smart Copy)
O menu radial de Copiar/Colar agora vem com um submenu de <Color id="BLUE">__Opções Avançadas__</Color> com três novos botões de alternância:
- __Vincular a Hubs Externos (MKII+)__: Ao copiar conectores sem fio vinculados a um hub _fora_ da região copiada, os conectores colados permanecerão vinculados a esse hub!
- __Auto-P2P em Interfaces (MKII+)__: Substitui interfaces ME por túneis P2P de Interface ME. A origem receberá um túnel do "lado de entrada", e a versão colada receberá o túnel do "lado de saída", com as frequências combinadas automaticamente. Os padrões permanecerão na origem, para que você possa replicar configurações de processamento que todas direcionam para esse único conjunto de padrões! (Isso também funciona com túneis P2P de Interface de Fluidos)
- __Auto-Proxy em CRIBs (MKIII)__: Substitui <Color id="RED">Barramentos de Entrada de Criação (Crafting Input Buses)</Color> na estrutura copiada por <Color id="BLUE">Proxies de Entrada de Criação (Crafting Input Proxies)</Color> vinculados de volta ao barramento original! Novamente, a vinculação é automática!

<FloatingImage src="../assets/qol/mm_smart.png" wrap="square" align="left" displayWidth="256">
  <ImageAnnotation>
    O novo menu de Smart Copy
  </ImageAnnotation>
</FloatingImage>
<br clear="all"/>
# Suporte a Blocos Decorativos
Para aqueles de vocês obcecados pelos seus Carpenter's Blocks, Project Red ou Forge Microblocks, o <Color id="GREEN">Manipulador de Matéria (Matter Manipulator)</Color> agora os suporta totalmente!

Copiar e colar esses blocos historicamente foi impossível de acertar direito, mas agora eles não apenas salvarão sua orientação, como também preservarão tampas decorativas!

## Suporte a Cabos do OpenComputers
O Modo de Cabo (Cable Mode) agora funciona com cabos do OpenComputers. Clique com o botão direito em um cabo para selecionar e, em seguida, comece a desenhar linhas, assim como com cabos do GregTech/Applied Energistics!