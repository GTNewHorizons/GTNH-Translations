---
navigation:
  title: "Paralelos"
  icon: gregtech:gt.blockmachines:31041
  parent: T_O_P_index.md
  position: -3
---

# Paralelos


**Paralelos** são a capacidade de uma máquina multibloco processar múltiplas cópias da mesma receita no mesmo intervalo de tempo. Máquinas de bloco único não possuem essa capacidade.

Quando uma máquina opera em paralelo, seu consumo de potência torna-se (paralelos reais x potência real da receita), todo o consumo de entradas e a produção de saídas são multiplicados pelo número real de paralelos, e o tempo da receita permanece inalterado.

Após a aplicação dos paralelos, o multibloco então calcula e tenta fazer **[overclocking](overclocking.md)**, assumindo que a [potência nominal](T_O_P_index.md#potência-nominal) ainda seja suficiente. Paralelos e modo em lote (batch mode) são recursos completamente separados.

# Paralelos Máximos

Multiblocos possuem uma janela de configuração de paralelos, e o máximo de paralelos pode ser reduzido manualmente.

- Máquinas sem nenhuma observação especial têm como padrão 1 paralelo, como <ItemLink id="gregtech:gt.blockmachines:1000" showIcon="left" />
- <ItemLink id="gregtech:gt.blockmachines:15517" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:15518" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:15516" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:15515" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:15569" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:31150" showIcon="left" /> têm um máximo fixo de 256 paralelos
- A maioria das máquinas calcula o máximo de paralelos a partir da voltagem ou do nível de um componente da estrutura. Quando uma descrição diz "cada nível de voltagem fornece $$x$$ paralelos", isso é calculado a partir da soma das entradas de voltagem de todas as Válvulas de Energia, limitado a 15 (MAX+)

Apenas <ItemLink id="gregtech:gt.blockmachines:1003" showIcon="left" /> e <ItemLink id="gregtech:gt.blockmachines:1132" showIcon="left" /> possuem paralelos entre receitas (cross-recipe parallels), o que significa que um único lote paralelo pode conter múltiplas receitas distintas.

Na prática, o gargalo nos paralelos reais geralmente é o limite máximo de paralelos da máquina.

# Overclocking Após Atingir 1 Tick (1tOC)

Quando o overclocking reduziria o tempo real da receita para menos de 1 tick, a duração da receita é fixada em 1 tick e o overclock extra é convertido em um multiplicador de paralelos adicional. Isso é chamado de **1tOC**.

$$\text{Fator de compensação 1tOC} = \left\lceil\frac{1 \text{ tick}}{\text{duração real (ponto flutuante)}}\right\rceil$$

Esse fator de compensação aumenta o máximo de paralelos da máquina pelo multiplicador correspondente. Como o resultado é arredondado para cima, ele sempre beneficia o jogador.

Máquinas que não suportam 1tOC:
- Todas as máquinas de bloco único
- <ItemLink id="gregtech:gt.blockmachines:13532" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:15410" showIcon="left" />, <ItemLink id="gregtech:gt.blockmachines:5001" showIcon="left" />

# Equivalência Entre Paralelos e Overclocks Perfeitos

**[Paralelos](parallels.md)** podem ser tratados como o equivalente a overclocks perfeitos. Uma máquina com um máximo de $$n$$ paralelos é efetivamente equivalente a ter $$\log_4{n}$$ oportunidades de converter overclocks imperfeitos em perfeitos, fazendo a máquina operar a $$\sqrt{n}$$ vezes a velocidade.