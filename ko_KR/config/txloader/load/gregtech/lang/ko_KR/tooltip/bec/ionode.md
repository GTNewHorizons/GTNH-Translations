아이템을 {gold:{item:gregtech:gt.blockmachines:15756}} 안팎으로 순간이동시킵니다.
조합법 로직은 다른 모든 멀티블록과 동일합니다.
조합법을 시작할 때 응축액이 없어도 됩니다.
{gold:{item:gregtech:gt.blockmachines:15481}}을 사용하여 {gold:{item:gregtech:gt.blockmachines:15756}}에 연결하십시오.
{dark_gray:{hr}}
조합법의 각 아이템 슬롯에는 해당 나나이트 티어가 있습니다.
순간이동 노드가 아이템 슬롯의 작업을 진행하려면 같은 티어 또는 더 높은 티어의 나나이트를 받아야 합니다.
초과 나나이트는 조합법 제작 속도를 선형적으로 높입니다.
요청된 것보다 높은 티어의 나나이트를 공급하면 진행 속도가 {italic:2^(provided tier - requested tier)}배 느려집니다.
이 멀티블록의 {EU/t}는 일시 정지, 정체 또는 속도 저하 상태에서도 일정하게 유지됩니다.
병렬로 제작되는 조합법 하나마다 소비되는 {EU/t}가 선형적으로 증가합니다.
이 멀티블록은 오버클록하지 않습니다.
{dark_gray:{hr}}
매개변수에서 최소 및 최대 병렬 수를 설정하면 조합법 시간을 정확하게 맞출 수 있습니다.
느린 자동화에 맞추기 위해 {gold:{lang:GT5U.gui.text.bec-speed-divisor}} 매개변수로 조합법 속도를 강제로 늦출 수 있습니다.
{dark_gray:{hr}}
{gold:{item:gregtech:gt.blockmachines:15758}}을 사용하여 순간이동 노드가 요청하는 나나이트를 감지할 수 있습니다.
{gold:{item:gregtech:gt.blockmachines:15759}}을 사용하여 순간이동 노드를 일시적으로 정지할 수 있습니다.