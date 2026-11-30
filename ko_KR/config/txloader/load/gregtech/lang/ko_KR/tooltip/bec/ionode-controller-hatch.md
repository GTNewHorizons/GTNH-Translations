기계 유형: {color_machine_type:BEC 해치}
{color_mode:일시 정지 제어}
해치가 레드스톤 신호를 받으면 {color_key:{item:gregtech:gt.blockmachines:15757}}을(를) 일시적으로 정지합니다.
노드는 즉시 정지하거나 다음 단계에 진입할 때 정지할 수 있습니다.
정지된 노드는 응축액을 소모하지 않고 오염 물질로 인해 실패하지 않지만, 전력은 계속 소모합니다.
새 조합법을 시작할 수도 있지만, 진행이 시작되기 직전에 바로 대기 상태가 됩니다.
{hr}
{color_mode:병렬 제어}
조합법을 처리할 때 {color_key:{item:gregtech:gt.blockmachines:15757}}의 최대 병렬 수를 제어합니다.
{color_mechanic:가수} 값은 수신한 레드스톤 신호의 세기에 따라 결정됩니다.
{color_mechanic:지수} 값은 공급된 유령 회로 번호에 따라 결정됩니다.
{color_parallel:병렬 수}{color_formula: = 가수 × 16^지수}
여러 개의 {color_key:{item:gregtech:gt.blockmachines:15759}}을(를) 사용할 수 있으며, 각 해치의 {color_parallel:병렬 수} 값이 모두 합산됩니다.