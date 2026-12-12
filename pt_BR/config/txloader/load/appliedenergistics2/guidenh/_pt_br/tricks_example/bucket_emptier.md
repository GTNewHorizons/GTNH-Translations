---
navigation:
  parent: ../tricks_example_index.md
  title: Esvaziador de Baldes
  icon: minecraft:bucket
---

# Esvaziador de Baldes

Veja também [Enchedor de Baldes](bucket_filler.md).

Observe que, como isso usa uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />, foi projetado para se integrar à sua configuração de [fabricação automática](../ae2_mechanics/autocrafting.md).

Às vezes, a vida é inconveniente e você precisa do fluido em si, mas só consegue produzi-lo em um balde. Às vezes, uma máquina pode fazer isso por você
(como o Transpositor de Fluidos do Thermal Expansion), mas nem sempre você terá um mod que faça isso de forma prática. Felizmente,
o Minecraft vanilla tem uma maneira um pouco menos conveniente: o <ItemLink id="minecraft:dispenser" />.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/bucket_emptier.snbt" />

  <BoxAnnotation color="#dddddd" min="2 1 3" max="3 2 4">
  (1) Interface ME: Configurada para travar fabricação "Com sinal de redstone" e com o modo de bloqueio ativado, contendo os padrões de processamento relevantes.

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
  (4) Plano de Aniquilação: Sem interface gráfica (GUI) para configurar.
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

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) está configurada para travar fabricação "Com sinal de redstone" e com o modo de bloqueio ativado,
  contendo os <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" />s relevantes.
  
    ![Padrão do Carregador](../assets/images/water_empty_pattern.png)
    ![Padrão do Carregador](../assets/images/lava_empty_pattern.png)

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (2) está em sua configuração padrão.
- O primeiro <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (3) está em sua configuração padrão.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:300" /> (4) não possui GUI e não pode ser configurado.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> (5) está filtrado para baldes.
  <ItemImage id="minecraft:bucket" scale="2" />
- O segundo <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (6) está em sua configuração padrão.

## Como Funciona

1. A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> envia os ingredientes para a interface.
   (Na verdade, como uma otimização, ela envia diretamente através do barramento de armazenamento como se ele fosse uma extensão das faces do provedor. Os itens nunca chegam a entrar na interface de fato.)
2. Por meio dos mecanismos descritos em [sub-redes de tubulação](pipe_subnet.md#providing-to-multiple-places),
   o balde acaba no <ItemLink id="minecraft:dispenser" />.
3. O <ItemLink id="minecraft:comparator" /> detecta o balde no ejetor e, assim, energiza simultaneamente o ejetor e trava
   a Interface ME.
4. O ejetor despeja o fluido do balde e agora fica com um balde vazio dentro de si.
5. O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> puxa o balde vazio para fora do ejetor e o armazena através do
   <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> na Interface ME, retornando-o à rede principal.
6. O comparador vê que o ejetor está vazio, destravando o provedor.