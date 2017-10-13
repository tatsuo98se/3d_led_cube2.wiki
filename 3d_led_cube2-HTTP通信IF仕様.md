## 表示命令

### showの場合

HTTP POST  
http://(サーバーのIP)/api/show

以下はコンテンツとして送信する
```
{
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
### abortの場合

HTTP POST  
http://(サーバーのIP)/api/abort



### JSON命令の基本構成
```
{"orders":[{"id":"(Order ID 1")}, {"id":(Order ID 2)},....]}
```

### Order ID 仕様

以下を参照
[[3d_led_cube2 コンテンツ一覧]]

## 例

filter-wave, object-fill, ctrl-loop, object-ripple の順番で表示命令
filter-waveがかかり、以降のobjectを表示。ctrl-loopのループ命令の作用により、object-rippleは3回表示される


HTTP POST  
http://(サーバーのIP)/api/show

```
{"orders":[{"id":"filter-wave"},{"id":"object-fill"},{"id":"ctrl-loop"},{"id":"object-ripple"}] }
```
