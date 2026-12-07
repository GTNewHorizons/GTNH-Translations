---
item_ids:
- gregtech:gt.blockmachines:15760
bindings:
- {type: "betterquesting", id: "HvtY6xu3RAKjwhAZCTwK8A=="}
navigation:
  title: Bose-Einstein Condensate Maxwell Gate
  parent: ./bose_einstein_condensate_line.md
  icon: gregtech:gt.blockmachines:15760
  position: -11001
---
# Bose-Einstein Condensate Maxwell Gate
<GameScene interactive={true} wrap="square" align="right" width="220" height="200">
  <ImportStructureLib controller="gregtech:gt.blockmachines:15760" />
</GameScene>

O <ItemLink id="gregtech:gt.blockmachines:15760" showIcon="left" /> é um multibloco de Nível UIV para limitar o fluxo de condensado em apenas uma direção na [Linha BEC](./bose_einstein_condensate_line.md)--semelhante a um barramento de armazenamento do ME (ME storage bus). 

O Maxwell Gate pode ser instalado em qualquer ponto de uma rede BEC e efetivamente a divide em duas sub-redes separadas que se conectam ao <ItemLink id="gregtech:gt.blockmachines:15476" showIcon="left" /> em cada lado da estrutura. Tudo o que está na rede esquerda fica exposto à rede direita, mas não no sentido inverso. 

O Maxwell Gate também pode filtrar condensados específicos e consome apenas 1A UIV enquanto estiver ativo, independentemente do status de qualquer uma das redes. 

Defina o filtro manualmente na interface (GUI) do controlador ou preenchendo escotilhas de entrada (input hatches) com o fluido original do condensado desejado.

> [!WARNING]
> Neste guia, "Rede Esquerda" ("Left Network") significa rede exposta, e "Rede Direita" ("Right Network") é a rede observadora. Os termos são unificados para facilitar a explicação.
>
> Você deve verificar o lado da sua máquina e o status de espelhamento - os termos `left` e `right` baseiam-se na formação padrão da máquina - espelhar o controlador mudará a direção.

| Propriedade | Detalhes |
| --- | --- |
| Nível de Desbloqueio | UIV |
| Tamanho da Estrutura (CxLxA) | 11x17x11 |
| Energia | Qualquer escotilha permitida, incluindo Escotilhas Multi-Amp e a Laser |
| Overclocks | Nenhum |
| Manutenção | Não exige manutenção |
| Poluição | Não produz poluição |

> [!TIP]
> Você pode verificar o lado do Maxwell Gate observando a animação do controlador - ele mostra alguns "fluxos" que se movem da rede de entrada para a rede de saída.

## Fabricação e Construção
### Fabricação
<RecipesFor id="gregtech:gt.blockmachines:15760" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:3" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:1" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:2" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockglass1:9" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:4" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:5" handlerBlacklist="gt.recipe.researchStation" />

<RecipesFor id="gregtech:gt.blockcasings.bec:6" handlerBlacklist="gt.recipe.researchStation" />

### Estrutura

O Maxwell Gate não possui componentes escalonados por nível e pode ser girado ou espelhado.

A escotilha de energia pode substituir qualquer revestimento isolado eletromagneticamente em qualquer lugar da estrutura. 

Escotilhas de energia multi-amp e a laser são suportadas, mas ele consome apenas 1A UIV(33.554.432 EU/t) de qualquer forma.  
O nível de tensão não importa, então você pode fornecer 4A UEV, 16A UHV ou outro.

Use o <ItemLink id="structurelib:item.structurelib.constructableTrigger" showIcon="left" /> para visualizar/construir a estrutura.

| Componente | Quantidade e posicionamento |
| --- | --- |
| <ItemLink id="gregtech:gt.blockmachines:15760" showIcon="left" /> | 1, Centro frontal, 6ª camada |
| <ItemLink id="gregtech:gt.blockcasings.bec" showIcon="left" /> | 148 |
| <ItemLink id="gregtech:gt.blockcasings.bec:3" showIcon="left" /> | 92 |
| <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> | 75-90 |
| <ItemLink id="gregtech:gt.blockcasings.bec:2" showIcon="left" /> | 84 |
| <ItemLink id="gregtech:gt.blockglass1:9" showIcon="left" /> | 70 |
| <ItemLink id="gregtech:gt.blockcasings.bec:4" showIcon="left" /> | 68 |
| <ItemLink id="gregtech:gt.blockcasings.bec:5" showIcon="left" /> | 40 |
| <ItemLink id="gregtech:gt.blockcasings.bec:6" showIcon="left" /> | 24 |
| <ItemLink id="gregtech:gt.blockmachines:15476" showIcon="left" /> | 2, Centro de cada revestimento esquerdo e direito |
| <ItemImage id="gregtech:gt.blockmachines:41" noTooltip /><Tooltip label="Energy Hatch">Pode usar Regular, Multi-Amp, Laser</Tooltip> | 1+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |
| <ItemImage id="gregtech:gt.blockmachines:51" noTooltip />Input Hatch | 0+, Pode substituir qualquer <ItemLink id="gregtech:gt.blockcasings.bec:1" showIcon="left" /> |

