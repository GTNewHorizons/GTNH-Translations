Gera feixes de partículas a partir de {color_mechanic:materiais de origem} específicos
{lang:gtnhlanth.tt.beaminfo}
{hr}
O NEI tem a lista de {color_mechanic:materiais de origem} e suas estatísticas
As receitas têm todas um segundo de duração e produzem um único pacote de feixe
Aumentar a potência acima do {color_eu_usage:{EU/t} Exigido} aproxima-se assintoticamente da {light_purple:Energia Máxima do Material}
{hr}
Feixes de partículas têm um {dark_purple:tipo de partícula}, {blue:energia}, {dark_green:foco} e {gold:taxa}
{dark_purple:Tipo} determina a carga, a massa de repouso e a §9Energia Máxima da Partícula
{blue:Energia} é a energia do feixe de partículas em elétron-volts (eV)
{dark_green:Foco} é a largura do feixe de partículas
{gold:Taxa} é a quantidade de partículas por pacote
{hr}
{blue:Energia do Feixe de Saída}{color_formula: = min({blue:Energia Máxima da Partícula}, {color_note:aeV})}
onde {color_note:aeV}{color_formula: = {light_purple:Energia Máxima do Material} * (1 - 1.001^({blue:-Taxa de Energia} * ({color_eu_usage:{EU/t} Fornecidos} - {color_eu_usage:{EU/t} Exigido})))}