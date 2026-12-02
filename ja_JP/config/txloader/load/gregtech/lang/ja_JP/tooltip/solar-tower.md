未来のためのグリーンエネルギーに貢献しよう
周囲の1-5つの{color_name:太陽光反射板}の輪で熱を生み出す
ソーラーリフレクターを増やすとより多くの熱を集め、冷却材の流れも大きくなる
最大熱量は{color_hot:100,000}で、これに達しても危険はない
{hr}
{var:cycle}秒毎に1:1の比率で{color_cold:蓄熱用溶融塩(冷却済み)}を{color_hot:蓄熱用溶融塩(加熱済み)}に変換する
1{L}の変換毎に1の熱量を消費し、0は下回らない
余剰分の蓄熱用溶融塩(冷却済み)は消費されない
{hr}
変換は{color_hot:熱量}が{color_formula:{var:threshold}}以上かつ{color_efficiency:効率}が100%のときにのみ行われる
効率は{color_efficiency:0%}から始まり、10秒毎に{color_efficiency:+1%}上昇する
{hr}
{color_hot:熱効率}{color_formula: = 1 - (熱量 - {yellow:{var:center}})^{var:exp} / {var:coefficient}}、{yellow:{var:center}}で最大効率
{color_hot:熱量/サイクル}{color_formula: = 太陽光反射板 * {color_hot:熱効率} * ({var:loss} + 2^(輪の数 - 1)) - {var:loss}}
{yellow:熱の増加量は雨天時は半分、夜間は0になる}