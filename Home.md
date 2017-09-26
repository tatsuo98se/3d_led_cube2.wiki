Welcome to the 3d_led_cube2 wiki!

# 仕様メモ

## 表示命令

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
| lifetime | 表示時間(秒)。省略可能。省略時は5 |
| param | order固有のパラメータを指定する。仕様はoderによってことなる |


offset 任意
param idに依存

### Order ID 仕様

Order IDは、"object-"から始まるもの、"ctrl-"から始まるもの、"filter-"から始まるものの3つの種類がある。

| order id | 名前 | パラメータ(param) | 仕様概要 |
| ----- | ----- | ----- | ---- |
| object-0 | all clear | なし | 何も表示しない状態にする |
| object-1 | a dot(仮) | なし | ランダムな位置にドット表示するだけ | 
| object-2 | firework(仮) | ランダムな位置に花火(爆発?) |
| object-3 | ripple(仮) | なし | ランダムな位置に波紋 |
| object-4 | bitmap(16x32)(仮) | "bitmap" : (8bit x 3でRGBを表現したビットマップデータをBase64形式にエンコードしたもの), "z":(前後方向の座標) | ビットマップを表示 |


| order id | 名前 | パラメータ(param) |
| ----- | ----- | ------ |
| ctrl-0 | reserved | なし |
| ctrl-1 | loop | "count":(loop count). 省略可能。省略時は3と同じ |

| order id | 名前 | パラメータ(param) |  仕様概要 |
| ----- | ----- | ------ | ----- |
| filter-0 | no filter | なし | フィルターをリセットする |
| filter-1 | wave | なし | 奥行きに対して振幅するフィルター |
| filter-2 | color | なし | 奥行きに対して色を変えるフィルター |

