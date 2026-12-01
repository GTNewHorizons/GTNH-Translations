全部の問題を解(溶)こう！
{hr}
必要に応じて {aqua:塩基} を追加して、{light_purple:効率}を高めることが可能
{aqua:水酸化ナトリウム} {aqua:{var:sodium_hydroxide_rate}/min} : {light_purple:{var:sodium_hydroxide_eff}%}
{aqua:水酸化カリウム} {aqua:{var:potassium_hydroxide_rate}/min}: {light_purple:{var:potassium_hydroxide_eff}%}
{aqua:水酸化セシウム} {aqua:{var:caesium_hydroxide_rate}/min} : {light_purple:{var:caesium_hydroxide_eff}%}
{aqua:水酸化フランシウム} {aqua:{var:francium_hydroxide_rate}/min} : {light_purple:{var:francium_hydroxide_eff}%}
{hr}
酸を消費することで{dark_green:有毒な残留物}が発生
{dark_green:有毒な残留物}が{dark_aqua:容量}を超過すると機械が{color_danger:爆発}する
毎Tick、{dark_green:有毒な残留物}が{green:0.05 * 燃料密度 ({EU}/{L})^0.8 * 燃料消費 ({L}) * {var:residue_rand_min}-{var:residue_rand_max}の乱数} 増加
毎Tick、{dark_green:有毒な残留物}が{green:崩壊係数 * 崩壊強化 * 有毒な残留物^0.08} 減少
{yellow:有毒な残留物はマルチブロックが無効な場合、10分の1の速度で減少する}
{hr}
{blue:崩壊強化}は{blue:ロボットアーム}を挿入すると増加し{blue:{var:robot_arm_amount_for_decay_boost}個}で最大になる
{white:崩壊強化 =} {green:ロボットアームの個数の平方根 * N^(ロボットアームのTier - 1)}
{tier-color:arm_tier_low:{VN:arm_tier_low}-}の場合、 {green:N={var:robot_arm_bonus_low}}、{tier-color:arm_tier_high:{VN:arm_tier_high}+}の場合、 {green:N={var:robot_arm_bonus_high}}
毎分{green:ロボットアームの個数 / (45 * (ロボットアームのTier + 1))}の確率で、1つ{blue:ロボットアーム}が消滅
{hr}
この構造物は{color_mode:3段階のTier}を持ち、{blue:崩壊係数}と{dark_aqua:容量}を決定する
{color_mode:T1} : {color_mode:強化無機質マシン外装} : {blue:{var:tier1_decay}} : {dark_aqua:{var:tier1_capacity}}
{color_mode:T2} : {color_mode:精密静止マシン外装} : {blue:{var:tier2_decay}} : {dark_aqua:{var:tier2_capacity}}
{color_mode:T3} : {color_mode:究極静的マシン外装} : {blue:{var:tier3_decay}} : {dark_aqua:{var:tier3_capacity}}