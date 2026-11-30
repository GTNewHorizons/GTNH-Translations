특정 {color_mechanic:원천 재료}에서 입자 빔을 생성합니다.
{lang:gtnhlanth.tt.beaminfo}
{hr}
NEI에서 {color_mechanic:원천 재료} 목록과 각 재료의 능력치를 확인할 수 있습니다.
모든 레시피는 1초 동안 진행되며 빔 패킷 하나를 출력합니다.
전력을 {color_eu_usage:{EU/t} 필요량}보다 높이면 {light_purple:최대 재료 에너지}에 점근적으로 가까워집니다.
{hr}
입자 빔에는 {dark_purple:입자 유형}, {blue:에너지}, {dark_green:초점}, {gold:입자 수}가 있습니다.
{dark_purple:유형}은 전하량, 정지 질량, §9최대 입자 에너지를 결정합니다.
{blue:에너지}는 전자볼트(eV)로 나타낸 입자 빔의 에너지입니다.
{dark_green:초점}은 입자 빔의 폭입니다.
{gold:입자 수}는 패킷당 입자 개수입니다.
{hr}
{blue:출력 빔 에너지}{color_formula: = min({blue:최대 입자 에너지}, {color_note:aeV})}
여기서 {color_note:aeV}{color_formula: = {light_purple:최대 재료 에너지} * (1 - 1.001^({blue:-에너지 비율} * ({color_eu_usage:{EU/t} 공급량} - {color_eu_usage:{EU/t} 필요량})))}