---
navigation:
  parent: ../tricks_example_index.md
  title: Um exemplo de "Rede Principal"
  icon: appliedenergistics2:tile.BlockController
---

# Um exemplo de "Rede Principal"

Muitas outras configurações fazem referência a uma "Rede Principal". Você também pode se perguntar como todos esses [dispositivos](../ae2_mechanics/devices.md) se integram para formar um sistema funcional. Eis um exemplo:

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="../assets/structures/small_base_network.snbt" />

  <BoxAnnotation color="#33dd33" min="3 1 5" max="7 7 9">
  Um grande conjunto de Interfaces ME e montadores oferece bastante espaço para padrões de fabricação.
  A disposição em estilo xadrez permite que as interfaces utilizem múltiplos montadores em paralelo, mantendo a estrutura compacta.
  Agrupamentos de 8 unidades impedem que os canais sejam roteados incorretamente.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="3 10 13" max="5 11 14">
  Na verdade, você não precisa de um controlador tão grande assim; todos aqueles designs com anéis e cubos enormes que você vê nas bases dos outros servem, basicamente, apenas para deixar o visual mais legal.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="3 12 13" max="4 13 14">
  Toda boa rede conta com uma célula de energia, para permitir um maior aporte de energia por *gametick* e suavizar flutuações de potência.
  </BoxAnnotation>
    
  <BoxAnnotation color="#33dd33" min="4 1 2" max="7 4 4">
  Provavelmente, você vai querer usar a fonte de energia de outro mod, seja um reator, um painel solar, um gerador ou qualquer outra coisa. As "Vibration Chambers" até que funcionam, mas o AE2 foi projetado para ser utilizado em um modpack, aproveitando o gerador de energia principal da sua base.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="3 1 15" max="8 3 16">
  Fachadas podem ser usadas para esconder coisas atrás de paredes.
  </BoxAnnotation>
  <BoxAnnotation color="#33dd33" min="3 3 15" max="5 10 16">
  Fachadas podem ser usadas para esconder coisas atrás de paredes.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="8 9 13" max="10 10 14">
  Você não precisa de tantos compartimentos de unidade e células para o seu armazenamento geral, o equivalente a 2 a 4 unidades, com células de 4k ou 16k, é quase sempre suficiente.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="6 9 13" max="7 11 14">
  Para armazenamento em massa, recomenda-se utilizar grandes células filtradas para itens específicos, em unidades separadas configuradas com uma prioridade mais alta.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="3 9 10" max="4 13 11.7">
  Reposição automática baseada em interface.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="2 10 6" max="5 12 9">
  A expansão lógica da configuração de automação de carregadores para múltiplos carregadores.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="2 9 2" max="5 10 5">
  Automação de processadores utilizando sub-redes de canalização para conectar os dispositivos de gravação.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="6 9 3" max="7 11 4">
  Automação de processamento utilizando sub-redes de tubulações para conectar os gravadores.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="8.2 9.2 7.2" max="8.8 10 7.8">
  O ponto de acesso sem fio fica no centro, pois seu alcance é esférico.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="10 1 14" max="15 5 16">
  Normalmente, você terá uma ou duas CPUs de processamento de grande porte para tarefas extensas, além de algumas menores para lidar com tarefas secundárias enquanto as CPUs maiores estiverem ocupadas.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="10 3 5" max="11 4 6">
  Às vezes, as sub-redes podem precisar de seu próprio controlador caso haja mais de 8 dispositivos (como, por exemplo, na distribuição para mais de 8 locais).
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="11 1 7" max="14 4 9">
  Farm de pedregulho.
  </BoxAnnotation>

  <BoxAnnotation color="#33dd33" min="12 1 10.3" max="14.7 3.7 12.7">
  Automação de lançamento na água.
  </BoxAnnotation>

  <IsometricCamera yaw="220" pitch="15" />
</GameScene>
