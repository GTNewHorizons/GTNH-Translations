Acelera feixes de partículas a energias maiores passando-os por um campo elétrico
{color_mechanic:Partículas} eletricamente neutras, portanto, não são afetadas
{lang:gtnhlanth.tt.beaminfo}
{hr}
Exige {aqua:Comprimento * 1,000 {var:fluidUnit}/s} de {aqua:Refrigerante} para funcionar, retornando como {red:Refrigerante Quente}
{lang:gtnhlanth.tt.coolant.oxygen}
{lang:gtnhlanth.tt.coolant.nitrogen}
{lang:gtnhlanth.tt.coolant.coolant}
{lang:gtnhlanth.tt.coolant.Scoolant}
{hr}
Aumentar o comprimento/potência aumenta a {blue:Energia do Feixe de Saída}, mas diminui o {dark_green:Foco do Feixe de Saída}
Preserve o {dark_green:Foco do Feixe} de forma mais eficaz com {aqua:Refrigerante} de menor temperatura
{hr}
{blue:Energia do Feixe de Saída}{color_formula: = max(}{color_note:V}{white:, 50) * 10^}{color_note:IE}
onde {color_note:V}{color_formula: = 0.25 * (Comprimento - 1) * cbrt({color_eu_usage:{EU/t} Fornecidos})}
e {color_note:IE}{color_formula: = 1 + min({blue:Energia do Feixe de Entrada}, 7500) / }{blue:Energia Máxima da Partícula}
{hr}
{dark_green:Foco do Feixe de Saída}{color_formula: = ({dark_green:Foco do Feixe de Entrada} + {color_note:Foco da Máquina})/2} se {dark_green:Foco do Feixe de Entrada}{color_formula: > {color_note:Foco da Máquina}}
{dark_green:Foco do Feixe de Saída}{color_formula: = {dark_green:Foco do Feixe de Entrada} * {color_note:Foco da Máquina}/100} se {dark_green:Foco do Feixe de Entrada}{color_formula: <= {color_note:Foco da Máquina}}
onde {color_note:Foco da Máquina}{color_formula: = min(90, max(5, (-0.9 * (Comprimento-1) * 1.1^(0.2 * {aqua:Temperatura do Refrigerante}) + 110)))}