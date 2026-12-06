Fluidos quentes: {color_hot:{fluid:lava}}, {color_hot:{fluid:ic2hotcoolant}}, {color_hot:{fluid:molten.solarsalthot}}
Resfriados em: {color_cold:{fluid:ic2pahoehoelava}}, {color_cold:{fluid:ic2coolant}}, {color_cold:{fluid:molten.solarsaltcold}}
Transforma {color_name:Água Destilada} em {color_steam:Vapor}
Produz metade da quantidade de {color_steam:Vapor Superaquecido} no lugar quando a entrada de fluido quente atinge o {color_note:limite de SH}
{color_danger:Explode após {var:explode_seconds} segundos sem água destilada}
{hr}
{color_hot:{fluid:lava}}: limite de SH {color_hot:{var:lava_threshold} {L}/s}, entrada máx. {color_hot:{var:lava_max_input} {L}/s}, saída máx. {color_steam:{var:lava_max_output} {L}/t de Vapor SH}
{color_hot:{fluid:ic2hotcoolant}}: limite de SH {color_hot:{var:coolant_threshold} {L}/s}, entrada máx. {color_hot:{var:coolant_max_input} {L}/s}, saída máx. {color_steam:{var:coolant_max_output} {L}/t de Vapor SH}
{color_hot:{fluid:molten.solarsalthot}}: limite de SH {color_hot:{var:salt_threshold} {L}/s}, entrada máx. {color_hot:{var:salt_max_input} {L}/s}, saída máx. {color_steam:{var:salt_max_output} {L}/t de Vapor SH}
{hr}
Um {color_name:Circuito Programado} no controlador reduz o limite de SH em {color_amount:{var:threshold_reduction}%} e a saída de vapor em {color_loss:{var:steam_penalty}%} por valor acima de {var:min_circuit}