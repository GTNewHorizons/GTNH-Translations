---
navigation:
  parent: ../tricks_example_index.md
  title: Esvaziador de Balde
  icon: minecraft:bucket
---

# Esvaziador de Balde

Veja também [Preenchedor de Balde](bucket_filler.md).

Observe que, como isso usa uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />, o objetivo é integrar na sua configuração de [autocriação](../ae2_mechanics/autocrafting.md).

Às vezes, a vida não ajuda e você precisa do fluido em si, mas só consegue produzi-lo em um balde. Às vezes uma máquina faz isso por você (como o Transpositor de Fluidos do Thermal Expansion), mas nem sempre você terá um mod que faça isso de forma prática. Felizmente, o Minecraft vanilla tem um jeito um pouco menos prático: o <ItemLink id="minecraft:dispenser" />.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/bucket_emptier.snbt" />

  <BoxAnnotation color="#dddddd" min="2 1 3" max="3 2 4">
  (1) Interface ME: Configurada para bloquear a criação "Com sinal de redstone" e com o modo de bloqueio ativado, com os padrões de processamento relevantes.

  <Row>
    <FloatingImage src="../assets/images/water_empty_pattern.png" displayWidth="150" />
    <FloatingImage src="../assets/images/lava_empty_pattern.png" displayWidth="150" />
  </Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.1 2 3.1" max="2.9 2.2 3.9">
  (2) Interface: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.1 2 2.1" max="1.9 2.2 2.9">
  (3) Barramento de Armazenamento #1: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0.05 1.05 3" max="0.95 1.95 3.2">
  (4) Plano de Aniquilação: Sem interface gráfica para configurar.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.2 1.2 3" max="1.8 1.8 3.2">
  (5) Barramento de Importação: Filtrado para baldes.
  <ItemImage id="minecraft:bucket" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.8 1.1 3.1" max="2 1.9 3.9">
  (6) Barramento de Armazenamento #2: Em sua configuração padrão.
  </BoxAnnotation>

  <DiamondAnnotation pos="5 1.5 3.5" color="#00ff00">
  Para a Rede Principal
  </DiamondAnnotation>

  <IsometricCamera yaw="225" pitch="45" />
</GameScene>

## Configurações

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) está configurada para bloquear a criação "Com sinal de redstone" e com o modo de bloqueio ativado, com os <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" />s relevantes.
  
    ![Padrão de Carregador](../assets/images/water_empty_pattern.png)
    ![Padrão de Carregador](../assets/images/lava_empty_pattern.png)

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (2) está em sua configuração padrão.
- O primeiro <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (3) está em sua configuração padrão.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" /> (4) não possui interface gráfica e não pode ser configurado.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> (5) é filtrado para baldes.
  <ItemImage id="minecraft:bucket" scale="2" />
- O segundo <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (6) está em sua configuração padrão.

## Como Funciona

1. A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> empurra os ingredientes para a interface.
   (Na verdade, como uma otimização, ela empurra diretamente através do barramento de armazenamento como se fosse uma extensão das faces do provedor. Os itens nunca chegam a entrar na interface.)
2. Por meio dos mecanismos descritos em [sub-redes de tubulação](pipe_subnet.md#providing-to-multiple-places), o balde acaba indo parar no <ItemLink id="minecraft:dispenser" />.
3. O <ItemLink id="minecraft:comparator" /> detecta o balde no ejetor e, assim, alimenta o ejetor e bloqueia a Interface ME simultaneamente.
4. O ejetor despeja o fluido do balde, ficando agora com um balde vazio dentro dele.
5. O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> puxa o balde vazio de dentro do ejetor e o armazena através do <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> na Interface ME, devolvendo-o para a rede principal.
6. O comparador vê que o ejetor está vazio, desbloqueando o provedor.