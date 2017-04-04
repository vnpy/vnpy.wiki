**作者：明心**

一般来说，交易策略的思路主要来源于两个方向：第一、实盘中的交易经验总结；第二、数据挖掘、统计分析得到的规律。当然两者也可以结合使用，例如现在流行的深度学习。那有了思路如何做具体的开发呢？我们从以下几个方面介绍：
- 策略模板CtaTemplate介绍
- 委托类型
- 时间序列数据结构
- 使用talib中的技术指标

---

## 一、策略模板CtaTemplate介绍
策略模板是具体交易策略的基础，一般把大部分策略都用到的方法和公共变量放到策略模板里（如：账户权益风险控制、交易合约撤单次数），而具体策略继承该策略模板，进而增加个性方法和变量（如：入场价格、止损止盈）。一般我个人喜欢在最基础模板上，按照交易策略的类型衍生出交易类型模板（如：CTA、套利、对冲等），具体交易策略继承衍生的交易类型模板进行开发。

Where is CtaTemplate：vn.trader\ctaAlgo\ctaTemplate.py

在介绍具体函数之前先看一个问题帖子，传送门：[点我](http://www.vnpie.com/forum.php?mod=viewthread&tid=43&extra=page%3D17/)

我通俗易懂的总结一下：在__init__之上定义的这些变量在该类第二个实例初始化的时候（第一个实例已经在运行），它接力了第一个实例初始化后的变量，两个实例之间相互影响（可以理解为共享变量）。

为了解决这个问题，找到以下代码片段

```
########################################################################
class CtaTemplate(object):
    """CTA策略模板"""
    
    # 策略类的名称和作者
    className = 'CtaTemplate'
    author = EMPTY_UNICODE
    
    # MongoDB数据库的名称，K线数据库默认为1分钟
    tickDbName = TICK_DB_NAME
    barDbName = MINUTE_DB_NAME
    
    # 策略的基本参数
    name = EMPTY_UNICODE           # 策略实例名称
    vtSymbol = EMPTY_STRING        # 交易的合约vt系统代码    
    productClass = EMPTY_STRING    # 产品类型（只有IB接口需要）
    currency = EMPTY_STRING        # 货币（只有IB接口需要）
    
    # 策略的基本变量，由引擎管理
    inited = False                 # 是否进行了初始化
    trading = False                # 是否启动交易，由引擎管理
    pos = 0                        # 持仓情况
    
    # 参数列表，保存了参数的名称
    paramList = ['name',
                 'className',
                 'author',
                 'vtSymbol']
    
    # 变量列表，保存了变量的名称
    varList = ['inited',
               'trading',
               'pos']

    #----------------------------------------------------------------------
    def __init__(self, ctaEngine, setting):
        """Constructor"""
        self.ctaEngine = ctaEngine

        # 设置策略的参数
        if setting:
            d = self.__dict__
            for key in self.paramList:
                if key in setting:
                    d[key] = setting[key]
```
替换为

```
########################################################################
class CtaTemplate(object):
    """CTA策略模板"""

    #----------------------------------------------------------------------
    def __init__(self, ctaEngine, setting):
        """Constructor"""
        self.ctaEngine = ctaEngine

        # 策略类的名称和作者
        self.className = 'CtaTemplate'
        self.author = EMPTY_UNICODE

        # MongoDB数据库的名称，K线数据库默认为1分钟
        self.tickDbName = TICK_DB_NAME
        self.barDbName = MINUTE_DB_NAME

        # 策略的基本参数
        self.name = EMPTY_UNICODE  # 策略实例名称
        self.vtSymbol = EMPTY_STRING  # 交易的合约vt系统代码    
        self.productClass = EMPTY_STRING  # 产品类型（只有IB接口需要）
        self.currency = EMPTY_STRING  # 货币（只有IB接口需要）

        # 策略的基本变量，由引擎管理
        self.inited = False  # 是否进行了初始化
        self.trading = False  # 是否启动交易，由引擎管理
        self.pos = 0  # 持仓情况

        # 参数列表，保存了参数的名称
        self.paramList = ['name',
                     'className',
                     'author',
                     'vtSymbol']

        # 变量列表，保存了变量的名称
        self.varList = ['inited',
                   'trading',
                   'pos']
        
        # 设置策略的参数
        if setting:
            d = self.__dict__
            for key in self.paramList:
                if key in setting:
                    d[key] = setting[key]
```

解决了这个问题后，我们来了解一下CtaTemplate


- import

```
from ctaBase import *
from vtConstant import *
```
ctaBase 位于vn.trader\ctaAlgo目录下（与CtaTemplate同目录）。该文件定义了些策略中会用的常量：交易方向、停止单状态、数据库的名称、及引擎的标识，另外定义了3个类：

*StopOrder*

相当于一般软件上本地的止损止盈单。当StopOrder中合约（vtSymbol）的tick数据更新时，CtaEngine会将满足条件的StopOrder转为交易指令发出。

*CtaBarData*

相当于一般行情软件上的K线图（1根K线），只是在策略中更新数据，保存在内存中而不显示出来。满足基于K线的策略需求（一般onBar触发）。

*CtaTickData*

同CtaBarData类似，只是他是每个tick数据（等长时间交易数据的切片）。满足基于最新价格、最高价格及最低价格（这两个价格需要结合CtaBarData数据使用）的策略需求（一般onTick触发）。

vtConstant 位于vn.trader目录下
主要定义一些常量，具体的我就不一一列举了，大家打开就很清楚了。

> PS： 由于trader目前把各级地址都注册了，所以这里直接
>```
>from ctaBase import *
>```
>一般只注册根目录，从根目录下开始import，以上就要写成
>```
>from ctaAlgo.ctaBase import *
>```
>这里简单说明一下，遇到文件路径不对，按照上面两种方法处理

- __init__(self, ctaEngine, setting) 

'__init__'这个函数前后都有两个下划线。传入ctaEngine实例和setting配置初始化。初始化时定义了一些变量，其中有3个这里介绍一下：

```
# 参数列表，保存了参数的名称
        self.paramList = ['name',
                     'className',
                     'author',
                     'vtSymbol']
```
这个变量主要记录和保存策略参数，除了'author'外，其他3个必选，根据需要可以拓展，但必须要先定义，后方可添加到参数列表。

```
# 变量列表，保存了变量的名称
        self.varList = ['inited',
                   'trading',
                   'pos']
```
和前面一个变量类似，但这个是变量列表，区别主要在于，该列表中变量主要记录策略交易过程中的一些状态，当然你可以根据需要拓展，设置把这些变量放在参数列表里（但建议不要这么做）。


```
# 设置策略的参数
        if setting:
            d = self.__dict__
            for key in self.paramList:
                if key in setting:
                    d[key] = setting[key]
```
批量读取配置文件中保存的参数进行初始化。

- onInit

在创建实例后如有需要还可以用该方法进一步的初始化

- onStart

策略启动方法，一般做一些启动提示

- onStop

策略停止方法，如，撤单、平今转平昨，结算收盘等

- onTick(self, tick)

当最新tick数据更新时，做一些计算，信号触发，当然也可以做撤单（一般不建议这么做）。收盘后一段时间后和开盘前一段时间前（一般15分钟）之间的这段时间会有垃圾数据（至少CTP是这样），建议登出账户或在策略或者引擎里自行处理。tick为实例，获取属性请使用对象方法，如，'tick.lastPrice'，下面order,trade,bar皆如此。

- onOrder(self, order)

当发出单子后，就会收到单子状态的数据，无论是否成交。
可以根据回报的信息来进行撤单追单等处理。

- onTrade(self, trade)

成交数据回报。主要用来计算持仓，也可以用来触发发单追单等。

- onBar(self, bar)

一般该方法在onTick里被调用，当满足生成新K线的时候，触发该方法，进而触发基于K线的策略。

- buy(self, price, volume, stop=False)

开仓做多，默认合约为self.vtSymbol，stop为False直接发单，为True时发本地止损止赢单，默认False。

- sell(self, price, volume, stop=False)

平多

- short(self, price, volume, stop=False)

开空

- cover(self, price, volume, stop=False)

平空

- sendOrder(self, orderType, price, volume, stop=False)

```
    def sendOrder(self, orderType, price, volume, stop=False):
        """发送委托"""
        if self.trading:
            # 如果stop为True，则意味着发本地停止单
            if stop:
                vtOrderID = self.ctaEngine.sendStopOrder(self.vtSymbol, orderType, price, volume, self)
            else:
                vtOrderID = self.ctaEngine.sendOrder(self.vtSymbol, orderType, price, volume, self) 
            return vtOrderID
        else:
            # 交易停止时发单返回空字符串
            return '' 
```


前面buy,sell等方法就是对这个方法的二次封装，在这个方法里区别对待本地止损止赢单和直接发交易柜台的单子。一般用的较少。

- cancelOrder(self, vtOrderID)

```
    def cancelOrder(self, vtOrderID):
        """撤单"""
        # 如果发单号为空字符串，则不进行后续操作
        if not vtOrderID:
            return
        
        if STOPORDERPREFIX in vtOrderID:
            self.ctaEngine.cancelStopOrder(vtOrderID)
        else:
            self.ctaEngine.cancelOrder(vtOrderID)
```


根据发单编号进行撤单，该方法根据vtOrderID来判断撤本地单子还是交易所排队的单子

- insertTick(self, tick)

向数据库中插入tick数据。对ctaEngine函数的二次封装，方便使用，以下3个也是如此

- insertBar(self, bar)

向数据库中插入bar数据

- loadTick(self, days)

根据天数读取tick数据

- loadBar(self, days)

根据天数读取bar数据

- writeCtaLog(self, content)

```
    def writeCtaLog(self, content):
        """记录CTA日志"""
        content = self.name + ':' + content
        self.ctaEngine.writeCtaLog(content)
```
对ctaEngine日志方法进行二次封装，主要加上策略的name,用于区分多策略日志

- putEvent

发出策略状态变化信号，主要是通知监控系统（目前是GUI，后面也可以web等）

- getEngineType

区分引擎，满足不同情况的处理

---


## 二、委托类型
委托类型在vnpy中默认支持的有两种：limitOrder和stopOrder。其中，利用limitOrder还可以实现市价单的效果。当然，也可以根据需要拓展交易所的市价单、FOK及FAK等指令。这里主要介绍默认支持的两种指令。

- limitOrder

限价单，指定交易价格发单，以发单价格或者更优的价格成交，否则排队等待。vnpy默认发单为此类型。

```
buyPrice = 3000
buyVolume = 1
self.buy(buyPrice,buyVolume)
```

- stopOrder

停止单，又名本地止损止盈单，当然也可以用来开仓。
简单理解为所有停止单发单，即保存在CTA引擎中，等最新行情到来时，符合条件者直接转化为普通发单指令发送出去，不符合者，继续保持监控。

```
buyPrice = 3000
buyVolume = 1
self.buy(buyPrice,buyVolume,stop=True)
```
只要把发单指令的stop参数设置为True,则该指令为本地停止单

- 利用limitOrder实现市价单效果

首先，在发单指令前一定要获取到涨跌停板的价格

```
upLimit = tick.upperLimit
downLimit = tick.lowerLimit

```
发送多头市价单

```
self.buy(upLimit,1)
```
发送空头价单

```
self.short(downLimit,1)
```

---

## 三、时间序列数据结构
为了计算各种指标方便，这里介绍利用numpyArray构建动态数组
先创建一个'dynamicArray.py'文件：

- import numpy

```
import numpy as np
```
- DynamicArray

定义一个动态数组类，并初始化

```
########################################################################
class DynamicArray(object):
    """基于np扩展一个固定长度的动态数组"""

    # ----------------------------------------------------------------------
    def __init__(self, length, name = None, item_type = float):
        """"""
        self.name = name
        self._data = np.zeros(length, dtype=item_type)
        self._length = length
        self._dataSize = 0
        self._dtype = item_type
```
length:一般为你准备计算指标数据的长度，建议多设置20%左右

name:该数组记录的数据名称，方便区别不同的数组及数据的保存和加载

item_type：为准备记录数据的类型，具体的参考numpy的数据类型，一般建议价格用float(如果确定int更好)。

- append(self, value)

```
#----------------------------------------------------------------------
    def append(self, value):
        """动态添加数据"""
        self._data[0:self._length - 1] = self._data[1:self._length]
        # print self.name,value
        self._data[-1] = value
        self._dataSize += 1
        self._dataSize = min(self._dataSize, self._length)
```
这个方法主要利用错位复制更新数据，并更新数据大小
- def getData(self)

```
    #----------------------------------------------------------------------
    def getData(self):
        """获取数据"""
        return self._data
```
这个方法看起来比较简单，但用起来很方便，后面有使用例子。

另外，写了两个常用的函数方便使用，个人也可以根据自己需要拓展


```
#----------------------------------------------------------------------
def MA(self,m = None):
    """均价"""
    if m is None or m >= self.getDataSize():
        return self._data.mean()
    else:
        return self._data[0-m:].mean()
    
#----------------------------------------------------------------------
def STDDEV(self,m = None):
    """标准差"""
    if m is None or m >= self.getDataSize():
        return self._data.std()
    else:
        return self._data[0-m:].std()
```

其他的方法都比较简单，我直接上完整代码，大家斧正。
```
# encoding: UTF-8

import numpy as np

########################################################################
class DynamicArray(object):
    """基于np扩展一个固定长度的动态数组"""

    # ----------------------------------------------------------------------
    def __init__(self, length, name = None, item_type = float):
        """"""
        self.name = name
        self._data = np.zeros(length, dtype=item_type)
        self._length = length
        self._dataSize = 0
        self._dtype = item_type

    #----------------------------------------------------------------------
    def append(self, value):
        """动态添加数据"""
        self._data[0:self._length - 1] = self._data[1:self._length]
        # print self.name,value
        self._data[-1] = value
        self._dataSize += 1
        self._dataSize = min(self._dataSize, self._length)

    #----------------------------------------------------------------------
    def update(self, value):
        """更新数据"""
        self._data[-1] = value

    #----------------------------------------------------------------------
    def getData(self):
        """获取数据"""
        return self._data

    #----------------------------------------------------------------------
    def reinit(self):
        """清空数据"""
        self._data = self._data*0
        self._dataSize = 0

    #----------------------------------------------------------------------
    def getDataSize(self):
        """获取数据的数量"""
        return self._dataSize

    #----------------------------------------------------------------------
    def MA(self,m = None):
        """均价"""
        if m is None or m >= self.getDataSize():
            return self._data.mean()
        else:
            return self._data[0-m:].mean()
        
    #----------------------------------------------------------------------
    def STDDEV(self,m = None):
        """标准差"""
        if m is None or m >= self.getDataSize():
            return self._data.std()
        else:
            return self._data[0-m:].std()



```
- 举例
> 策略逻辑：连续两根Bar收阳，以最新价格价买入1手

定义数据

```
self.maxLength = 10
self._closeArray = DynamicArray(self.maxLength,'close')
self.close = self._closeArray.getData()

```

循环利用append加载本地历史数据

```
dataList = [1,2,3,4,5,6]
for m in dataList:
    self._closeArray.append(m)

```
保存到本地数据文件

直接保存self.close即可，这里就不啰嗦了。


onBar 更新数据

```
self.minType = 10  #10分钟周期bar
isInsertBar = False
close = tick.lastPrice
dateAndTime = datetime.strptime(' '.join([tick.date, tick.time]), '%Y%m%d %H:%M:%S.%f')
tickMinute = dateAndTime.minute
if tickMinute % self.minType == 0 and tickMinute!=self.tickMinute:
    self.tickMinute = tickMinute
    isInsertBar = True
if isInsertBar:
    self._closeArray.append(close)

```

交易逻辑

```
if self.close[-1] >self.close[-2] and self.close[-2] >self.close[-3]:
    self.buy(self.close[-1],1)

```


拓展为多周期

按照close数据的方法，新建一个数据，如 

```
self.maxLength_2 = 15
self._closeArray_15 = DynamicArray(self.maxLength_2,'close_15')
self.close_15 = self._closeArray_15.getData()

```
其他方法应用和之前一样，请参考上文。

计算时

```
if self.close[-1] > self.close_15[-1]:
    pass
```

---

## 四、使用talib中的技术指标
在开发CTA策略的时候可能会用到一些经典指标，这里简单介绍一下talib。
- 安装
群主写的很好，传送门[点我](http://www.vnpy.org/talib-tutorial.html)
- 使用

```
import talib as ta
import numpy as np
data = np.array([3,5,7,9,11,8,6,4])
# 均线
ma5 = ta.MA(data,5)
# 标准差
stdTa = ta.STDDEV(data, timeperiod=5, nbdev=1)
# 返回的数据是一个numpy数组

# 举例,onbar
if self.pos == 0:
    if ma5[-1] > ma5[-2] and ma5[-2] < ma5[-3]:
        self.buy(data[-1],1)
        pass

```
具体的指标及参数请参考talib函数说明（群里共享文件里有）。


