특정 플라즈마를 연소해 전력을 생성합니다.
{hr}
컨트롤러에서 {color_name:플라즈마 소모율}을 각 플라즈마의 최대치까지 설정합니다. 설정한 양은 각 {color_amount:주기}가 시작될 때 소모됩니다.
{color_name:배율}을 설정하면 {color_amount:주기 시간}과 {color_amount:소모량}이 비례하여 증가합니다.
각 플라즈마는 고유한 {color_voltage:밀도 ({EU}/{L})}를 가지며, 연소되는 모든 플라즈마에 {color_name:버프}를 제공합니다.
{hr}
{gold:포스}, {blue:루나이트}, {dark_purple:천상의 텅스텐}의 버프는 {color_amount:소모율}에 따라 변합니다: {color_mechanic:실제 버프 =} {white:기본 버프 * (현재 / 최대)}
{color_amount:{var:force_max_dr} {L}/s}의 {gold:포스} : {color_voltage:{var:force_density}} : {color_mechanic:+{var:force_max_boost}%} {EU}/{L}
{color_amount:{var:runite_max_dr} {L}/s}의 {blue:루나이트} : {color_voltage:{var:runite_density}} : {color_mechanic:{var:runite_max_boost}%}의 플라즈마를 소모하지 않을 확률
{color_amount:{var:celestial_max_dr} {L}/s}의 {dark_purple:천상의 텅스텐} : {color_voltage:{var:celestial_density}} : {color_mechanic:+{var:celestial_max_boost}%} {EU}/{L}, {color_mechanic:+{var:celestial_max_boost}%}의 플라즈마를 소모하지 않을 확률
{color_amount:{var:orikalkum_max_dr} {L}/s}의 {dark_red:오리칼쿰} : {color_voltage:{var:orikalkum_density}} : {color_mechanic:버프 배율 =} {white:max(1, {var:orikalkum_max_multiplier} * 현재 / 최대)}
{hr}
{gold:포스}, {blue:루나이트}, {dark_purple:천상의 텅스텐} 플라즈마가 공급되는 경우:
플라즈마를 연소한 양 {var:residue_divisor}{L}당 {var:residue_output_amount}{L}의 비율로 {dark_aqua:충돌 잔여물}을 주기적으로 출력합니다.
{color_note:소모된 플라즈마는 녹은 상태로 반환되지 않습니다.}
{hr}