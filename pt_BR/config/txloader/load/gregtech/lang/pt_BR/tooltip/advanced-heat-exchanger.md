Equivalente a 32 Grandes Trocadores de Calor
Entradas são {color_hot:Lava}, {color_hot:Refrigerante Quente} ou {color_hot:Sal Solar Quente}
Saídas são {color_cold:Lava Pahoehoe}, {color_cold:Refrigerante do IC2} ou {color_cold:Sal Solar Frio}
Converte água destilada em {color_steam:Vapor} ou {color_steam:Vapor Superaquecido} no processo
Emite {color_steam:Vapor Superaquecido} se a taxa de entrada do fluido quente estiver acima de um certo {light_purple:limite}
Explode imediatamente se ficar sem água destilada
{hr}
{color_hot:Lava} | Limite SH {light_purple:{var:lava_threshold} {L}/s} | Entrada Máx. {color_hot:{var:lava_max_input} {L}/s} | Saída Máx. {color_steam:{var:lava_max_output} {L}/t Vapor SH}
{color_hot:Refrigerante Quente} | Limite SH {light_purple:{var:coolant_threshold} {L}/s} | Entrada Máx. {color_hot:{var:coolant_max_input} {L}/s} | Saída Máx. {color_steam:{var:coolant_max_output} {L}/t Vapor SH}
{color_hot:Sal Solar Quente} | Limite SH {light_purple:{var:salt_threshold} {L}/s} | Entrada Máx. {color_hot:{var:salt_max_input} {L}/s} | Saída Máx. {color_steam:{var:salt_max_output} {L}/t Vapor SH}
{hr}
Um circuito no controlador reduz o limite de SH ao custo de vapor
{light_purple:-{var:threshold_reduction}%} de Limite SH e {color_loss:-{var:steam_penalty}%} de saída de vapor por circuito acima de {var:min_circuit}