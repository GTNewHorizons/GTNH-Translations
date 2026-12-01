상대론적 라머 효과로 광자 빔을 생성할 때까지 입자 빔을 가속합니다.
따라서 전기적으로 중성인 {dark_purple:입자}와 {dark_green:초점}이 25 미만인 빔은 영향을 받지 않습니다.
{lang:gtnhlanth.tt.beaminfo}
{hr}
작동하려면 {color_amount:32,000 {var:fluidUnit}/s}의 {color_cold:냉각제}가 필요하며, {color_hot:고온 냉각제}로 배출됩니다.
{lang:gtnhlanth.tt.coolant.oxygen}
{lang:gtnhlanth.tt.coolant.nitrogen}
{lang:gtnhlanth.tt.coolant.coolant}
{lang:gtnhlanth.tt.coolant.Scoolant}
{hr}
전력을 높이면 §6출력 빔 속도가 증가합니다.
온도가 낮은 §b냉각제§f를 사용하면 {dark_green:빔 초점}을 더 효과적으로 유지할 수 있습니다.
{light_purple:안테나 케이싱}의 티어를 높이면 기계의 효율이 향상됩니다.
다음 공식의 {blue:에너지}는 모두 keV 단위여야 합니다.
{hr}
{blue:출력 빔 에너지}{color_formula: = {color_note:IR} * {color_note:전력 배율}}
여기서 {color_note:IR}{color_formula: = ({blue:입력 빔 에너지})^(1.13 * ({light_purple:안테나 티어})^(4/9)) / 40,000,000}
그리고 {color_note:전력 배율}{color_formula: = 1 - 0.15^({color_eu_usage:제공된 총 {EU/t}} / (30,384 * ({light_purple:안테나 티어})^2.5))}
{hr}
{dark_green:출력 빔 초점}{color_formula: = ({dark_green:입력 빔 초점} + {color_note:기계 초점})/2.5} if {dark_green:입력 빔 초점} &gt; {color_note:기계 초점}
{dark_green:출력 빔 초점}{color_formula: = {dark_green:입력 빔 초점} * {color_note:기계 초점}/100} if {dark_green:입력 빔 초점} &lt;= {color_note:기계 초점}
여기서 {color_note:기계 초점}{color_formula: = max(10, min(90, 1.5^(12 - {color_cold:냉각제 온도}/40)))}
{hr}
{gold:출력 빔 속도}{color_formula: = floor(2.5^({light_purple:안테나 티어}) * sqrt({color_eu_usage:제공된 총 {EU/t}}) * {gold:입력 빔 속도}/15,000)}