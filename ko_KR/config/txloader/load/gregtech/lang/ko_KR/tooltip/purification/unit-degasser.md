{aqua:{bold:물 티어: }}{color_tier:{var:tier}}
작동하려면 {color_name:{item:gregtech:gt.metaitem.01:32708}}을 사용하여 정제 플랜트에 연결해야 합니다
{hr}
작업이 시작되면 {color_name:{var:control_hatch}}에서 레드스톤 신호를 출력합니다
조합법을 성공시키려면 신호의 지시를 올바르게 해독해야 합니다
신호를 해독하려면 신호 세기를 0~15의 4비트 숫자로 해석해야 합니다
가장 낮은 비트를 비트 1로, 가장 높은 비트를 비트 4로 지정합니다
{hr}
{white:{bold:비트 1: }}{color_misc:{bold:불활성 기체를 이용한 오존 살포}}
이 비트가 켜져 있으면 기계에 {color_name:불활성 기체}를 주입해야 합니다
주입할 기체를 확인하려면 {color_misc:2-3}비트를 2비트 숫자로 해석해야 합니다
0: {white:{var:gas0_amount} {L} {var:gas0}} / 1: {white:{var:gas1_amount} {L} {var:gas1}} / 2: {white:{var:gas2_amount} {L} {var:gas2}} / 3: {white:{var:gas3_amount} {L} {var:gas3}}
{hr}
{white:{bold:비트 2: }}{color_misc:{bold:초전도 탈이온화}}
이 비트가 켜져 있으면 {white:녹은 초전도체 기초 물질}을 {white:{var:supercon_amount} {L}} 주입해야 합니다
더 높은 티어의 초전도체를 사용하면 추가 출력이 제공됩니다
출력 배율: {tier-color-name:tier0}: {white:{var:mult0}x} / {tier-color-name:tier1}: {white:{var:mult1}x} / {tier-color-name:tier2}: {white:{var:mult2}x} / {tier-color-name:tier3}: {white:{var:mult3}x} / {tier-color-name:tier4}: {white:{var:mult4}x}
{hr}
{white:{bold:비트 3: }}{color_misc:{bold:중력으로 생성된 차등 진공 추출}}
이 비트가 켜져 있으면 {white:{var:catalyst}}을 {white:{var:catalyst_amount} {L}} 주입해야 합니다
{hr}
{white:{bold:비트 4: }}{color_misc:{bold:셀도니안 정착 과정}}
이 비트가 켜져 있으면 다른 모든 비트는 {color_note:무시하고} 아무것도 주입하지 마십시오
{hr}
{white:{bold:비트 없음: }}{color_misc:{bold:기계 과부하}}
드물게 기계가 과부하되어 제어 신호를 전혀 출력하지 않을 수 있습니다
기계 손상을 방지하려면 {color_cold:{var:coolant_amount} {L}}의 {color_cold:{var:coolant}}를 주입하십시오
{hr}
전체 신호를 올바르게 해독해야만 조합법이 성공합니다
신호에서 요청하지 않은 유체를 하나라도 주입하면 조합법이 항상 무효화됩니다
{hr}
{aqua:{italic:수질 정화의 마지막 전 단계인 7단계는 복잡하고 불규칙한 일련의}}
{aqua:{italic:과정으로, 이전 단계에서 사용한 오염 제거제가 남긴 잔류 물질을 제거하도록 설계되었습니다.}}
{aqua:{italic:여기에는 에너지 이온, 산, 정화제 또는 기체 등이 포함됩니다. 탈기 장치가 물에서}}
{aqua:{italic:감지한 물질에 따라 위의 과정을 완료하는 데 필요한 다양한 재료를 요청합니다.}}