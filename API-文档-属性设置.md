目录
----

* [*function* SetFlags(flags)](#SetFlags)
* [*function* GetFlags()](#GetFlags)
* [*function* PushFlags()](#PushFlags)
* [*function* PopFlags()](#PopFlags)
* [*function* DefaultFlags()](#DefaultFlags)
* [*function* SetColor(name)](#SetColor1)
* [*function* SetColor(r, g, b, a)](#SetColor2)
* [*function* GetColor()](#GetColor)
* [*function* PushColor()](#PushColor)
* [*function* PopColor()](#PopColor)
* [*function* DefaultColor()](#DefaultColor)
* [*function* SetGradientColor(name)](#SetGradientColor1)
* [*function* SetGradientColor(r, g, b, a)](#SetGradientColor2)
* [*function* GetGetGradientColor()](#GetGetGradientColor)
* [*function* PushGradientColor()](#PushGradientColor)
* [*function* PopGradientColor()](#PopGradientColor)
* [*function* DefaultGradientColor()](#DefaultGradientColor)
* [*function* SetShadowColor(name)](#SetShadowColor1)
* [*function* SetShadowColor(r, g, b, a)](#SetShadowColor2)
* [*function* GetShadowColor()](#GetShadowColor)
* [*function* PushGradientColor()](#PushGradientColor)
* [*function* PopGradientColor()](#PopGradientColor)
* [*function* DefaultGradientColor()](#DefaultGradientColor)
* [*function* SetOutlineColor(name)](#SetOutlineColor1)
* [*function* SetOutlineColor(r, g, b, a)](#SetOutlineColor2)
* [*function* GetOutlineColor()](#GetOutlineColor)
* [*function* PushOutlineColor()](#PushOutlineColor)
* [*function* PopOutlineColor()](#PopOutlineColor)
* [*function* DefaultOutlineColor()](#DefaultOutlineColor)
* [*function* SetImageColor(name)](#SetImageColor1)
* [*function* SetImageColor(r, g, b, a)](#SetImageColor2)
* [*function* GetImageColor()](#GetImageColor)
* [*function* PushImageColor()](#PushImageColor)
* [*function* PopImageColor()](#PopImageColor)
* [*function* DefaultImageColor()](#DefaultImageColor)
* [*function* PushAllConfig()](#PushAllConfig)
* [*function* PopAllConfig()](#PopAllConfig)
* [*function* DefaultAllConfig()](#DefaultAllConfig)
* [*function* SetButtonStyle(normal, highlighted, pressed, disabled)](#SetButtonStyle)
* [*function* ClearButtonStyle()](#ClearButtonStyle)
* [*function* SetStyle(name, flags, color, gradient_color, shadow_color, outline_color, image_color, button_style, line_height)](#SetStyle)
* [*function* PushStyle(name)](#PushStyle)
* [*function* PopStyle()](#PopStyle)
* [*function* SetLineHeight(height)](#SetLineHeight)
* [*function* GetLineHeight()](#GetLineHeight)
* [*function* DefaultLineHeight()](#DefaultLineHeight)

说明
----

#### *function* <tag id=SetFlags>SetFlags</tag>(flags)
> flags: 表, 标识

设置标识表, <tag id=flag_list>标识说明表</tag>

|键名|说明|
|:--|:--|
|isbutton|是否为按钮, 建议使用Button系列函数|
|underline|下划线|
|strickout|删除线|
|richedit|富文本|
|monospaced|等宽字符, 默认为true|
|gradient|渐变|
|outline|描边|
|shadow|阴影|
|bold|粗体|
|italic|斜体|

```lua
SetFlags({
    underline = true,
    richedit = true,
    monospaced = true,
})
```

#### *function* <tag id=GetFlags>GetFlags</tag>()

过去当前标识表

#### *function* <tag id=PushFlags>PushFlags</tag>()

当前标识配置压入存储栈

#### *function* <tag id=PopFlags>PopFlags</tag>()

弹出存储栈到当前标识配置

```lua
PushFlags()
SetFlags({underline = true})
-- ...
PopFlags()
```

#### *function* <tag id=DefaultFlags>DefaultFlags</tag>()

恢复默认标记配置, 默认标记配置[参看这里](#flag_list)

#### *function* <tag id=SetColor1>SetColor</tag>(name)
> name: 颜色名, 或者使用编码#RRGGBBAA, 配置表[参看这里](#color_list)

设置打印文本颜色

#### *function* <tag id=SetColor2>SetColor</tag>(r, g, b, a)
> r: 数值, R通道, [0, 1]
> g: 数值, G通道, [0, 1]
> b: 数值, B通道, [0, 1]
> a: 数值, Alpha通道, 默认值为1, [0, 1]

设置打印文本颜色

#### *function* <tag id=GetColor>GetColor</tag>()

获取当前打印文本颜色

#### *function* <tag id=PushColor>PushColor</tag>()

当前打印文本颜色压入存储栈

#### *function* <tag id=PopColor>PopColor</tag>()

弹出存储栈到当前打印文本颜色

#### *function* <tag id=DefaultColor>DefaultColor</tag>()

恢复默认打印文本颜色

#### *function* <tag id=SetGradientColor1>SetGradientColor</tag>(name)
> name: 颜色名, 或者使用编码#RRGGBBAA, 配置表[参看这里](#color_list)

设置打印渐变文本颜色

#### *function* <tag id=SetGradientColor2>SetGradientColor</tag>(r, g, b, a)
> r: 数值, R通道, [0, 1]
> g: 数值, G通道, [0, 1]
> b: 数值, B通道, [0, 1]
> a: 数值, Alpha通道, 默认值为1, [0, 1]

设置打印渐变文本颜色

#### *function* <tag id=GetGetGradientColor>GetGetGradientColor</tag>()

获取当前打印渐变文本颜色

#### *function* <tag id=PushGradientColor>PushGradientColor</tag>()

当前打印渐变文本颜色压入存储栈

#### *function* <tag id=PopGradientColor>PopGradientColor</tag>()

弹出存储栈到当前打印渐变文本颜色

#### *function* <tag id=DefaultGradientColor>DefaultGradientColor</tag>()

恢复默认打印渐变文本颜色

#### *function* <tag id=SetShadowColor1>SetShadowColor</tag>(name)
> name: 颜色名, 或者使用编码#RRGGBBAA, 配置表[参看这里](#color_list)

设置打印渐变文本颜色

#### *function* <tag id=SetShadowColor2>SetShadowColor</tag>(r, g, b, a)
> r: 数值, R通道, [0, 1]
> g: 数值, G通道, [0, 1]
> b: 数值, B通道, [0, 1]
> a: 数值, Alpha通道, 默认值为1, [0, 1]

设置打印阴影文本颜色

#### *function* <tag id=GetShadowColor>GetShadowColor</tag>()

获取当前打印阴影文本颜色

#### *function* <tag id=PushShadowColor>PushShadowColor</tag>()

当前打印阴影文本颜色压入存储栈

#### *function* <tag id=PopShadowColor>PopShadowColor</tag>()

弹出存储栈到当前打印阴影文本颜色

#### *function* <tag id=DefaultShadowColor>DefaultShadowColor</tag>()

恢复默认打印阴影文本颜色

#### *function* <tag id=SetOutlineColor1>SetOutlineColor</tag>(name)
> name: 颜色名, 或者使用编码#RRGGBBAA, 配置表[参看这里](#color_list)

设置打印描边文本颜色

#### *function* <tag id=SetOutlineColor2>SetOutlineColor</tag>(r, g, b, a)
> r: 数值, R通道, [0, 1]
> g: 数值, G通道, [0, 1]
> b: 数值, B通道, [0, 1]
> a: 数值, Alpha通道, 默认值为1, [0, 1]

设置打印描边文本颜色

#### *function* <tag id=GetOutlineColor>GetOutlineColor</tag>()

获取当前打印描边文本颜色

#### *function* <tag id=PushOutlineColor>PushOutlineColor</tag>()

当前打印描边文本颜色压入存储栈

#### *function* <tag id=PopOutlineColor>PopOutlineColor</tag>()

弹出存储栈到当前打印描边文本颜色

#### *function* <tag id=DefaultOutlineColor>DefaultOutlineColor</tag>()

恢复默认打印描边文本颜色

#### *function* <tag id=SetImageColor1>SetImageColor</tag>(name)
> name: 颜色名, 或者使用编码#RRGGBBAA, 配置表[参看这里](#color_list)

设置图片颜色

#### *function* <tag id=SetImageColor2>SetImageColor</tag>(r, g, b, a)
> r: 数值, R通道, [0, 1]
> g: 数值, G通道, [0, 1]
> b: 数值, B通道, [0, 1]
> a: 数值, Alpha通道, 默认值为1, [0, 1]

设置图片颜色

#### *function* <tag id=GetImageColor>GetImageColor</tag>()

获取当前图片颜色

#### *function* <tag id=PushImageColor>PushImageColor</tag>()

当前图片颜色压入存储栈

#### *function* <tag id=PopImageColor>PopImageColor</tag>()

弹出存储栈到当前图片颜色

#### *function* <tag id=DefaultImageColor>DefaultImageColor</tag>()

恢复默认图片颜色

#### *function* <tag id=PushAllConfig>PushAllConfig</tag>()

当前所有配置压入存储栈

#### *function* <tag id=PopAllConfig>PopAllConfig</tag>()

弹出存储栈到所有配置

#### *function* <tag id=DefaultAllConfig>DefaultAllConfig</tag>()

恢复所有默认配置

#### *function* <tag id=SetButtonStyle>SetButtonStyle</tag>(normal, highlighted, pressed, disabled)
> normal: 颜色, 普通状态颜色
> highlighted: 颜色, 高亮状态颜色
> pressed: 颜色, 按下状态颜色
> disabled: 颜色, 禁用状态颜色

设置按钮状态

```lua
SetButtonStyle(Color("white"), Color("#ff0000"), Color(1,1,0,1), Color("gray"))
```

#### *function* <tag id=ClearButtonStyle>ClearButtonStyle</tag>()

清空按钮状态

#### *function* <tag id=SetStyle>SetStyle</tag>(name, flags, color, gradient_color, shadow_color, outline_color, image_color, button_style, line_height)
> name: 字符串, 风格名字
> flags: 表, 标识表
> colors: 颜色, 文本颜色
> gradient_color: 颜色, 渐变颜色
> shadow_color: 颜色, 阴影颜色
> outline_color: 颜色, 描边颜色
> image_color: 颜色, 图片颜色
> button_style: 表, 按钮风格表
> line_height: 数值, 行高

设置风格

#### *function* <tag id=PushStyle>PushStyle</tag>(name)
> name: 字符串, 风格名字

当前所有配置压入存储栈, 并使用当前风格

#### *function* <tag id=PopStyle>PopStyle</tag>()

弹出存储栈到所有配置, 包括按钮风格

#### *function* <tag id=SetLineHeight>SetLineHeight</tag>(height)
> height: 数值, 行高

设置行高

#### *function* <tag id=GetLineHeight>GetLineHeight</tag>()

获取行高

#### *function* <tag id=DefaultLineHeight>DefaultLineHeight</tag>()

恢复默认行高