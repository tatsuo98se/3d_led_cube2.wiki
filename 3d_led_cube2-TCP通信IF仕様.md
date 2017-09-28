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


### Order ID 仕様

以下を参照
[[3d_led_cube2 コンテンツ一覧|3d_led_cube2_orders_list]]

## 例

filter-wave, object-fill, ctrl-loop, object-ripple の順番で表示命令
filter-waveがかかり、以降のobjectを表示。ctrl-loopのループ命令の作用により、object-rippleは3回表示される

```
show:{  "orders":[{"id":"filter-wave"},{"id":"object-fill"},{"id":"ctrl-loop"},{"id":"object-ripple"}] }\n
```
