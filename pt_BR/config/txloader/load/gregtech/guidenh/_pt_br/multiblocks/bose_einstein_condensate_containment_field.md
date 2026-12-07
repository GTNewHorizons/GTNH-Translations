---
item_ids:
- gregtech:gt.blockmachines:15755
bindings:
- {type: "betterquesting", id: "0U_ex_O9TKWF-ShWD_4UuQ=="}
navigation:
  title: Bose-Einstein Condensate Containment Field
  parent: ./bose_einstein_condensate_line.md
  icon: gregtech:gt.blockmachines:15755
  position: -11001
---
# Bose-Einstein Condensate Containment Field
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15755" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15755" showIcon="left" /> é um multibloco de Nível UIV para armazenar condensado emaranhado na [Linha BEC](./bose_einstein_condensate_line.md) — semelhante a um tanque de fluidos.

O condensado emaranhado é gerado no [<ItemLink id="gregtech:gt.blockmachines:15754" showIcon="left">Entanglement Apparatus</ItemLink>](./bose_einstein_condensate_entanglement_apparatus.md) e transferido para o Containment Field por meio de escotilhas BEC.

O condensado armazenado fica exposto a todos os [<ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left">Observation Array</ItemLink>](./bose_einstein_condensate_observation_array.md) na rede atual e só deixa a máquina quando solicitado por um IO Node para uma receita.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UIV |
| Tamanho da Estrutura (CxLxA) | 45x45x17 |
| Energia | Qualquer escotilha permitida, incluindo Escotilhas Multi-Amp e a Laser |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:15755" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockglass1:9" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:4" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:6" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:2" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:1" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:5" handlerBlacklist="gt.recipe.researchStation" />

### Estrutura

O Containment Field não possui componentes escalonados por nível.

Escotilhas de energia multi-amp e a laser são suportadas para aumentar consideravelmente a capacidade da máquina.

O Containment Field pode ser girado ou espelhado.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

Exclusivo do Containment Field é o <ItemLink id="gregtech:gt.blockmachines:15761" showIcon="left" />, que emite um sinal de redstone se a condição definida em sua interface (GUI) for verdadeira.  
Há um filtro para especificar um tipo específico de condensado emaranhado, um operador de comparação e um valor limite.  
Por exemplo, emitir um sinal de redstone se o condensado infinito emaranhado for maior ou igual a 100.000L. Deixe o filtro em branco para somar todos os condensados armazenados.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15755" showIcon="left" /> | 1, Centro frontal, 3ª camada |
| <ItemLink id="gregtech:gt.blockglass1:9" showIcon="left" /> | 1236 |
| <ItemLink id="gregtech:gt.blockcasings.bec" showIcon="left" /> | 1045 |
| <ItemLink id="gregtech:gt.blockcasings.bec:4" showIcon="left" /> | 896 |
| <ItemLink id="gregtech:gt.blockcasings.bec:6" showIcon="left" /> | 568 |
| <ItemLink id="gregtech:gt.blockcasings.bec:2" showIcon="left" /> | 508 |
| <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> | 439-442 |
| <ItemLink id="gregtech:gt.blockcasings.bec:5" showIcon="left" /> | 324-343 |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Escotilha de Energia">Pode usar Regular, Multi-Amp, Laser</Tooltip> | 1+, Can replace any <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |
| <ItemLink id="gregtech:gt.blockmachines:15476" showIcon="left" /> | 1-4, Replaces the <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> on each of the four sides of layer 9 |
| <ItemLink id="gregtech:gt.blockmachines:15761" showIcon="left" /> | 0+, Can replace any <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

Containment Fields podem compartilhar paredes em cada um de seus lados para economizar muitos blocos, mas como a capacidade pode ser aumentada virtualmente ao infinito com um único Containment Field pela GUI, geralmente não se constrói mais de um.

## Uso

O Containment Field é a segunda etapa na [Linha BEC](./bose_einstein_condensate_line.md) e armazena condensado emaranhado até ser solicitado por um [<ItemLink id="gregtech:gt.blockmachines:15757" showIcon="left">IO Node</ItemLink>](./bose_einstein_condensate_teleportation_node.md) para uma receita. O condensado entra e sai do Containment Field pelas escotilhas BEC nas laterais da estrutura e fica exposto a todos os [<ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left">Observation Array</ItemLink>](./bose_einstein_condensate_observation_array.md) na rede atual. Opcionalmente, use um [<ItemLink id="gregtech:gt.blockmachines:15760" showIcon="left">Maxwell Gate</ItemLink>](./bose_einstein_condensate_maxwell_gate.md) para filtrar e limitar a direção do fluxo de condensado — semelhante a um diodo e filtro de fluido.

A força de campo (field strength) do Containment Field é definida manualmente na GUI do controlador clicando no botão "Edit Parameter"<FloatingImage src="gtnhintergalactic:textures/gui/overlay_button/options.png" wrap="inline" x={0} y={0} w={16} h={16} scaleX={4.0} scaleY={4.0} />(ou com OpenComputers) e determina tanto a capacidade máxima quanto o consumo passivo de energia da máquina; cada 1 unidade de força de campo aumenta a capacidade máxima em 1L ao custo de 1 EU/t. Não é possível filtrar ou particionar o armazenamento com base no tipo de condensado.

A capacidade máxima é apenas um limite suave (soft cap), já que o excesso de condensado ainda pode entrar no Containment Field, mas 11% de todo o condensado é descartado (voided) a cada segundo até voltar abaixo da capacidade máxima. Essa penalidade se aplica igualmente a todos os condensados armazenados e nunca prioriza nenhum sobre os outros.  
Evite essa penalidade definindo a força de campo bem alta, ou usando um <ItemLink id="gregtech:gt.blockmachines:15761" showIcon="left" /> sem filtro para desativar o [<ItemLink id="gregtech:gt.blockmachines:15754" showIcon="left">Entanglement Apparatus</ItemLink>](./bose_einstein_condensate_entanglement_apparatus.md) com uma cobertura controladora de máquina (machine controller cover) quando os níveis de condensado ficarem altos demais.

> [!CAUTION]
> O Containment Field descarta (voids) todo o seu conteúdo se sofrer falha de energia ou for desativado manualmente. Mantenha-o funcionando o tempo todo enquanto estiver em uso, a menos que seja absolutamente necessário desligá-lo.

Se múltiplos Containment Fields estiverem disponíveis na mesma rede, o condensado inserido na rede é dividido proporcionalmente à força de campo total de cada um.  
Por exemplo, se um Containment Field tiver 150.000 de força de campo e outro tiver 50.000 de força de campo, o primeiro receberá 75% do condensado e o segundo receberá apenas 25% do condensado.

### Integração com OpenComputers

O Containment Field é automatizável com OpenComputers e possui algumas funções/métodos adicionais em comparação aos multiblocos padrão do GregTech, conforme visto abaixo. Eles podem ser usados para alterar dinamicamente a força de campo do Containment Field com base nos níveis atuais de condensado como uma proteção extra contra descarte (voiding).

-- Lista todos os métodos disponíveis para o Containment Field
local component = require('component')
local bec_storage = component.bec_storage

for k,v in pairs(bec_storage) do print(k,v) end

-- Retorna todo o condensado armazenado como uma tabela mapeando nomes de fluidos para quantidades
bec_storage.getStoredCondensate()

-- Retorna a força de campo do Containment Field como um número
bec_storage.getFieldStrength()

-- Define a força de campo do Containment Field a partir de um número
bec_storage.setFieldStrength(strength)
Lua
---@meta

-- Stub para o componente `bec_storage` do OpenComputers.

---@class BecStorageComponentProxy: ComponentProxy
BecStorageComponentProxy = {}

---Obtém todos os condensados armazenados no Containment Field **atual**.
---@return table[string, number] tabela de condensados armazenados.
function BecStorageComponentProxy.getStoredCondensate() end

---Obtém a força de campo atual do Containment Field conectado.
---@return number força de campo atual.
function BecStorageComponentProxy.getFieldStrength() end
  
---Configura a força de campo do Containment Field. Números abaixo de 0 serão interpretados como 1.
---@param  strength number
function BecStorageComponentProxy.setFieldStrength(strength) end