### Compartilhamento de Paredes (Wallsharing)

O Maxwell Gate pode compartilhar paredes em cada um de seus lados para economizar poucos blocos e pode compartilhar 1 Escotilha de Energia entre duas máquinas.

## Uso

O Maxwell Gate ou BEC Diode é uma etapa opcional na [Linha BEC](./bose_einstein_condensate_line.md) para controlar a exposição/visibilidade do condensado. O Maxwell Gate não empurra, puxa nem armazena em buffer nenhum condensado por si só.

O Maxwell Gate pode ser instalado em qualquer ponto de uma rede BEC e efetivamente a divide em duas sub-redes separadas que se conectam ao <ItemLink id="gregtech:gt.blockmachines:15476" showIcon="left" /> em cada lado da estrutura. Tudo o que está na rede esquerda fica exposto a tudo o que está na rede direita, mas não no sentido inverso.

Para que o [<ItemLink id="gregtech:gt.blockmachines:15754" showIcon="left">Entanglement Apparatus</ItemLink>](./bose_einstein_condensate_entanglement_apparatus.md) envie condensado para um [<ItemLink id="gregtech:gt.blockmachines:15755" showIcon="left">Containment Fields</ItemLink>](./bose_einstein_condensate_containment_field.md) através de um Maxwell Gate, o Entanglement Apparatus __**deve**__ estar na rede direita e o Containment Field __**deve**__ estar na rede esquerda, conforme visto na imagem a seguir.  
As regras de distribuição igualitária ainda se aplicam; se múltiplos Containment Fields estiverem disponíveis, o condensado é dividido proporcionalmente à força de campo total de cada um.

Para que o [<ItemLink id="gregtech:gt.blockmachines:15756" showIcon="left">Observation Array</ItemLink>](./bose_einstein_condensate_observation_array.md) puxe condensado de um Containment Field através de um Maxwell Gate, o Observation Array __**deve**__ estar na rede direita e o Containment Field __**deve**__ estar na rede esquerda, conforme visto na imagem a seguir.  
As penalidades de contaminantes ainda se aplicam; cada condensado não solicitado reduz significativamente a velocidade de processamento e, se houver mais de três contaminantes na rede de uma só vez, a receita falha imediatamente e descarta (voids) o conteúdo.  

![Configurações válidas e inválidas do Maxwell Gate - Imagem de Fox](/assets/images/multiblocks/bec_diode_setup.png)

O Maxwell Gate permite a passagem de todo condensado por padrão, mas também pode filtrar condensados específicos.  
Defina o filtro manualmente na interface (GUI) do controlador <FloatingImage src="gtnhintergalactic:textures/gui/overlay_button/options.png" wrap="inline" x={0} y={0} w={16} h={16} scaleX={4.0} scaleY={4.0} />ou preenchendo escotilhas de entrada com o fluido original do condensado desejado. 

A filtragem é particularmente útil para a produção passiva de condensado e impede que contaminantes sejam expostos ao Observation Array. Sem ela, o condensado teria de ser solicitado sob demanda, o que poderia levar muito tempo, já que o Entanglement Apparatus não pode receber overclock.

### Integração com OpenComputers
O Maxwell Gate é automatizável com OpenComputers e possui algumas funções/métodos adicionais em comparação aos multiblocos padrão do GregTech, conforme visto abaixo. Eles podem ser usados para alterar dinamicamente o filtro de condensado com um script, em vez de usar fluidos reais e escotilhas de entrada.

```lua
-- Lista todos os métodos disponíveis para o Maxwell Gate
local component = require('component')
local bec_diode = component.bec_diode

for k,v in pairs(bec_diode) do print(k,v) end

-- Retorna o nome de fluido do filtro de condensado atual
bec_diode.getCondensateFilter()

-- Define o filtro de condensado para o nome de fluido informado
bec_diode.setCondensateFilter('name')