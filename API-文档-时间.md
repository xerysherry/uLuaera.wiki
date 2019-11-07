目录
----

* [*function* NowStamp()](#NowStamp)
* [*function* Now()](#Now)
* [*function* DateToStamp(date_table)](#DateToStamp1)
* [*function* DateToStamp(year, month, day, hour, min, sec)](#DateToStamp2)
* [*function* Date(year, month, day, hour, min, sec)](#Date)
* [*function* StampToDate(stamp)](#StampToDate)

说明
----

#### *function* <tag id=NowStamp>NowStamp</tag>()

返回当前时间戳

#### *function* <tag id=Now>Now</tag>()

返回当前时间表, <tag id=date_table>时间表</tag>
|键|说明|
|:--|:--|
|Year|年|
|Month|月|
|Day|日|
|Hour|小时|
|Minue|分钟|
|Second|秒|
|DayOfYear|当年总日数|
|DayOfWeek|星期|

#### *function* <tag id=DateToStamp1>DateToStamp</tag>(date_table)
> date_table: 表, [时间表](#date_table)

时间表转换为时间戳

#### *function* <tag id=DateToStamp2>DateToStamp</tag>(year, month, day, hour, min, sec)
> year: 数值, 年
> month: 数值, 月
> day: 数值, 日
> hour: 数值, 小时
> min: 数值, 分钟
> sec: 数值, 秒

转换为时间戳

#### *function* <tag id=Date>Date</tag>(year, month, day, hour, min, sec)
> year: 数值, 年
> month: 数值, 月
> day: 数值, 日
> hour: 数值, 小时
> min: 数值, 分钟
> sec: 数值, 秒

生成[时间表](#date_table)

#### *function* <tag id=StampToDate>StampToDate</tag>(stamp)
>stamp: 数值, 时间戳

时间戳转换为[时间表](#date_table)