## vnpy算法交易CSV载入方法

本篇讲述CSV载入方法。以v1.9.0版本为例子。
“启动篮子算法”和“加载算法配置”使用的都是使用本篇叙述的格式加载算法参数的。

## CSV格式入门
CSV是一种简易表格，一般用逗号分隔。第一行可以是数据，也可以是表头。每一行代表一个记录。
例如下面就是一个CSV文件：
```csv
name,age,sex,comment
Alice,20,male,beauty
Tony,24,female,
```
这定义了一个表格：

|name|age|sex|comment|
|----|-|-|----|
|Alice|20|male|beauty|
|Tony|24|female| |


## 算法交易所需的格式

算法交易载入CSV时，每一行代表一个算法，表头应该由templateName、settingName和算法参数组成。
例如：

|templateName|settingName|vtSymbol|orderVolume|interval|minTickSpread|direction|price|priceType|offset|totalVolume|
|---|-|-|-|-|-|-|-|-|-|-|
|DMA 直接委托||cu1901||||多|48120.0|限价|开仓|1|
|SelfTrade 刷单||cu1812|100|20|10
对应的CSV：
```csv
templateName,settingName,vtSymbol,orderVolume,interval,minTickSpread,direction,price,priceType,offset,totalVolume,
DMA 直接委托,,cu1901,,,,多,48120.0,限价,开仓,1,
SelfTrade 刷单,,cu1812,100,20,10
```

如果一个CSV里面合并了多个算法，则表头需要包含所有算法中出现的参数。具体到某个算法时，若不需要该参数，留空就行。例如上面的csv，两个算法都有留空的参数。

## 各个算法的templateName和所需的参数列表
大家点击“保存配置”，在“算法配置”里面就可以看到算法和所需的参数列表了。“算法”一栏对应的就是templateName。至于参数，看看就懂了吧。

下面是v1.9.0内置算法的参数列表和templateName一览：
##### Arbitrage 套利

|表头|含义/定值|
|-|-|
|templateName|Arbitrage 套利
|activeVtSymbol|主动腿代码
|passiveVtSymbol|被动腿代码
|spread|套利价差
|volume|委托数量
|interval|运行间隔

##### BestLimit 最优限价

|表头|含义/定值|
|-|-|
|templateName|BestLimit 最优限
|vtSymbol|代码
|direction|多/空
|offset|开仓/平仓
|volume|数量
        
##### DMA 直接委托

|表头|含义/定值|
|-|-|
|templateName|DMA 直接委托
|vtSymbol|代码
|direction|多/空
|price|价格
|totalVolume|数量
|priceType|限价/市价
|offset|开仓/平仓
        
##### Iceberg 冰山

|表头|含义/定值|
|-|-|
|templateName|Iceberg 冰山
|vtSymbol|代码
|direction|多/空
|price|价格
|volume|总数量
|display|挂出数量
|interval|运行间隔
|offset|开仓/平仓
        

##### Sniper 狙击手

|表头|含义/定值|
|-|-|
|templateName|Sniper 狙击手
|vtSymbol|代码
|direction|多/空
|price|价格
|volume|数量
|offset|开仓/平仓

##### SelfTrade 刷单
|表头|含义/定值|
|--|
|templateName|SelfTrade 刷单
|vtSymbol|代码
|orderVolume|单词刷单量
|interval|运行间隔
|minTickSpread|最小价差
        
##### STOP 条件委托

|表头|含义/定值|
|-|-|
|templateName|STOP 条件委托
|vtSymbol|代码
|direction|多/空
|stopPrice|价格
|totalVolume|数量
|offset|开仓/平仓
|priceAdd|超价格
        
##### TWAP 时间加权平均

|表头|含义/定值|
|-|-|
|templateName|TWAP 时间加权平均
|vtSymbol|代码
|direction|多/空
|targetPrice|目标价格
|totalVolume|总数量
|time|总时间（秒）
|interval|间隔（秒）
|minVolume|数量取整
|priceLevel|委托档位

        

## 一些有助于编辑CSV格式的软件
既然CSV是表格，那么Microsoft Excel自然是要能编辑它的了，而且效果非常好：
![csv_in_ms_excel][image_csv_in_ms_excel]

## 注意事项

 * 所有字符，包括表头，大小写敏感。所以大小写不要打错了。
 * 如果用逗号作为分隔符，也就是文中的写法，csv的分隔符左右两边**不可以有空格**，否则可能识别错误。

---

  [image_csv_in_ms_excel]: https://github.com/nanoric/vnpy_wiki_images/raw/master/excelCsv.png