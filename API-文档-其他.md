目录
----

* [*function* SetMaxLineCount(count)](#SetMaxLineCount)
* [*function* GetMaxLineCount()](#GetMaxLineCount)
* [*function* ShowFPS(value)](#ShowFPS)
* [*function* SetTargetFrame(count)](#SetTargetFrame)
* [*function* SetOrientation(orientation)](#SetOrientation)
* [*function* SetDragEnable(value)](#SetDragEnable)
* [*function* DataPath()](#DataPath)
* [*function* PersistentDataPath()](#PersistentDataPath)
* [*function* ProjectPath()](#ProjectPath)
* [*function* IsMobilePlatform()](#IsMobilePlatform)
* [*function* Platform()](#Platform)
* [*function* RunInBackground()](#RunInBackground)
* [*function* SetRunInBackground(value)](#SetRunInBackground)
* [*function* OpenURL(url)](#OpenURL)
* [*function* SetResolution(w, h)](#SetResolution)
* [*function* GetResolution()](#GetResolution)
* [*function* SetConsoleBorder(left, top, right, bottom)](#SetConsoleBorder)

说明
----

#### *function* <tag id=SetMaxLineCount>SetMaxLineCount</tag>(count)
> count: 设置最大行数

设置最大行数

#### *function* <tag id=GetMaxLineCount>GetMaxLineCount</tag>()

获取最大行数

#### *function* <tag id=ShowFPS>ShowFPS</tag>(value)
> value: 布尔型, 是否显示FPS

显示FPS

#### *function* <tag id=SetTargetFrame>SetTargetFrame</tag>(count)
> count: 数值, 帧率

设置帧率

#### *function* <tag id=SetOrientation>SetOrientation</tag>(orientation)
> orientation: 枚举, 显示方向枚举

设置方向, 方向枚举表
|枚举|说明|
|:--|:--|
|SCREEN_PORTRAIT|竖屏|
|SCREEN_PORTRAIT_UPSIDE|正向竖屏|
|SCREEN_LANDSCAPE_LEFT|左面朝上横屏|
|SCREEN_LANDSCAPE|横屏|
|SCREEN_LANDSCAPE_RIGHT|右面朝上横屏|
|SCREEN_AUTO_ROTATION|自动旋转|

#### *function* <tag id=SetDragEnable>SetDragEnable</tag>(value)
> value: 布尔型, 拖动是否有效

设置是否允许拖动

#### *function* <tag id=DataPath>DataPath</tag>()

获取Data路径

#### *function* <tag id=PersistentDataPath>PersistentDataPath</tag>()

获取PersistentDataPath

#### *function* <tag id=ProjectPath>ProjectPath</tag>()

获取Project路径

#### *function* <tag id=IsMobilePlatform>IsMobilePlatform</tag>()

获取是否Modile

#### *function* <tag id=Platform>Platform</tag>()

获取平台名

#### *function* <tag id=RunInBackground>RunInBackground</tag>()

获取是否允许运行在后台

#### *function* <tag id=SetRunInBackground>SetRunInBackground</tag>(value)
> value: 布尔型, 是否允许后台运行

设置是否允许后台运行

#### *function* <tag id=OpenURL>OpenURL</tag>(url)
> url: 字符串, 地址

打开Url地址

#### *function* <tag id=SetResolution>SetResolution</tag>(w, h)
> w: 数值, 设置宽
> h: 数值, 设置高

设置分辨率

#### *function* <tag id=GetResolution>GetResolution</tag>()

返回分辨率

#### *function* <tag id=SetConsoleBorder>SetConsoleBorder</tag>(left, top, right, bottom)
> left: 数值, 左边边框值
> top: 数值, 顶边边框值
> right: 数值, 右边边框值
> bottom: 数值, 底边边框值

设置显示边框