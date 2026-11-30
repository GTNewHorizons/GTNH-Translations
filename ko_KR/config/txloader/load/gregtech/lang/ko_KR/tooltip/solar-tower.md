미래를 위한 녹색 에너지 기여
열을 생성하려면 {color_name:태양 반사경}을 1~5겹으로 둘러야 합니다.
태양 반사경이 많을수록 열 획득량과 전체 냉각수 처리량이 증가합니다.
최대 {color_hot:100,000 열}까지 도달할 수 있지만, 그 과정에서 위험이나 문제가 발생하지 않습니다.
{hr}
{color_cold:차가운 태양염}을 {color_hot:뜨거운 태양염}으로 매 {var:cycle}s마다 1:1 비율로 변환합니다.
변환된 1{L}마다 열이 0이 될 때까지 1씩 감소합니다.
남는 차가운 태양염은 소비되지 않습니다.
{hr}
{color_hot:열}{color_formula: >= {var:threshold}}이고 {color_efficiency:효율}{color_formula: = 100%}일 때만 변환이 진행됩니다.
효율은 {color_efficiency:0%}에서 시작하며, 10s마다 {color_efficiency:+1%}씩 증가합니다.
{hr}
{color_hot:열 효율}{color_formula: = 1 - (열 - {yellow:{var:center}})^{var:exp} / {var:coefficient}}, 최댓값은 {yellow:{var:center}}입니다.
{color_hot:열/주기}{color_formula: = 태양 반사경 * {color_hot:열 효율} * ({var:loss} + 2^(고리 - 1)) - {var:loss}}
{yellow:비가 오면 열 획득량은 절반으로 줄고, 밤에는 비활성화됩니다.}