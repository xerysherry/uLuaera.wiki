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
