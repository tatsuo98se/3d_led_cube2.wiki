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
| lifetime | |
| param | |


offset 任意
param idに依存


object-0 -- all clear
object-1 -- a dot
object-2 -- firework
object-3 -- ripple
object-4 -- bitmap(16x32)
object-5 -- dots(100)


ctrl-0 -- reserved
ctrl-1 -- loop until next loop


filter-0 -- no filter
filter-1 -- wave 
filter-2 -- color
filter-3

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
