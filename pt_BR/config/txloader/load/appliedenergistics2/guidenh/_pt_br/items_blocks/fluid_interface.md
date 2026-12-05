---
navigation:
  parent: /items_blocks_index.md
  title: Interface de Fluidos ME
  icon: ae2fc:fluid_interface
item_ids:
- ae2fc:fluid_interface
categories:
- devices
---

# Interface Dual de Fluidos ME

<Row gap="20">
<BlockImage id="ae2fc:fluid_interface" scale="4" />
<ItemImage id="ae2fc:part_fluid_interface" scale="4" />
<ItemImage id="ae2fc:part_fluid_p2p_interface" scale="4" />
</Row>

*"Poder misterioso do AE2FC"*

Uma interface comporta-se como um pequeno baú ou tanque de fluidos. Seus espaços configurados podem ser preenchidos ou esvaziados automaticamente
no [armazenamento da rede](../ae2_mechanics/import_export_storage.md). Ela pode processar até nove grupos de itens por tick e pode,
portanto, fornecer entrada e saída rápidas quando combinada com canos de alta velocidade.

Ela pode armazenar até nove fluidos diferentes de uma só vez, ao contrário de um tanque normal que armazena apenas um, enquanto também armazena itens.
Quando desconectada de uma rede, ela continua funcionando como um contêiner normal.

## Operação Interna

A interface é efetivamente um dispositivo composto que contém múltiplos barramentos de alta velocidade <ItemLink id="appliedenergistics2:item.ItemMultiPart:240" />
e <ItemLink id="appliedenergistics2:item.ItemMultiPart:260" />, além de múltiplos emissores de nível <ItemLink id="appliedenergistics2:item.ItemMultiPart:280" />:

<GameScene width="450" height="200" zoom="3" interactive={true}>
  <ImportStructure src="../assets/structures/interface_internals.snbt" />
  <BoxAnnotation color="#dddddd" min="2.3 0.3 1.3" max="9.7 1 1.7">Emissores de nível controlando as quantidades armazenadas</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="2.3 4 1.3" max="9.7 4.7 1.7">Emissores de nível controlando as quantidades armazenadas</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="2.3 1.3 1.3" max="9.7 2 1.7">Conjunto de barramentos de importação de alta velocidade, um grupo de itens por tick</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="2.3 3 1.3" max="9.7 3.7 1.7">Conjunto de barramentos de exportação de alta velocidade, um grupo de itens por tick</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="2 2 1" max="10 3 2">Nove espaços de armazenamento independentes</BoxAnnotation>
  <IsometricCamera yaw="15" pitch="15" />
</GameScene>

## Interações Especiais

- Conectar um <ItemLink id="appliedenergistics2:item.ItemMultiPart:220" /> a uma interface não configurada faz com que o barramento de armazenamento
  acesse todo o [armazenamento](../ae2_mechanics/import_export_storage.md) na rede da interface, como se estivesse conectado à
  própria rede. Configurar qualquer item na interface desativa esse comportamento.

<GameScene width="200" height="150" zoom="3" interactive={true}>
  <ImportStructure src="../assets/structures/interface_storage.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

- Uma interface não configurada em uma [sub-rede](../ae2_mechanics/subnetworks.md) permite que uma interface ME conectada empurre diretamente
  para o armazenamento da sub-rede, ignorando os espaços da interface e aguardando espaço disponível antes de enviar o próximo lote.

<GameScene width="320" height="200" zoom="4" showBackground={false}>
  <ImportStructure src="../assets/structures/fluid_interface_storage.snbt" />
  <BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">Interface (deve ser a variante plana)</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 4">Conjunto de barramentos de armazenamento</BoxAnnotation>
  <BoxAnnotation color="#dddddd" min="0 0 0" max="1 1 4">Máquinas-alvo (múltiplas máquinas ou faces de entrada)</BoxAnnotation>
  <IsometricCamera yaw="185" pitch="30" />
</GameScene>

## Variantes

As interfaces têm uma forma de bloco normal e uma [subparte de cabo](../ae2_mechanics/cables_subparts.md) plana:

- **Interface normal:** aceita e envia itens em todos os lados e fornece conexões de rede em todos os lados.
- **Interface plana:** pode ser colocada densamente em um cabo, aceita e envia apenas na sua frente e não fornece uma
  conexão de rede na sua frente.

As duas formas podem ser convertidas em uma grade de fabricação.

## Configurações

- Os nove espaços no topo definem as quantidades de itens ou fluidos a serem mantidas.
- Clique com o botão direito com um contêiner de fluido, como um balde, para definir um filtro de fluido.
- Clique na chave inglesa ao lado de um espaço para definir sua quantidade-alvo.

## Suporte a Melhorias

A interface suporta estes [cartões de melhoria](upgrade_cards.md):

- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:29" /> ativa a correspondência aproximada (por valor de dano ou ignorando NBT).
- <ItemLink id="appliedenergistics2:item.ItemMultiMaterial:53" /> ativa solicitações de autocriação, extraindo primeiro os itens armazenados
  e acionando a [autocriação](../ae2_mechanics/autocrafting.md) quando o armazenamento for insuficiente.

## Prioridade

Clique na chave inglesa no canto superior direito da interface gráfica para definir a prioridade. Interfaces com prioridade mais alta recebem itens primeiro.

## Receitas

<Recipe id="ae2fc:fluid_interface" />

<RecipeFor id="ae2fc:part_fluid_interface" />