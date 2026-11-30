연소 연소 연소
{yellow:연소 촉진제}를 {color_key:기체}, {color_key:디젤}, 또는 {color_key:로켓 연료}와 반응시켜 최대 {color_efficiency:150%} 효율로 전력을 생산합니다.
{color_name:다이나모 해치}의 크기 외에는 전력 출력에 소프트 캡이나 상한이 없습니다.
연소 촉진제가 없으면 전력이 생산되지 않습니다.
{color_name:다이나모 해치}가 가득 찼거나 출력이 다이나모 처리량을 초과하면 남는 전력은 버려집니다.
{hr}
효율은 {yellow:연소 촉진제}와 {gold:연료}의 비율({color_formula:R})에 따라 결정됩니다.
연소 촉진제가 많을수록 효율이 높아집니다.
연료 종류에 따라 정해지는 상수인 {color_formula:C}에 따라 지수 곡선 {color_formula:exp(-C / R) * {var:efficiency_ceiling}}을 따릅니다.
{color_key:기체/디젤 연료}: {color_formula:C = {var:gas_coefficient}} | {color_key:로켓 연료}: {color_formula:C = {var:rocket_coefficient}}
{hr}
초당 {color_pollution:sqrt({EU/t})}의 오염을 발생시킵니다.