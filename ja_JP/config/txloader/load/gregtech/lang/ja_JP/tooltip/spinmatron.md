モード: {light_purple:Light} | {blue:Standard} | {dark_green:Heavy}
{hr}
並列処理数: {color_parallel:{var:parallels}} (合計{color_name:タービン}Tier1毎)
速度: {color_speed:{var:speed}%}
電力消費量: {color_efficiency:{var:eu_eff}%}
{color_name:巨大以外のタービン}は効率を減少させる
{color_name:構造体}Tier毎に{color_name:タービンスロット}を{var:slots_per_tier}つ獲得
稼働には{aqua:(レシピTier * {var:fluid_per_tier} {L}/s)}の《{color_key:灯油}／Kerosene》が必要
代わりに{color_key:生体触媒式推進用流体}を供給すると並列処理数が{color_parallel:{var:tier2_mult}倍}
{color_note:オーバークロックはハッチTier + 1まで利用可能}
{hr}
{light_purple:Lightモード}:
- 速度ボーナス: {color_speed:+{var:light_speed}%}
- 最高レシピTier: {aqua:(電圧Tier - {var:light_offset})}
{hr}
{blue:Standardモード}: 通常の動作
{hr}
{dark_green:Heavyモード}: {color_key:生体触媒式推進用流体}が必要
- {color_parallel:並列処理数}が{color_parallel:{var:heavy_div}で割られる}
- {red:電力消費量}が{red:{var:heavy_eu}倍}
- {light_purple:無制限のオーバークロック}
- 一部のレシピは{dark_green:Heavyモード}が{dark_red:必要}