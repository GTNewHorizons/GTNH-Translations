{aqua:{bold:물 티어: }}{color_tier:{var:tier}}
작동하려면 {color_name:{item:gregtech:gt.metaitem.01:32708}}을 사용해 정화 플랜트에 연결해야 합니다.
{hr}
작동을 시작하면 {color_name:{var:control_hatch}}에서 레드스톤 신호를 출력합니다.
조합법을 성공시키려면 신호에 담긴 지시를 올바르게 해독해야 합니다.
신호를 해독하려면 신호 강도를 0~15의 4비트 수로 해석하십시오.
가장 낮은 비트를 비트 1, 가장 높은 비트를 비트 4로 간주하십시오.
{hr}
{white:{bold:비트 1: }}{color_misc:{bold:불활성 기체를 이용한 오존 살포}}
이 비트가 켜져 있으면 기계에 {color_name:불활성 기체}를 넣어야 합니다.
넣을 기체를 확인하려면 비트 {color_misc:2-3}을 2비트 수로 해석하십시오.
0: {white:{var:gas0_amount} {L} {var:gas0}} / 1: {white:{var:gas1_amount} {L} {var:gas1}} / 2: {white:{var:gas2_amount} {L} {var:gas2}} / 3: {white:{var:gas3_amount} {L} {var:gas3}}
{hr}
{white:{bold:비트 2: }}{color_misc:{bold:초전도 탈이온화}}
이 비트가 켜져 있으면 {white:{var:supercon_amount} {L}}의 {white:녹은 초전도체 기반 물질}을 넣어야 합니다.
더 높은 티어의 초전도체를 사용하면 추가 출력이 제공됩니다.
출력 배율: {tier-color-name:tier0}: {white:{var:mult0}x} / {tier-color-name:tier1}: {white:{var:mult1}x} / {tier-color-name:tier2}: {white:{var:mult2}x} / {tier-color-name:tier3}: {white:{var:mult3}x} / {tier-color-name:tier4}: {white:{var:mult4}x}
{hr}
{white:{bold:비트 3: }}{color_misc:{bold:중력 생성 차등 진공 추출}}
이 비트가 켜져 있으면 {white:{var:catalyst_amount} {L}}의 {white:{var:catalyst}}를 넣어야 합니다.
{hr}
{white:{bold:비트 4: }}{color_misc:{bold:셀도니안 정착 과정}}
이 비트가 켜져 있으면 다른 모든 비트는 {color_note:무시하고} 아무것도 넣지 마십시오.
{hr}
{white:{bold:비트 없음: }}{color_misc:{bold:기계 과부하}}
드물게 기계가 과부하되어 제어 신호를 전혀 출력하지 않을 수 있습니다.
기계 피해를 방지하려면 {color_cold:{var:coolant_amount} {L}}의 {color_cold:{var:coolant}}를 넣으십시오.
{hr}
신호 전체를 올바르게 해독해야만 조합법을 성공시킬 수 있습니다.
신호에서 요청하지 않은 유체를 넣으면 조합법이 항상 무효 처리됩니다.
{hr}
{aqua:{italic:수질 정화의 일곱 번째이자 마지막 전 단계는 이전 단계에서 오염 제거제가 남긴}}
{aqua:{italic:잔류 물질을 제거하기 위해 설계된 복잡하고 불규칙한 일련의 과정입니다. 여기에는}}
{aqua:{italic:에너지 이온, 산, 정화제 또는 기체 등이 포함됩니다. 탈기 장치는 물에서 감지한 물질에}}
{aqua:{italic:따라 위의 과정을 완료하기 위한 다양한 재료를 요청합니다.}}