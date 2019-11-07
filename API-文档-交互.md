目录
----

* [*function* SetMsg(msg)](#SetMsg)
* [*function* GetMsg()](#GetMsg)
* [*function* ClearMsg()](#ClearMsg)
* [*function* EmptyMsg(need_content=false)](#EmptyMsg)
* [*function* WaitMsg(need_content=false)](#WaitMsg)
* [*function* WaitMsgAndClear(need_content=false)](#WaitMsgAndClear)

说明
----

#### *function* <tag id=SetMsg>SetMsg</tag>(msg)
> msg: 字符串

设置消息

#### *function* <tag id=GetMsg>GetMsg</tag>()

获取当前记录的消息

#### *function* <tag id=ClearMsg>ClearMsg</tag>()

清空消息

#### *function* <tag id=EmptyMsg>EmptyMsg</tag>(need_content=false)
> need_content: 布尔型, 是否剔除空字符串

检查消息是否为空

#### *function* <tag id=WaitMsg>WaitMsg</tag>(need_content=false)
> need_content: 布尔型, 是否剔除空字符串

等待消息结果，并返回消息。以下为实现代码，可以根据需求修改
```lua
function WaitMsg(need_content)
    while EmptyMsg(need_content) do
        coroutine.yield()
    end
    return GetMsg()
end
```

#### *function* <tag id=WaitMsgAndClear>WaitMsgAndClear</tag>(need_content=false)
> need_content: 布尔型, 是否剔除空字符串

等待消息结果，并返回消息后清空消息

图片配置
-------

#### *function* <tag id=SetResourcePath>SetResourcePath</tag>(path, location)
> path: 字符串, 路径名。如果相对路径，Standalone模式下工作路径为ProjectPath，Android模式下工作路径为PersistentDataPath
> location: 数值

|枚举名|说明|
|:----|:---|
|FILE_SYSTEM|文件系统模式|
|PACKAGE|包文件模式|

#### *function* <tag id=GetResourcePath>GetResourcePath</tag>()

获取当前资源路径

#### *function* <tag id=SetSpriteImage>SetSpriteImage</tag>(name, file, rect, border, hidden=false)
> name: 字符串, 图名字
> file: 字符串, 图片路径
> rect: 表, 图片偏移尺寸
> border: 表, 图片Border, 九宫格配置
> hidden: 布尔型, 是否隐藏

设置图片数据

```lua
SetSpriteImage("moon", "moon.png", {0, 0, 512, 512}, nil, false)
```

#### *function* <tag id=SetSpriteImages>SetSpriteImages</tag>(sprites)
> sprites: 表, 图片配置

设置图片数据

```lua
SetSpriteImages({
    {"moon", "moon.png", {0, 0, 512, 512}},
    {"small_moon", "small_moon.png", {0, 0, 32, 32}},
})
```

#### *function* <tag id=SetSpriteAnimation>SetSpriteAnimation</tag>(name, fps, sprites)
> name: 字符串, 动画名字
> fps: 数值, 动画帧率
> sprites: 表, 动画帧表

设置动画数据

```lua
SetSpriteAnimation("anim", 30, {
    "frame01",      -- {"frame01", 1}
    {"frame02_06", 5},
    {"frame07_08", 2},
    "frame08",
})
```

#### *function* <tag id=SetSpriteAnimations>SetSpriteAnimations</tag>(anims)
> anims: 表, 动画配置

设置动画数据

```lua
SetSpriteAnimations({
    {
        "anim", 30,
        {
            "frame01",      -- {"frame01", 1}
            {"frame02_06", 5},
            {"frame07_08", 2},
            "frame08",
        }
    }
})
```

#### *function* <tag id=SetAnimationLoop>SetAnimationLoop</tag>(count)
> count: 数值, 播放次数。ANIMATION_LOOP_COUNT为无限循环

设置动画播放次数

```lua
SetAnimationLoop(ANIMATION_LOOP_COUNT)
```

#### *function* <tag id=CheckSprite>CheckSprite</tag>(name)
> name: 字符串

检查Sprite是否存在