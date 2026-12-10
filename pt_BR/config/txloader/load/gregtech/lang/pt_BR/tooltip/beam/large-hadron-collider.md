Acelera partículas a altas energias e então as colide para gerar novas partículas
Partículas eletricamente neutras não são afetadas
Defina a {color_electron_volt:Energia Alvo do Feixe} (até {color_electron_volt:{var:max_energy} {TeV}}) e o {light_purple:número máximo de ciclos}
Cicla a cada segundo
{hr}
{color_mode:Modo Acelerador}
Acelera o feixe no anel menor do LHC
Cada ciclo aumenta a {color_electron_volt:Energia do Feixe} em {color_eu_usage:{EU} consumido no ciclo} * {color_electron_volt:{var:ev_per_eu} {eV}} / {gold:Taxa do Feixe}
até que a {color_electron_volt:Energia Alvo do Feixe} ou o {light_purple:número máximo de ciclos} seja atingido
Se a {color_electron_volt:Energia Alvo do Feixe} for atingida, adiciona {color_formula:{var:rate_gain}} * {gold:Taxa do Feixe} à {gold:Taxa do Feixe} atual
Acima de uma {gold:Taxa do Feixe} de {color_formula:{var:nerf_cutoff}}, adiciona ({color_formula:{var:rate_gain}} * {gold:Taxa do Feixe})^{dark_red:{var:nerf_power}} em vez disso
O custo de {color_eu_usage:Energia} começa em {color_amperage:1A} de {VNF:tier} por {gold:Taxa do Feixe} e cresce quadraticamente com o {light_purple:número de ciclos concluídos}
{color_eu_usage:P} = ({color_amperage:1A} {VNF:tier}) * {gold:R} * ({light_purple:N}+1)^2
Alterna automaticamente para o modo Colisor quando o {light_purple:número máximo de ciclos} é atingido
{hr}
{color_mode:Modo Colisor}
Divide o feixe em {color_formula:dois} feixes que vão em direções opostas no anel maior do LHC e colidem para gerar novas partículas
A {color_electron_volt:Energia de Colisão} é {color_formula:{var:collision_multiplier}} vezes a {color_electron_volt:Energia do Feixe}
Uma partícula aparece nas saídas assim que a {color_electron_volt:Energia de Colisão} excede sua massa de repouso
{color_name:Escotilhas de Saída de Feixe Filtradas} e a Tabela de Probabilidades mostram a lista de saídas possíveis e permitem filtrá-las
{hr}
{color_mode:Fluidos Impulsionadores}
{color_name:Fluidos Impulsionadores} aumentam o {dark_red:expoente de escalonamento} para {gold:Taxas do Feixe} acima de {color_formula:{var:nerf_cutoff}}
{color_name:Sem fluido}: {dark_red:{var:nerf_power}}
{color_name:{fluid:quarkgluonplasma}}: {dark_red:{var:nerf_power_qgp}}
{color_name:{fluid:molten.magmatter}}: {dark_red:{var:nerf_power_magmatter}}
Com um impulsionador, a {color_electron_volt:Energia do Feixe} é definida como {color_electron_volt:{var:max_energy} {TeV}} imediatamente, e {gold:Taxa do Feixe {L}} de fluido é consumido a cada ciclo
Se o {color_name:Fluido Impulsionador} fornecido mudar, o feixe deve ser reacelerado do zero
{hr}
Existem quatro módulos do LHC, marcados pela letra no topo do módulo:
{aqua:E - Eletromagnetismo}: Sensor de Matéria Carregada ({aqua:CMS})
{dark_green:W - Interação Fraca}: Armadilha Avançada de Assimilação Total de Léptons ({dark_green:ATLAS})
{white:S - Força Forte}: Encapsulador Cromodinâmico Integrado de Rede Absoluta ({white:ALICE})
{dark_purple:G - Gravidade}: Ligante de Curvatura de Horizonte Localizado ({dark_purple:LHCb})