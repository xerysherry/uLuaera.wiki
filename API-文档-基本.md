API 参考说明
===========

目录
----
##### 基本
* [*function* Color(name)](#Color1)
* [*function* Color(r, g, b, a)](#Color2)
* [*function* GetWordCount(str, richedit)](#GetWordCount)
* [*function* GetDisplayLength(str, fontsize, richedit)](#GetDisplayLength)
* [*function* GetStringBar(str, count)](#GetStringBar)
* [*function* Space(count)](#Space)
* [*function* StrConv(str, convmode)](#StrConv)

说明
---

#### *function* <tag id=Color1>Color</tag>(name)
> name: 颜色名，或者使用编码#RRGGBBAA

颜色定义函数
<tag id=color_list>有效颜色名:</tag>
|名字|说明|
|:----:|:----:|
|white | 白色|
|black | 黑色|
|blue | 蓝色|
|clear | |
|gray | 灰色|
|grey | 灰色|
|green | 绿色|
|magenta | 紫红色|
|red | 红色|
|yellow | 黄色|
```lua
    Color("red")
    Color("#ff00ff")
```

#### *function* <tag id=Color2>Color</tag>(r, g, b, a=1)
> r: 数值, R通道, [0, 1]
> g: 数值, G通道, [0, 1]
> b: 数值, B通道, [0, 1]
> a: 数值, Alpha通道, 默认值为1, [0, 1]

颜色定义函数  
```lua
Color(1, 1, 1)
```
  
#### *function* <tag id=GetWordCount>GetWordCount</tag>(str, richedit=false)
> str: 字符串, 文本内容
> richedit: 布尔型, 是否启用富文本(默认为false)

计算文本字符数。小于0x7f的字符计为1，另外计为2
```lua
local count = GetWordCount("Hello World!")
```

#### *function* <tag id=GetDisplayLength>GetDisplayLength</tag>(str, fontsize=[Config.FontSize], richedit=false)
> str: 字符串, 文本内容
> richedit: 布尔型, 是否启用富文本(默认为false)
> fontsize: 数值型, 字体尺寸(默认为当前字体尺寸)

计算文本宽度。
```lua
local width = GetDisplayLength("Hello World!")
```

#### *function* <tag id=GetStringBar>GetStringBar</tag>(str, count)
> str: 字符串, 文本内容
> count: 数值, 数量

生成一个文本条
```lua
local bar1 = GetStringBar("*", 10) -- bar = "**********"
local bar1 = GetStringBar("-", 20) -- bar = "--------------------"
```

#### *function* <tag id=Space>Space</tag>(count)
> count: 数值, 空格数量

生成空格数量

#### *function* <tag id=StrConv>StrConv</tag>(str, convmode)
> str: 字符串, 文本内容, 需要转换的字符串
> convmode: 值枚举, 转换枚举

字符串按模式转换

|枚举|转换模式|
|:--:|:---:|
|STRCONV_UPPER|转换为大写|
|STRCONV_LOWER|转换为小写|
|STRCONV_WIDE|转换为宽字符|
|STRCONV_NARROW|转换为窄字符|

```lua
local str1 = StrConv("ABC123", STRCONV_LOWER) -- str1 = "abc123"
local str2 = StrConv("ABC123", STRCONV_WIDE) -- str2 = "ＡＢＣ１２３"
```
