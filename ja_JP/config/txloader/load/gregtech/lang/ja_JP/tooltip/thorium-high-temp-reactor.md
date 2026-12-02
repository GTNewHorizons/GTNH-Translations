TRISO型被覆燃料粒子の放射性崩壊で冷却材を加熱する
{gold:{var:min_pebbles}個}以上の《{gold:被覆燃料粒子}／Pebble》と{yellow:{var:helium} {L}}以上の{yellow:ヘリウム}で稼働開始
被覆燃料粒子が{var:max_pebbles}個未満になると効率が低下
{hr}
効率が低い場合、過熱冷却材の生産量が減り、電力消費量が増える
{color_eu_usage:電力消費量({EU/t})}{color_formula: = {var:power_usage} / 効率}
{color_hot:過熱冷却材({L}/t)}{color_formula: = {var:coolant_rate} * 効率}
{hr}
1回の稼働は被覆燃料粒子の量に関わらず{light_purple:{var:duration}時間}
稼働開始時、貯蔵量の{gold:{var:consumption}%}の{gold:被覆燃料粒子}と全ての{yellow:ヘリウム}を消費
稼働終了時、使用済みTRISO型被覆燃料粒子を排出
稼働中に冷却材が切れた場合でも問題は無い