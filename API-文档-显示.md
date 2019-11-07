目录
----
* [*function* Print(str)](#Print)
* [*function* PrintLn(str)](#PrintLn)
* [*function* PrintF(format, ...)](#PrintF)
* [*function* PrintFLn(format, ...)](#PrintFLn)
* [*function* PrintT(t, align, str)](#PrintT)
* [*function* PrintTLn(t, align, str)](#PrintTLn)
* [*function* PrintTF(t, align, format, ...)](#PrintTF)
* [*function* PrintTFLn(t, align, format, ...)](#PrintTFLn)
* [*function* Image(name, x, y, w, h, tiled)](#Image)
* [*function* ImageP(name, x, y, tiled)](#ImageP)
* [*function* ImageW(name, w, tiled)](#ImageW)
* [*function* ImageH(name, h, tiled)](#ImageH)
* [*function* ImageS(name, w, h, tiled)](#ImageS)
* [*function* ImagePS(name, x, y, w, h, tiled)](#ImagePS)
* [*function* ImagePS(name, x, y, w, h, tiled)](#ImagePS)
* [*function* Button(code, text)](#Button)
* [*function* ButtonLn(code, text)](#ButtonLn)
* [*function* ButtonF(code, ...)](#ButtonF)
* [*function* ButtonFLn(code, ...)](#ButtonFLn)
* [*function* ButtonT(code, ...)](#ButtonT)
* [*function* ButtonTLn(code, ...)](#ButtonTLn)
* [*function* ButtonTF(code, ...)](#ButtonTF)
* [*function* ButtonTFLn(code, ...)](#ButtonTFLn)
* [*function* ButtonImage(code, ...)](#ButtonImage)
* [*function* ButtonImageP(code, ...)](#ButtonImageP)
* [*function* ButtonImageW(code, ...)](#ButtonImageW)
* [*function* ButtonImageH(code, ...)](#ButtonImageH)
* [*function* ButtonImageS(code, ...)](#ButtonImageS)
* [*function* ButtonImagePS(code, ...)](#ButtonImagePS)
* [*function* RemoveLine(count)](#RemoveLine)
* [*function* Clear()](#Clear)
* [*function* MovePosByPixel(count)](#MovePosByPixel)
* [*function* MovePosByWord(count)](#MovePosByWord)
* [*function* ResetPosByPixel(count)](#ResetPosByPixel)
* [*function* ResetPosByWord(count)](#ResetPosByWord)
* [*function* GetCurrentPos()](#GetCurrentPos)
* [*function* SetAutoLine(line_count)](#SetAutoLine)
* [*function* GetAutoLine()](#GetAutoLine)
* [*function* GetStringLines(str, richedit, count)](#GetStringLines)
* [*function* SetBackgroundColor(name)](#SetBackgroundColor1)
* [*function* SetBackgroundColor(r, g, b, a)](#SetBackgroundColor2)
* [*function* SetBackgroundImage(name, tiled=false, keep_aspect=false)](#SetBackgroundImage)
* [*function* BeginSection(line, clearflag=false)](#BeginSection)
* [*function* EndSection()](#EndSection)
* [*function* GetSectionCurrentLine()](#GetSectionCurrentLine)
* [*function* GetSectionLine()](#GetSectionLine)
* [*function* ClearSectionCurrentLine()](#ClearSectionCurrentLine)

说明
----

#### *function* <tag id=Print>Print</tag>(str)
> str: 字符串, 文本内容

打印字符串
```lua
Print("Hello World!")
```

#### *function* <tag id=PrintLn>PrintLn</tag>(str)
> str: 字符串, 文本内容

打印字符串，并**换行**
```lua
PrintLn("Hello World!")
```
#### *function* <tag id=PrintF>PrintF</tag>(format, ...)
> format: 字符串, 格式化文本
> ...: 可变参数

打印格式化字符串。<tag id="format_table">格式化文本表</tag>

|字符|说明|示例|输出|
|:--:|:--:|:---|:---|
|C|货币|PrintF("{0:C3}", 2)|$2.000|
|F|浮点|PrintF("{0:F3}", 2)|2.000|
|G|常规|PrintF("{0:G}", 2)|2|
|N|用逗号分隔的数值|PrintF("{0:N1}", 250000)|250,000.0|
|P|百分比|PrintF("{0:P}", 0.5)|50.00%|
|E|科学计算法|PrintF("{0:E2}", 100000000)|1.00E+008|
||自定义|PrintF("{0:#.0000}", 1.23)|1.2300|
```lua
PrintF("{0:C3}", 2)
PrintF("{0:F3}", 2)
PrintF("{0:G}", 2)
PrintF("{0:N}", 250000)
PrintF("{0:P}", 0.5)
PrintF("{0:E2}", 100000000)
PrintF("{0:#.0000}", 1.23)
```

#### *function* <tag id=PrintFLn>PrintFLn</tag>(format, ...)
> format: 字符串, 格式化文本
> ...: 可变参数

打印格式化字符串，并**换行**。格式化文本[参考列表](#format_table)。

#### *function* <tag id=PrintT>PrintT</tag>(t, align, str)
> t: 数值, 对其字符数
> align: 数值, 对齐枚举
> str: 字符串, 文本内容

打印对齐文本, 对齐枚举表
|枚举|说明|
|:--:|:--:|
|ALIGN_LEFT|左对齐|
|ALIGN_CENTER|居中对齐|
|ALIGN_RIGHT|右对齐|

```lua
PrintT(20, ALIGN_LEFT, "left")      --"left                "
PrintT(20, ALIGN_CENTER, "center")  --"       center       "
PrintT(20, ALIGN_RIGHT, "right")    --"               right"
```

#### *function* <tag id=PrintTLn>PrintTLn</tag>(t, align, str)
> t: 数值, 对其字符数
> align: 数值, 对齐枚举
> str: 字符串, 文本内容

打印对齐文本, 并**换行**

```lua
PrintTLn(20, ALIGN_LEFT, "left")  
PrintTLn(20, ALIGN_CENTER, "center") 
PrintTLn(20, ALIGN_RIGHT, "right") 
```

#### *function* <tag id=PrintTF>PrintTF</tag>(t, align, format, ...)
> t: 数值, 对其字符数
> align: 数值, 对齐枚举
> format: 字符串, 格式化文本
> ...: 可变参数

打印对齐格式化文本

```lua
PrintTF(20, ALIGN_CENTER, "Value: {0}", 123)
```

#### *function* <tag id=PrintTFLn>PrintTFLn</tag>(t, align, format, ...)
> t: 数值, 对其字符数
> align: 数值, 对齐枚举
> format: 字符串, 格式化文本
> ...: 可变参数

打印对齐格式化文本, 并**换行**

#### *function* <tag id=Image>Image</tag>(name, x, y, w, h, tiled=false)
> name: 字符串, 图片名
> x: 数值, x像素偏移
> y: 数值, y像素偏移
> w: 数值, 宽, 单位像素
> h: 数值, 高, 单位像素
> tiled: 布尔型, 平铺

打印图片

```lua
Image("img", 10, 0, 100, 100)
```

#### *function* <tag id=ImageP>ImageP</tag>(name, x, y, tiled=false)
> name: 字符串, 图片名
> x: 数值, 字符数偏移
> y: 数值, 行偏移
> w: 数值, 宽, 单位字符宽
> h: 数值, 高, 单位行高
> tiled: 布尔型, 平铺

打印图片

```lua
ImageP("img", 10, 0)
```

#### *function* <tag id=ImageW>ImageW</tag>(name, w, tiled=false)
> name: 字符串, 图片名
> w: 数值, 宽, 单位字符宽
> tiled: 布尔型, 平铺

打印图片

```lua
ImageW("img", 20)
```

#### *function* <tag id=ImageH>ImageH</tag>(name, h, tiled=false)
> name: 字符串, 图片名
> h: 数值, 高, 单位行高
> tiled: 布尔型, 平铺

打印图片

```lua
ImageH("img", 5)
```

#### *function* <tag id=ImageS>ImageS</tag>(name, w, h, tiled=false)
> name: 字符串, 图片名
> w: 数值, 宽, 单位字符宽
> h: 数值, 高, 单位行高
> tiled: 布尔型, 平铺

打印图片

```lua
ImageS("img", 10, 5)
```

#### *function* <tag id=ImagePS>ImagePS</tag>(name, x, y, w, h, tiled=false)
> name: 字符串, 图片名
> x: 数值, 字符数偏移
> y: 数值, 行偏移
> w: 数值, 宽, 单位字符宽
> h: 数值, 高, 单位行高
> tiled: 布尔型, 平铺

打印图片

```lua
ImagePS("img", 0, 0, 10, 5)
```

#### *function* <tag id=Button>Button</tag>(code, text)
> code: 字符串, 按钮码
> text: 字符串, 文本

打印按钮

#### *function* <tag id=ButtonLn>ButtonLn</tag>(code, text)
> code: 字符串, 按钮码
> text: 字符串, 文本

打印按钮, 并换行

#### *function* <tag id=ButtonF>ButtonF</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[PrintF](#PrintF)

打印按钮

#### *function* <tag id=ButtonFLn>ButtonFLn</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[PrintFLn](#PrintFLn)

打印按钮, 并换行

#### *function* <tag id=ButtonT>ButtonT</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[PrintT](#PrintT)

打印按钮

#### *function* <tag id=ButtonTLn>ButtonTLn</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[PrintTLn](#PrintTLn)

打印按钮, 并换行

#### *function* <tag id=ButtonTF>ButtonTF</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[PrintTF](#PrintTF)

打印按钮

#### *function* <tag id=ButtonTFLn>ButtonTFLn</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[PrintTFLn](#PrintTFLn)

打印按钮, 并换行

#### *function* <tag id=ButtonImage>ButtonImage</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[Image](#Image)

打印图片按钮

#### *function* <tag id=ButtonImageP>ButtonImageP</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[ImageP](#ImageP)

打印图片按钮

#### *function* <tag id=ButtonImageW>ButtonImageW</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[ImageW](#ImageW)

打印图片按钮

#### *function* <tag id=ButtonImageH>ButtonImageH</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[ImageH](#ImageH)

打印图片按钮

#### *function* <tag id=ButtonImageS>ButtonImageS</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[ImageS](#ImageS)

打印图片按钮

#### *function* <tag id=ButtonImagePS>ButtonImagePS</tag>(code, ...)
> code: 字符串, 按钮码
> ...: 可变参数, 参看[ImagePS](#ImagePS)

打印图片按钮

#### *function* <tag id=ShiftLine>ShiftLine</tag>(count=1, roll_to_bottom=true)
> count: 数值, 换行数
> roll_to_bottom: 布尔型, 滚动到底部

换行

#### *function* <tag id=RemoveLine>RemoveLine</tag>(count)
> count: 数值, 移除行数

移除指定数量的行

#### *function* <tag id=Clear>Clear</tag>()

清空所有内容

#### *function* <tag id=MovePosByPixel>MovePosByPixel</tag>(count)
> count: 数值, 移动打印位置, 单位像素

移动打印位置

#### *function* <tag id=MovePosByWord>MovePosByWord</tag>(count)
> count: 数值, 移动打印位置, 单位字符宽

移动打印位置

#### *function* <tag id=ResetPosByPixel>ResetPosByPixel</tag>(count)
> count: 数值, 重置打印位置, 单位像素

重置打印位置

#### *function* <tag id=ResetPosByWord>ResetPosByWord</tag>(count)
> count: 数值, 重置打印位置, 单位字符宽

重置打印位置

#### *function* <tag id=GetCurrentPos>GetCurrentPos</tag>()

获得当前打印位置, 单位像素

#### *function* <tag id=SetAutoLine>SetAutoLine</tag>(line_count)
> line_count: 数值, 自动换行字符数, 0表示不自动换行

设置自动换行字符数

#### *function* <tag id=GetAutoLine>GetAutoLine</tag>()

获取自动换行字节数

#### *function* <tag id=GetStringLines>GetStringLines</tag>(str, richedit, count)
> str: 字符串, 文本
> richedit: 布尔型, 是否为富文本
> count: 数值, 换行字符数

获取自动换行结果文本表

#### *function* <tag id=SetBackgroundColor1>SetBackgroundColor</tag>(name)
> name: 颜色名, 或者使用编码#RRGGBBAA, 配置表[参看这里](#color_list)

设置背景颜色

#### *function* <tag id=SetBackgroundColor2>SetBackgroundColor</tag>(r, g, b, a)
> r: 数值, R通道, [0, 1]
> g: 数值, G通道, [0, 1]
> b: 数值, B通道, [0, 1]
> a: 数值, Alpha通道, 默认值为1, [0, 1]

设置背景颜色

#### *function* <tag id=SetBackgroundImage>SetBackgroundImage</tag>(name, tiled=false, keep_aspect=false)
> name: 字符串, 图片名
> tiled: 布尔型, 是否平铺
> keep_aspect: 布尔型, 是否保持比例

设置背景图片

#### *function* <tag id=BeginSection>BeginSection</tag>(line, clearflag=false)
> line: 数值, 行数
> clearflag: 布尔型, 是否清除上一个Section

开始一个Section区域

```lua
BeginSection(20)
-- ...
EndSection()
```

#### *function* <tag id=EndSection>EndSection</tag>()

结束一个Section区域

#### *function* <tag id=GetSectionCurrentLine>GetSectionCurrentLine</tag>()

获取当前Section中打印行数

#### *function* <tag id=GetSectionLine>GetSectionLine</tag>()

获取当前Section定义的行数

#### *function* <tag id=ClearSectionCurrentLine>ClearSectionCurrentLine</tag>()

清空当前Section中打印行数