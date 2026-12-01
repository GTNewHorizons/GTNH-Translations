24時間毎に合計容量の1%相当の電力を失う
受動的な電力喪失の上限は{VNF:minWirelessCapacitorTier}キャパシター毎に{red:{var:maxPassiveDrain}} {EU/t}
受動的な電力喪失はキャパシターTier毎に{color_danger:{var:wirelessCapPassiveDrainTierMultiplier}}倍に増加する
受動的な電力喪失はメンテナンス要求毎に倍増する
{hr}
ガラスのTierはキャパシターの最高Tier - {var:glassTiersBelowCellAllowed}以上でなければならない
キャパシターを追加または改良することで容量を増やせる
{hr}
無線モードはドライバーで右クリックすることで有効化できる
このモードは{TC:minWirelessCapacitorTier:{VN:minWirelessCapacitorTier}+}のキャパシターを含んでいる必要がある
無線モード時、{blue:{var:rebalanceTicks}} tick毎にLSCは無線EUネットワークに対して再調整を試みる
蓄電量が{red:{var:wirelessEuCap}} ({VNF:minWirelessCapacitorTier}) {EU}より少ない場合、ネットワークから受電する
多い場合、{dark_red:{bold:{underline:全ての余剰}}}{EU}をネットワークに送り、自身から消去する
これは拠点を止めてしまう可能性があるので気を付けてください
この閾値はキャパシティーTier毎に{color_danger:{var:wirelessCapTierMultiplier}}倍に増加する