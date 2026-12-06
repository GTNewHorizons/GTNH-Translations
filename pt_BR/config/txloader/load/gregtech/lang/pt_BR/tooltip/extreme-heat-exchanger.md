Entradas são {color_hot:Lava}, {color_hot:Refrigerante Quente}, {color_hot:Sal Solar Quente} ou {color_hot:Plasma}
Saídas são {color_cold:Lava Pahoehoe}, {color_cold:Refrigerante do IC2}, {color_cold:Sal Solar Frio} ou {color_cold:Metal Fundido}
Converte água destilada em {color_steam:Vapor Superaquecido} ou {color_steam:Vapor SC} no processo
Emite {color_steam:Vapor SC} se a taxa de entrada do fluido quente estiver acima de um certo {color_mechanic:limite}
{color_danger:Explode imediatamente se ficar sem água destilada}
{hr}
{color_hot:Lava} | Limite SC {color_mechanic:80,000 {L}/s} | Entrada Máx. {color_hot:160,000 {L}/s} | Saída Máx. {color_steam:640,000 {L}/t Vapor SC}
{color_hot:Refrigerante Quente} | Limite SC {color_mechanic:8,000 {L}/s} | Entrada Máx. {color_hot:128,000 {L}/s} | Saída Máx. {color_steam:1,280,000 {L}/t Vapor SC}
{color_hot:Sal Solar Quente} | Limite SC {color_mechanic:1,600 {L}/s} | Entrada Máx. {color_hot:3,200 {L}/s} | Saída Máx. {color_steam:160,000 {L}/t Vapor SC}
{hr}
{color_hot:Plasma} sempre emite {color_steam:Vapor SC Denso} independentemente da taxa de entrada
As taxas máximas de entrada e saída dependem da densidade do plasma ({EU}/{L})
{hr}
Um circuito no controlador reduz o limite de SC ao custo de vapor
{color_mechanic:-150 {L}/s} de Limite SC e {color_steam:-1.5%} de saída de vapor por circuito acima de 1