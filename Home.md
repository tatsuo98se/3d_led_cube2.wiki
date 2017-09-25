Welcome to the 3d_led_cube2 wiki!

仕様メモ


表示命令
```
show:{
  "orders":[
    {
      "id":"(order_id:)",
      "lifetime":(time for display),
      "param":{
        (order specific parameters.)
      }
    },
    {
    },
    {
    },
    ...
  ]
}[改行]
```

表示中断命令
```
abort[改行]
```

| key | 仕様 |
| ----- | ----- |
| id | LED表示命令を表す識別子。IDの種類は後述 | 
| lifetime | 表示時間(秒)。省略可能。省略時は5 |
| param | order固有のパラメータを指定する。仕様はoderによってことなる |


offset 任意
param idに依存

Order ID 仕様

Order IDは、"object-"から始まるもの、"ctrl-"から始まるもの、"filter-"から始まるものの3つの種類がある。

| order id | 仕様 | パラメータ(param) |
| ----- | ----- | ----- |
| object-0 | all clear | なし |
| object-1 | a dot | なし |
| object-2 | firework | なし |
| object-3 | ripple | なし |
| object-4 | bitmap(16x32) | なし |
| object-5 | dots(100) | なし |


| order id | 仕様 | パラメータ(param) |
| ----- | ----- | ------ |
| ctrl-0 | reserved | なし |
| ctrl-1 | loop until next loop | "count":(loop count). 省略可能。省略時は3と同じ |

| order id | 仕様 | パラメータ(param) |
| ----- | ----- | ------ |
| filter-0 | no filter | なし |
| filter-1 | wave | なし |
| filter-2 | color | なし |

パラメータ仕様

|
object-0 no param
object-1 no param
object-2 no param

object-4 param:{bitmap:"(888)", "depth":}
object-5 no param

ctrl-1 -- (optional) param:{count:(int)} - loopcount default=TBD

filter-0 no param
filter-1 no param
filter-2 no param
filter-3 no param

課題
横方向 = 同時表示の概念
