目录
----

* [*function* JsonEncode(value)](#JsonEncode)
* [*function* JsonDecode(json)](#JsonDecode)

说明
----

#### *function* <tag id=JsonEncode>JsonEncode</tag>(value)
> value: 数据

Json编码

```lua
local json = JsonEncode({1, 2, 3}) -- "[1, 2, 3]"
```

#### *function* <tag id=JsonDecode>JsonDecode</tag>(json)
> json: 字符串, json文本

Json解码

```lua
local t = JsonDecode("[1, 2, 3]") -- t = {1, 2, 3}
```
