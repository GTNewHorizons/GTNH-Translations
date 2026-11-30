당신의 벌에게 이상적인 보금자리입니다.
{color_mode:입력 모드}:
- 전력을 소비하지 않습니다. 여왕벌을 {color_name:입력 버스}에 넣어 내부 버퍼에 저장합니다.
{hr}
{color_mode:출력 모드}:
- 전력을 소비하지 않습니다. 벌을 {color_name:출력 버스}로 반환합니다.
- {color_note:주의하십시오. 벌을 쉽게 소멸시킬 수 있습니다.}
{hr}
{color_mode:작동 모드}:
- {color_mechanic:일반}:
  - 작동당 {color_time:{var:normal_seconds}초}, 벌 속도 {color_amount:{var:bee_acceleration}배}
  - 여왕벌당 {color_amperage:1} {VNF:normalTier} 암페어를 사용합니다.
  - 생산 업그레이드 {color_amount:8}개와 {color_name:유전 안정제}가 적용됩니다.
  - 완벽한 환경을 시뮬레이션합니다.
  - {color_key:로열 젤리}는 젤리당 {color_amount:{var:jelly_bonus}%}의 산출량을 제공하며, 최대 {color_amount:{var:max_jelly_bonus}%}까지 적용됩니다. (작동할 때마다 벌마다 소비됩니다.)
- {color_mechanic:분봉}:
  - 여왕벌 {color_amount:1}마리만 가능하며, {color_name:비천한 공주벌}을 천천히 생산합니다.
  - 작동당 {color_amount:{var:swarmer_jelly_cost}} {color_key:로열 젤리}
  - 기본 시간 {color_time:{var:swarmer_seconds}초}, {color_amperage:1} {VNF:swarmerTier} 암페어
  - {color_mechanic:오버클럭 가능}
{hr}
{color_name:드라이버}로 컨트롤러를 우클릭하여 {color_mode:모드}(입력/출력/작동)를 변경합니다.
{color_name:드라이버}로 컨트롤러를 Shift-우클릭하여 {color_mechanic:작동 모드}(일반/분봉)를 변경합니다.