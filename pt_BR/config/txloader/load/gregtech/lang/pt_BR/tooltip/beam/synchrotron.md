Acelera feixes de partículas até produzirem um feixe de fótons a partir do efeito Larmor relativístico
{dark_purple:Partículas} eletricamente neutras e feixes com menos de 25 de {dark_green:Foco}, portanto, não são afetados
{lang:gtnhlanth.tt.beaminfo}
{hr}
Exige {color_amount:32,000 {var:fluidUnit}/s} de {color_cold:refrigerante} para funcionar, retornando como {color_hot:refrigerante quente}
{lang:gtnhlanth.tt.coolant.oxygen}
{lang:gtnhlanth.tt.coolant.nitrogen}
{lang:gtnhlanth.tt.coolant.coolant}
{lang:gtnhlanth.tt.coolant.Scoolant}
{hr}
Aumentar a potência aumenta a §6Taxa do Feixe de Saída
Preserve o {dark_green:Foco do Feixe} de forma mais eficaz com §brefrigerante de menor temperatura
Aumentar o nível das {light_purple:Carcaças de Antena} melhora a eficiência da máquina
As {blue:energias} nas fórmulas a seguir devem estar todas em keV
{hr}
{blue:Energia do Feixe de Saída}{color_formula: = {color_note:IR} * {color_note:Fator de Escala de Potência}}
onde {color_note:IR}{color_formula: = ({blue:Energia do Feixe de Entrada})^(1.13 * ({light_purple:Nível da Antena})^(4/9)) / 40,000,000}
e {color_note:Fator de Escala de Potência}{color_formula: = 1 - 0.15^({color_eu_usage:Total de {EU/t} Fornecidos} / (30,384 * ({light_purple:Nível da Antena})^2.5))}
{hr}
{dark_green:Foco do Feixe de Saída}{color_formula: = ({dark_green:Foco do Feixe de Entrada} + {color_note:Foco da Máquina})/2.5} se {dark_green:Foco do Feixe de Entrada} > {color_note:Foco da Máquina}
{dark_green:Foco do Feixe de Saída}{color_formula: = {dark_green:Foco do Feixe de Entrada} * {color_note:Foco da Máquina}/100} se {dark_green:Foco do Feixe de Entrada} <= {color_note:Foco da Máquina}
onde {color_note:Foco da Máquina}{color_formula: = max(10, min(90, 1.5^(12 - {color_cold:Temperatura do Refrigerante}/40)))}
{hr}
{gold:Taxa do Feixe de Saída}{color_formula: = floor(2.5^({light_purple:Nível da Antena}) * sqrt({color_eu_usage:Total de {EU/t} Fornecidos}) * {gold:Taxa do Feixe de Entrada}/15,000)}