目录
----

* [*function* SetSavePath(path)](#SetSavePath)
* [*function* GetSavePath()](#GetSavePath)
* [*function* Save(name, content, password)](#Save)
* [*function* SaveString(name, content, password)](#SaveString)
* [*function* SaveTable(name, content, password)](#SaveTable)
* [*function* LoadString(name, password)](#LoadString)
* [*function* LoadTable(name, password)](#LoadString)
* [*function* Exist(name)](#Exist)
* [*function* Delete(name)](#Delete)
* [*function* EnumSaves()](#EnumSaves)

说明
----

#### *function* <tag id=SetSavePath>SetSavePath</tag>(path=["Save"])
> path: 字符串, Save路径

设置Save路径

#### *function* <tag id=GetSavePath>GetSavePath</tag>()

返回Save路径

#### *function* <tag id=Save>Save</tag>(name, content, password=nil)
> name: 字符串, 文件名
> content: 数据, 存储内容
> password: 字符串, 密码

存储数据

#### *function* <tag id=SaveString>SaveString</tag>(name, content, password=nil)
> name: 字符串, 文件名
> content: 字符串, 存储内容
> password: 字符串, 密码

存储字符串

#### *function* <tag id=SaveTable>SaveTable</tag>(name, content, password=nil)
> name: 字符串, 文件名
> content: 表, 存储表
> password: 字符串, 密码

存储表

#### *function* <tag id=LoadString>LoadString</tag>(name, password=nil)
> name: 字符串, 文件名
> password: 字符串, 密码

读取字符串

#### *function* <tag id=LoadTable>LoadTable</tag>(name, password=nil)
> name: 字符串, 文件名
> password: 字符串, 密码

读取表

#### *function* <tag id=Exist>Exist</tag>(name)
> name: 字符串, 文件名

检查存档是否存在

#### *function* <tag id=Delete>Delete</tag>(name)
> name: 字符串, 文件名

删除存档文件

#### *function* <tag id=EnumSaves>EnumSaves</tag>()

枚举存档文件