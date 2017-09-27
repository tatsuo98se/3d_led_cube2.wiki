Welcome to the 3d_led_cube2 wiki!

# ledフレームワークのTCP通信仕様

## 表示命令

※以下は見やすくするため、改行しているが、実際のコードではJsonに改行を含めないこと※

showの場合
```
show:{
  "orders":[
    {
      "id":"(order id)",
      "lifetime":(time for display),
      "param":{
        (order specific parameters.)
      }
    },
      "id":"(order id)",
      "lifetime":(time for display),
      "param":{
        (order specific parameters.)
      }    {
    },
    ...
  ]
}[改行(\n)]
```
abortの場合

```
abort[改行(\n)]
```

### 基本構成
```
(命令部):(オペランド)
```
※ ":"以降のオペランドは、命令部の種類によって省略可能

### 命令部
| 命令部 | オペランド | 概要 |
| ------ | -------- | ----- |
| show   | jsonのオペランド   | jsonの内容をLED CUBEに表示 |
| abort | なし | 実行中のshowを中断する | 

## showのオペランド

| key | 仕様 |
| ----- | ----- |
| id | LED表示命令を表す識別子。IDの種類は後述 | 
| lifetime | 表示時間(秒)。省略可能。省略時は5。objectのみ有効 |
| param | order固有のパラメータを指定する。仕様はoderによって異なる |


offset 任意
param idに依存

### Order ID 仕様

Order IDは、"object-"から始まるもの、"ctrl-"から始まるもの、"filter-"から始まるものの3つの種類がある。

#### object - 表示系

| order id | パラメータ(param) | 仕様概要 |
| ----- |  ----- | ---- |
| object-clear |  なし | 何も表示しない状態にする |
| object-fill | なし | 赤で塗りつぶし | 
| object-ripple |  ランダムな位置に波紋 |
| object-mario | なし | マリ◯を表示 |
| object-mario-run1 | なし | 走っている状態のマリ◯1 |
| object-mario-run2 | なし | 走っている状態のマリ◯2 |
| object-bitmap | bitmap(16x32) | "bitmap" : (画像ファイル自体をBase64形式にエンコードしたもの), "z":(前後方向の座標) | ビットマップを表示 |

#### ctrl - 制御系

| order id | パラメータ(param) |
| ----- | ------ |
| ctrl-loop | "count":(loop count). 省略可能。省略時は3と同じ。指定した場合は、ctrl-loopで挟まれた命令を繰り返し実行 |

#### filter - フィルター・エフェクト系

| order id |  パラメータ(param) |  仕様概要 |
| ----- | ------ | ----- |
| filter-clear |  なし | フィルターをリセットする |
| filter-wave |  なし | 奥行きに対して振幅するフィルター |
| filter-hsv |  なし | 奥行きに対して色を変えるフィルター |

## 例

filter-wave, object-fill, ctrl-loop, object-ripple の順番で表示命令
filter-waveがかかり、以降のobjectを表示。ctrl-loopのループ命令の作用により、object-rippleは3回表示される

```
show:{  "orders":[{"id":"filter-wave"},{"id":"object-fill"},{"id":"ctrl-loop"},{"id":"object-ripple"}] }\n
```
