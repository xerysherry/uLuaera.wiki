目录
----

* [*function* SetTextWeightList(name, table)](#SetTextWeightList)
* [*function* SetTextList(name, table)](#SetTextList)
* [*function* GetTextListCount(name)](#GetTextListCount)
* [*function* GetTextListWeight(name)](#GetTextListWeight)
* [*function* GetTextByIndex(name)](#GetTextByIndex)
* [*function* GetTextByWeight(name)](#GetTextByWeight)

说明
----

#### *function* <tag id=SetTextWeightList>SetTextWeightList</tag>(name, table)
> name: 字符串, 文本表名
> table: 表, 权重文本表

设置权重文本表

```lua
SetTextWeightList("family_name", 
{
    {"李", 2000},
    {"王", 2000},
    {"张", 2000},
    {"刘", 2000},
    {"陈", 1500},
    {"杨", 1500},
    {"赵", 1500},
    {"黄", 1500},
})
```

#### *function* <tag id=SetTextList>SetTextList</tag>(name, table)
> name: 字符串, 文本表名
> table: 表, 文本表

设置文本表

```lua
SetTextWeightList("family_name", 
{
    "李",
    "王",
    "张",
    "刘",
    "陈",
    "杨",
    "赵",
    "黄",
})
```

#### *function* <tag id=GetTextListCount>GetTextListCount</tag>(name)
> name: 字符串, 文本表名

获取文本表中文本条目数

#### *function* <tag id=GetTextListWeight>GetTextListWeight</tag>(name)
> name: 字符串, 文本表名

获取文本表的总权重值, 如果非权重表, 权重值等于条目数

#### *function* <tag id=GetTextByIndex>GetTextByIndex</tag>(name, index)
> name: 字符串, 文本表名
> index: 数值, 索引值

获取文本表中某一条文本

#### *function* <tag id=GetTextByWeight>GetTextByWeight</tag>(name, weight)
> name: 字符串, 文本表名
> weight: 数值, 权重值

获取文本表中某一条文本, 并返回该文本索引
