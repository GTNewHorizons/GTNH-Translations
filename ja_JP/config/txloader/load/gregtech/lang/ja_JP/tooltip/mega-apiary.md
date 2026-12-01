蜂にとって理想の住処
{color_mode:搬入モード}:
- 電力は消費せず、女王蜂を{color_name:入力バス}に入れると内部バッファに送る
{hr}
{color_mode:搬出モード}:
- 電力は消費せず、蜂を{color_name:出力バス}に返す
- {color_note:蜂が消去されないよう注意してください}
{hr}
{color_mode:生産モード}:
- {color_mechanic:通常}:
  - 1回の稼働は{color_time:{var:normal_seconds}秒}で、{color_amount:{var:bee_acceleration}倍}の速度
  - 女王蜂毎に{VNF:normalTier} {color_amperage:1}アンペア消費
  - {color_amount:8個}の生産アップグレードと{color_name:遺伝子安定化アップグレード}が適用されている
  - 完璧な環境を再現する
  - {color_key:ローヤルゼリー}は生産量を{color_amount:{var:max_jelly_bonus}%}を上限に1個につき{color_amount:{var:jelly_bonus}%}増やす(稼働毎、1匹毎に消費)
- {color_mechanic:群飛}:
  - {color_amount:1匹}の女王のみで、ゆっくりと{color_name:遺伝子汚染王女蜂}を生産する
  - 稼働毎に{color_amount:{var:swarmer_jelly_cost}個}の{color_key:ローヤルゼリー}を使用
  - {VNF:swarmerTier} {color_amperage:1アンペア} {color_time:{var:swarmer_seconds}秒}が基となる
  - {color_mechanic:オーバークロックが利用可能}
{hr}
本体に{color_name:ドライバー}を右クリックで{color_mode:モード}の変更が可能 (搬入/搬出/生産)
本体に{color_name:ドライバー}をShift+右クリックで{color_mechanic:生産モード}の変更が可能(通常/群飛)