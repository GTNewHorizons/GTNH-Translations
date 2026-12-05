---
navigation:
  parent: ../tricks_example_index.md
  title: Preenchedor de Balde
  icon: minecraft:water_bucket
---

# Preenchedor de Balde

Veja também [Esvaziador de Balde](bucket_emptier.md).

Observe que, como isso usa uma <ItemLink id="appliedenergistics2:tile.BlockInterface" />, o objetivo é integrar na sua configuração de [autocriação](../ae2_mechanics/autocrafting.md).

Às vezes, a vida não ajuda e você precisa de baldes de um fluido em vez do fluido em si. Às vezes uma máquina faz isso por você (como o Transpositor de Fluidos do Thermal Expansion), mas nem sempre você terá um mod que faça isso de forma prática. Felizmente, o Minecraft vanilla tem um jeito um pouco menos prático: o <ItemLink id="minecraft:dispenser" />.

**Observe que muitas vezes você não precisa fazer isso porque as Substituições de Fluido em um [Terminal de Codificação de Padrões](../items_blocks/terminals.md#pattern-encoding-terminal) permitem usar o fluido em si em uma receita de criação em vez de um balde.**

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/structures/bucket_filler.snbt" />

  <BoxAnnotation color="#dddddd" min="2 1 0" max="3 2 1">
  (1) Interface ME: Configurada para bloquear a criação "Com sinal de redstone", com os padrões de processamento relevantes.

  <Row>
    <FloatingImage src="../assets/images/water_fill_pattern.png" displayWidth="150" />
    <FloatingImage src="../assets/images/lava_fill_pattern.png" displayWidth="150" />
  </Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1.1 0.1" max="3.2 1.9 0.9">
  (2) Interface: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3.1 1.1 0.8" max="3.9 1.9 1">
  (3) Barramento de Armazenamento #1: Em sua configuração padrão.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4.05 1.05 0.8" max="4.95 1.95 1">
  (4) Plano de Formação: Filtrado para bloquear baldes na lista negra, usando um cartão inversor.
  <Row><ItemImage id="minecraft:bucket" scale="2" /><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:31" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3.2 2 1.2" max="3.8 2.2 1.8">
  (5) Barramento de Importação: Filtrado para bloquear baldes na lista negra, usando um cartão inversor.
  <Row><ItemImage id="minecraft:bucket" scale="2" /><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:31" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.1 2 0.1" max="2.9 2.2 0.9">
  (6) Barramento de Armazenamento #2: Em sua configuração padrão.
  </BoxAnnotation>

  <DiamondAnnotation pos="0 1.5 0.5" color="#00ff00">
  Para a Rede Principal
  </DiamondAnnotation>

  <IsometricCamera yaw="225" pitch="45" />
</GameScene>

## Configurações

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (1) está configurada para bloquear a criação "Com sinal de redstone", com os <ItemLink id="appliedenergistics2:item.ItemEncodedUltimatePattern" />s relevantes.
  
    ![Padrão de Carregador](../assets/images/water_fill_pattern.png)
    ![Padrão de Carregador](../assets/images/lava_fill_pattern.png)

- A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> (2) está em sua configuração padrão.
- O primeiro <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (3) está em sua configuração padrão.
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:320" /> (4) é filtrado para bloquear baldes na lista negra, usando um cartão inversor.
  <Row><ItemImage id="minecraft:bucket" scale="2" /><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:31" scale="2" /></Row>
- O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> (5) é filtrado para bloquear baldes na lista negra, usando um cartão inversor.
  <Row><ItemImage id="minecraft:bucket" scale="2" /><ItemImage id="appliedenergistics2:item.ItemMultiMaterial:31" scale="2" /></Row>
- O segundo <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> (6) está em sua configuração padrão.

## Como Funciona

1. A <ItemLink id="appliedenergistics2:tile.BlockInterface" /> empurra os ingredientes para a interface.
   (Na verdade, como uma otimização, ela empurra diretamente através do barramento de armazenamento e do plano de formação como se fossem extensões das faces do provedor. Os itens nunca chegam a entrar na interface.)
2. Por meio dos mecanismos descritos em [sub-redes de tubulação](pipe_subnet.md#providing-to-multiple-places) e <ItemLink id="appliedenergistics2:item.ItemMultiPart:320" />, o balde acaba indo parar no <ItemLink id="minecraft:dispenser" /> e o fluido é posicionado pelo plano de formação.
3. O <ItemLink id="minecraft:comparator" /> detecta o balde no ejetor e, assim, alimenta o ejetor e bloqueia a Interface ME simultaneamente.
4. O ejetor coleta o fluido com o balde, ficando agora com um balde cheio dentro dele.
5. O <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" /> puxa o balde cheio de dentro do ejetor e o armazena através do <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> na Interface ME, devolvendo-o para a rede principal.
6. O comparador vê que o ejetor está vazio, desbloqueando o provedor.