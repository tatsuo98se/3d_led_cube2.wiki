
Order IDは、"object-"から始まるもの、"ctrl-"から始まるもの、"filter-"から始まるものの3つの種類がある。

#### object - 表示系

##### 共通パラメータ (省略可能)
- lifetime : 表示時間を秒で指定する。省略時は、オブジェクトに依存する
- overlap - true: 後続のオブジェクトと重ねて表示する。省略時はfalseと同じ

##### 個別パラメータ

| order id | パラメータ(param) | 仕様概要 | 担当・実装状況 |
| ----- |  ----- | ---- | ---- |
| object-clear |  なし | 何も表示しない状態にする |  実装済み |
| object-fill | なし | 赤で塗りつぶし | 実装済み |
| object-ripple |  なし | ランダムな位置に波紋 |実装済み |
| object-mario | なし | マリ◯を表示 | 実装済み |
| object-mario-run1 | thick | 走っている状態のマリ◯1 | 実装済み |
| object-mario-run2 | thick | 走っている状態のマリ◯2 | 実装済み |
| object-mario-jump | thick | ジャンプ状態のマリ◯2 | 実装済み |
| object-s-mario | なし | スーパーマリ◯を表示 | 実装済み |
| object-s-mario-run1 | thick | 走っている状態のスーパーマリ◯1 | 実装済み |
| object-s-mario-run2 | thick | 走っている状態のスーパーマリ◯2 | 実装済み |
| object-star | なし | 3Dの星 | 実装済み |
| object-heart | なし | 3Dのハート | 実装済み |
| object-mario-run-anime | なし | 走るマ◯オ(アニメ) | 実装済み |
| object-mario-jump-anime | なし | ジャンプマ◯オ(アニメ) | 野口 実装済み |
| object-mario-runandjump-anime | なし | 走ってジャンプするマ◯オ(アニメ) | 野口 実装済み |
| object-drop-mushroom | なし | なんか巨大化できそうなキノコが落ちてくる | 福島 実装済み |
| object-bitmap | bitmap(16x32) | "bitmap" : (画像ファイル自体をBase64形式にエンコードしたもの), "z":(前後方向の座標)にビットマップを表示  | 実装済み |
| object-cube | なし | 森さんコンテンツのCUBE。四角が外に広がり続ける | 野口 実装済み |
| object-sphere | なし | 森さんコンテンツのSPHERE。丸が外に広がり続ける | 野口 実装済み |
| object-skewed-cube | なし | 森さんコンテンツのSKEWED CUBE。<br>横回転しながら四角が外に広がり続ける | 野口 実装済み |
| object-skewed-sphere | なし | 森さんコンテンツのSKEWED SPHERE。<br>横回転しながら丸が外に広がり続ける | 野口 実装済み |
| object-repbang | なし | 森さんコンテンツのRepBang。散って集まってまた散って | 野口 実装済み |
| object-fireworks | なし | 森さんコンテンツのfireworks。花火 | 福島 実装済み |
| object-balls | なし | 森さんコンテンツのballs。ボール群がCubeの中 | 福島 実装済み |
| object-xxx |  | (動作概要) | 福島 調査中 |


#### ctrl - 制御系

| order id | パラメータ(param) |
| ----- | ------ |
| ctrl-loop | "count":(loop count). 省略可能。省略時は3と同じ。指定した場合は、ctrl-loopで挟まれた命令を繰り返し実行 |
| ctrl-overlap | "time":(オブジェクト間を重ねる秒数). 省略可能。省略時は2秒 |
| ctrl-inout-effect | オブジェクトの切り替わり時のエフェクト。徐々にアルファチャネルの値を変える |
| ctrl-filter-clear | 現在有効のフィルターをすべて削除 |

#### filter - フィルター・エフェクト系

| order id |  パラメータ(param) |  仕様概要 | 担当・実装状況 |
| ----- | ------ | ----- | ----- |
| filter-hsv |  なし | 奥行きに対して色を変えるフィルター | 実装済み |
| filter-wave |  なし | 奥行きに対して振幅するフィルター | 実装済み |
| filter-flat-wave |  なし | 奥行きに対して振幅するフィルター。２次元にまるめる | 実装済み |
| filter-skewed |  | y軸を中心に回る | 福島 実装済み |
| filter-jump |  | ジャンプする | 福島 実装済み |
| filter-rainbow |  | 色を虹色にする | 福島 実装済み |
| filter-bk-mountain |  | 山の背景を表示 | 福島 実装済み |
| filter-bk-grass |  | 草原の背景 | 福島 実装済み |
| filter-bk-cloud |  | 雲の背景 | 福島 実装済み |
| filter-bk-wave |  | 海の背景 | 福島 実装済み |
| filter-bk-snows |  | 雪の背景 | 福島 実装済み |
