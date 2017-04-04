**作者：fxsome**

## 各文件功能说明

### \_init_.py

一般内容为空，含有该文件的目录，会被python视作一个模块。以我们正在说明的ctaAlgo目录为例，目录下有一个ctaBase.py文件，我们就可以在其他的项目文件中这样import：

```
import catAlgo.ctaBase
```
或者

```
from ctaAlgo import ctaBase
```

有了以上的代码，我们就可以直接使用ctaBase.py中定义的各种常量。

---
### ctaBase.py
本文件中包含了CTA模块中用到的一些基础设置、类和常量等。包括CTA引擎中涉及到的交易方向类型，数据库名称，CTA引擎中涉及的数据类定义。

```
from __future__ import division
```
有了这一句，10/3的结果就不是3，而是3.3333333333

本文件包含了3个在策略中使用的类：
- StopOrder(object)  策略中，本地停止单使用这个类型保存
- CtaBarData(object) K线数据使用这个类型保存
- CtaTickData(object) Tick数据使用这个类型保存

这三个类都只有构造函数，构造函数中定义了各个变量。请注意CtaTickData是在策略中使用的，在vtGateway中定义了另一个VtTickData类，也是关于tick数据的类型，它是供底层以及行情使用的。两者内容也不完全相同。

### ctaSetting.py
在本文件中引入所有希望在系统中使用的策略类。STRATEGY_CLASS字典中保存了需要运行的策略的名称和策略类的映射关系，用户的策略类写好后，先在该文件中引入，并设置好名称，然后在CTA_setting.json中写入具体每个策略对象的类和合约设置。
在默认状态，vnpy启用的是一个名为DoubleEmaDemo的策略，如果我们希望切换为AtrRsiStrategy策略，这个文件可以修改为下面的样子：

```
from strategyAtrRsi import AtrRsiStrategy
STRATEGY_CLASS = {}
STRATEGY_CLASS['AtrRsiStrategy'] = AtrRsiStrategy
```
### CTA_setting.json
在ctaSetting.py的文件说明中，我们提到了CTA_setting.json文件，它将在载入策略时被程序读取，它看起来是这样的

```
[
    {
        "name": "double ema",
        "className": "DoubleEmaDemo",
        "vtSymbol": "IF1602"
    }
]
```
其中的“double ema”可以修改为任意喜欢的名字，DoubleEmaDemo是策略的类名，请填写正确。“IF1602” 是合约名称，很多时候它是大小写敏感的，策略从这里知道我们想要针对什么品种来交易。

在ctaSetting.py的文件说明中，我们切换成了AtrRsiStrategy策略，仅仅这样做还不够，还需要修改本文件，交易品种为IF1703，修改成这样就可以了：

```
[
    {
        "name": "Money Making Machine ",
        "className": "AtrRsiStrategy",
        "vtSymbol": "IF1703"
    }
]
```
请注意，切换策略，ctaSetting.py和CTA_setting.json这两个文件都应该要修改。


### ctaHistoryData.py

使用vnpy，不论是回测，还是交易，有一个准备工作一定要做，那就是向数据库中填充数据。为此，我们介绍CTA模块中的ctaHistoryData.py文件，它的作用是将本地文件或者通联数据导入数据库。
#### 从本地文件导入数据库
从简单的开始，看看本地文件怎么导入数据库。这里假定您已经设置好本地的mongodb服务器，并启动。在ctaAlgo目录下，您可以找到一个IF0000_1min.csv文件，我们将要把这个文件中的内容，导入数据库。以windows为例，启动cmd，并进入ctaAlgo目录，输入：

```
python ctaHistoryData.py
```
如果一切顺利，过一会儿就能看到插入完毕，以及耗时的提示。这时候您就可以打开您的mongodb可视化工具，比如RoboMongo，查看数据是否如愿存入。

实现上述工作的，实际上是ctaHistoryData.py文件中的loadMcCsv()函数：

```
loadMcCsv('IF0000_1min.csv', MINUTE_DB_NAME, 'IF0000')
```

我们来看看这个函数的使用：
1. 第一个参数'IF0000_1min.csv'，指明了本地文件名，如果您自己的文件在其他位置，请输入完整路径，比如:

```
loadMcCsv(r'd:\xxx\xxx\xxx.csv', MINUTE_DB_NAME, 'IF0000')
```
2. 第二个参数MINUTE_DB_NAME，为数据库名称，这是个常量，实际内容为VnTrader_1Min_Db，使用可视化工具看到的数据库名称就是VnTrader_1Min_Db。

3. 第三个参数'IF0000',为品种名称。

这个函数的使用，对csv文件的格式要求比较严格，默认的为MultiCharts导出的历史数据，如果您有自己的文件，请确保与IF0000_1min.csv格式保持一致，此外，它不需要提前在数据库中建立新的数据库，这个函数会自动完成这一步。

#### 从通联数据导入数据库
vnpy整合了通联数据，下面大体的介绍一下本文件中相关的使用。
本文件中包含了一个HistoryDataEngine类，它的作用是帮助我们从通联下载数据，并插入数据库。数据包括，期货日线数据，期货日内分钟数据，股票日线数据。
函数说明：
##### \__init__(self)
HistoryDataEngine类的构造函数，它将初始化数据库的连接。
##### lastTradeDate(self)
获取最近交易日（只考虑工作日，无法检查国内假期），它返回一个年月日（'%Y%m%d'）格式的日期字符串
##### readFuturesProductSymbol(self)
查询所有期货产品代码，并以集合（set）的形式返回。
##### readFuturesSymbol(self)
查询所有期货合约代码，返回一个列表（list）。
##### downloadFuturesSymbol(self, tradeDate='')
下载所有期货的代码，并建立数据库，参数tradeDate如果不指定，将采用最近的工作日。如果指定，格式为年月日（'%Y%m%d'）。
##### downloadFuturesDailyBar(self, symbol)
下载期货合约的日行情，symbol为合约代码，若最后四位为0000（如IF0000），代表下载连续合约，下载数据将直接导入数据库。
##### downloadAllFuturesDailyBar(self)
下载所有期货的主力合约日行情，本函数将调用downloadFuturesDailyBar()，将下载所有的主力日线行情并导入数据库。
##### downloadFuturesIntradayBar(self, symbol)
下载期货的日内分钟行情并导入数据库，symbol为合约代码。
##### downloadEquitySymbol(self, tradeDate='')
下载所有股票的代码，并建立数据库，参数tradeDate如果不指定，将采用最近的工作日。如果指定，格式为年月日（'%Y%m%d'）。
##### downloadEquityDailyBar(self, symbol)
下载股票的日行情并导入数据库，symbol为股票代码。

以下载平安银行000001为例：

```
from time import sleep
e = HistoryDataEngine()
sleep(1)
e.downloadEquityDailyBar('000001')
```
上述代码就可以下载平安银行日线数据并导入数据库。



 
---

### ctaBacktesting.py
一旦数据库中有数据了，就可以考虑回测我们绞尽脑汁想出来的策略了，ctaBacktesting.py就是完成策略回测的关键文件。

本文件中包含的是CTA模块的回测引擎，回测引擎的API和CTA引擎一致，可以使用和实盘相同的代码进行回测，并含有一个多进程的优化引擎。简单来说，回测引擎通过回放数据库中的历史数据，并使用和实盘时相同的API来进行回测交易，在设定的历史数据回放完毕之后，将展示详细的回测报告，包括盈亏曲线图，以及胜率，盈亏比，总盈利等等信息。由于回测过程使用了和实盘一致的API，所以用于回测的策略代码，可以直接上实盘，这极大的提高了开发效率。

在文件底部有一个使用vnpy默认测试策略ctaDemo进行回测的案例。

本文件含有以下类：
- BacktestingEngine类   回测引擎类，整个回测过程由本类实现。
- OptimizationSetting类 优化参数类，通过回测优化参数由本类实现。
- TradingResult类       交易结果类，用于保存每一笔成交的详细信息。


#### BacktestingEngine类
##### def \__init__(self)  
BacktestingEngine类的构造函数，这里完成回测参数的初始化，设置诸如滑点、佣金、回测模式、合约大小、回测的起止时间等等参数。

##### def setStartDate(self, startDate='20100416', initDays=10)
用于设置回测的启动日期。默认的开始时间为2010年4月16日，初始化其后10天的历史数据用于指标计算，并以startDate+10天为回测启动的日期。函数没有返回值。

##### def setEndDate(self, endDate='')
设置回测的结束日期。sendDate默认为空，表示结束日期是最新时间，如果不为空，则结束时间为设置日期的23：59。

##### def setBacktestingMode(self, mode)
设置回测模式。回测模式分为2种：k线模式BAR_MODE; tick模式TICK_MODE。这两种模式的设置将会影响到回测所使用的历史数据是K线，还是tick数据。
##### def setDatabase(self, dbName, symbol)
设置历史数据所用的数据库。参数dbName为数据库名称，symbol为品种名称，比如：setDatabase(MINUTE_DB_NAME, 'ru1705')，意为使用ru1795合约的1分钟数据。

##### def loadHistoryData(self)
载入历史数据。根据setBacktestingMode设置的回测模式，以及setStartDate和setEndDate中的回测日期设置，首先载入用于指标计算的初始化数据，保存进一个列表self.initData；随后，过滤数据并获取用于回测的历史数据self.dbCursor。载入完成，屏幕会输出一个提示信息。
##### def runBacktesting(self)
运行回测。这个函数最开始就会调用loadHistoryData()函数以获得历史数据。回测开始后，先调用strategy.onInit()进行策略初始化，strategy指的是用来回测的策略，然后根据回测模式，遍历回放self.dbCursor中的历史数据。回放过程也就是推送历史数据进入strategy中onTick()函数或者onbar()函数的过程。
##### def newBar(self, bar)
参数bar为CtaBarData类型，从历史数据self.dbCursor的回放中读出，本函数调用self.crossLimitOrder(),self.crossStopOrder()分别用于实现撮合限价单和停止单，随后推送bar数据进入strategy.onBar()。如果回测模式为BAR_MODE，runBacktesting()将调用本函数，以实现k线级别的回测。
##### def newTick(self, tick):
参数tick为CtaTickData类型，从历史数据self.dbCursor的回放中读出，本函数调用self.crossLimitOrder(),self.crossStopOrder()分别用于实现撮合限价单和停止单，随后推送tick数据进入strategy.onTick()。如果回测模式为TICK_MODE，runBacktesting()将调用本函数，以实现tick级别的回测。
##### def initStrategy(self, strategyClass, setting=None)
初始化策略。stragetyClass类是用于回测的策略。setting是策略的参数设置，如果使用策略类中写好的默认设置则可以不传该参数。
##### def sendOrder(self, vtSymbol, orderType, price, volume, strategy)
发送限价订单。回测的发单由本函数实现，它和实盘过程的发单一样。所有的限价单保存在self.limitOrderDict字典中，所有未完成订单保存在self.workingLimitOrderDict字典中。本函数返回一个自增的orderID。
- vtSymbol，品种名称。如：‘rb1705’，‘EURUSD’；
- orderType，订单类型。常量，比如CTAORDER_BUY为‘买开’；
- price，订单价格；
- volume，下单仓位；
- strategy，该参数没有实际的意义，它使回测与实盘的发单函数保持一致。

##### def cancelOrder(self, vtOrderID)
撤单。vtOrderID为撤单目标，对应sendOrder()。本函数在self.workingLimitOrderDict中寻找对应order，设置订单状态为常量STATUS_CANCELLED，然后从字典中删除该order。

##### def sendStopOrder(self, vtSymbol, orderType, price, volume, strategy)
发送本地停止单。以买入开仓为例，现在市场价1000元，交易者希望价格上涨至1100时买入开仓，就可以使用本函数:sendorder('rb1705',CTAORDER_BUY,1100,1,strategy)。停止单是本地单，退出程序后失效。所有停止单都保存在self.stopOrderDict字典中，所有未完成的停止单都保存在self.workingStopOrderDict字典中。函数返回一个带'CtaStopOrder'前缀的自增stopOrderID。

- vtSymbol，品种名称。如：‘rb1705’，‘EURUSD’；
- orderType，订单类型。常量，比如CTAORDER_BUY为‘买开’；
- price，订单价格；
- volume，下单仓位；
- strategy，该参数没有实际的意义，它使回测与实盘的发单函数保持一致。


##### def cancelStopOrder(self, stopOrderID)
撤销停止单。stopOrderID为撤销的目标，对应sendStopOrder()。本函数在self.workingStopOrderDict中寻找对应order，设置订单状态为常量STOPORDER_CANCELLED，然后从字典中删除该order。
#####  def crossLimitOrder(self)
基于最新数据撮合限价单。
1. 当回测模式为BAR_MODE，也就是基于k线的回测时，限价单将以一下几种情况成交：
- 若买入方向限价单价格高于k线最低价，则会成交。
- 若卖出方向限价单价格低于k线最高价，则会成交。
- 在当前时间点前发出的买入委托可能的最优成交价为当前K线的开盘价。
- 在当前时间点前发出的卖出委托可能的最优成交价为当前K线的开盘价。

> 以买入为例：
> 1. 假设当根K线的OHLC分别为：100, 125, 90, 110
> 2. 假设在上一根K线结束(也是当前K线开始)的时刻，策略发出的委托为限价105
> 3. 则在实际中的成交价会是100而不是105，因为委托发出时市场的最优价格是100


2. 当回测模式为TICK_MODE，也就是基于tick的回测时，限价单将以一下几种情况成交：
- 若买入方向限价单价格高于tick的卖一价，则会成交。
- 若卖出方向限价单价格低于tick的买一价，则会成交。
- 在当前时间点前发出的买入委托可能的最优成交价为tick的卖一价。
- 在当前时间点前发出的卖出委托可能的最优成交价为tick的买一价。

撮合完成的委托，本函数会推送交易(onTrade())以及订单委托(onOrder())数据，并从self.workingLimitOrderDict中删除该限价单，所有成交均被保存在self.tradeDict字典中以备后用。
#####  def crossStopOrder(self)
基于最新数据撮合停止单。撮合规则与限价单相反：
1. 当回测模式为BAR_MODE，也就是基于k线的回测时，停止单将以一下几种情况成交：
- 若买入方向停止单价格低于该K线最高价，则会成交。
- 若卖出方向停止单价格高于该K线最低价，则会成交。
- 最优成交价，买入停止单不能低于K先开盘价，卖出停止单不能高于K线开盘价。
2. 当回测模式为TICK_MODE，也就是基于tick的回测时，停止将以一下几种情况成交：
- 若买入方向停止单价格低于tick的最新价，则会成交。
- 若卖出方向停止单价格高于tick的最新价，则会成交。
- 停止单的最优成交价为tick的最新价。

撮合完成的委托，本函数会推送交易(onTrade())以及订单委托(onOrder())数据，并从self.workingStopOrderDict中删除该停止单，所有成交均被保存在self.tradeDict字典中以备后用。
#####  def writeCtaLog(self, content)
记录日志。所有日志均被保存在self.LogList这个列表中。
#####  def output(self, content)
用于回测过程中在屏幕输出一些简要提示。

#####  def calculateBacktestingResult(self)
汇总计算回测结果。函数首先遍历self.tradeDict字典中的每一笔成交，通过使用TradingResult类计算每一笔交易的结果，并将逐笔结果保存在resultList列表中。然后基于每笔交易的结果，计算具体的盈亏曲线和最大回撤等结果数据，最终结果保存在一个字典中并由函数返回。若整个回测过程中没有任何交易，则返回一个空字典。

#####  def showBacktestingResult(self)
本函数用于输出回测结果，包括总盈亏，最大回撤，胜率，平均每笔盈亏，盈亏比等等数据，以及三个图：资金曲线、回撤柱图、盈亏统计图。其中回撤柱图意为当前资金与历史最高净值的差值；盈亏统计图意为统计同一盈亏水平的交易次数。

#####  def setSlippage(self, slippage)
设置回测过程滑点点数。参数slippage的值赋给self.slippage。

#####  def setSize(self, size)
设置合约大小，即每手数量。参数size的值赋给self.size。
#####  def setRate(self, rate)
设置佣金比例。参数rate的值赋给self.rate。
下面的代码即为手续费万分之0.3，请注意固定费率的品种请折算为佣金比例，或者通过设置滑点来模拟。

```
setRate(0.3/10000)
```
#####  def runOptimization(self, strategyClass, optimizationSetting)
遍历参数优化。参数strategyClass为待优化策略类，optimizationSetting为一个专用于设置优化过程的OptimizationSetting对象。

优化过程如下：
1. 首先通过OptimizationSetting对象获取优化参数和优化目标；
2. 随后遍历所有参数，应用到回测过程；
3. 最后按优化目标排序输出结果。

#####  def clearBacktestingResult(self)
清空之前回测的结果。本函数应用于优化函数runOptimization()的过程中，用于清空某次回测结果。

#####  def runParallelOptimization(self, strategyClass, optimizationSetting):
并行优化参数。参数strategyClass为待优化策略类，optimizationSetting为一个专用于设置优化过程的OptimizationSetting对象。本函数为runOptimization()函数的升级版（但无直接关系），它使用多进程优化，启动一个对应CPU核心数量的进程池并行遍历各个参数对应的回测过程。其过程与runOptimization()相近。

#### TradingResult类
这个类很简单，构造函数就完成了所有的工作，它处理了每笔交易的结果。
##### def __init__(self, entryPrice, entryDt, exitPrice, exitDt, volume, rate, slippage, size)
参数介绍：
- entryPrice，开仓价格
- exitPrice，平仓价格
- entryDt，开仓时间，datetime格式
- exitDt，平仓时间，datetime格式
- volume，交易数量，正数代表方向为买入，附属代表方向为卖出
- rate，交易费率
- slippage，滑点
- size，合约大小，即每手数量。

以下代码为例，result为Tradingresult的一个实例，然后我们就可以直接使用TradingResul的对每笔交易的处理结果。

```
result = TradingResult(entryTrade.price, entryTrade.dt, 
                       exitTrade.price, exitTrade.dt,
                       closedVolume, self.rate, self.slippage, self.size)
                                               

pnl=result.pnl #这笔交易的盈亏金额
turnover=result.turnover #这笔交易的成交金额
slippage=result.slippage #这笔交易的滑点成本
commision=result.commission #这笔交易的手续费成本

```
#### OptimizationSetting类
优化设置类。该类用于优化参数的准备工作，产生优化参数，设置优化目标。它在上面提到的优化参数函数runOptimization()以及runParallelOptimization()中应用。接下来我们看看他的函数：
##### def \__init__(self)
OptimizationSetting类的构造函数，这里初始化了一个OrderedDict有序字典以及优化目标字段。OrderedDict字典中保存的是参数名称以及对应的值。

##### def addParameter(self, name, start, end=None, step=None)
增加优化参数。本函数向self.paramDict这个有序字典中添加优化参数。
- name，待优化的参数名称。
- start,待优化参数起始数值。
- end，待优化参数终点数值。
- step,待优化参数的步长。

比如我们希望增加一个均线的参数优化项目，参数名称为malength，从2开始，到200结束，步长为2，也就是2，4，6，8，10....200，这样的参数被添加到等待优化的参数中，这样写：

```
addParameter(self, 'malength', start=2, end=100, step=2)
```
##### def generateSetting(self)
生成优化参数组合。本函数使用迭代工具产生所有等待优化参数的组合。这些组合打包成字典被保存在列表中，函数的返回值的就是这个列表。
#####  def setOptimizeTarget(self, target)
设置优化目标字段，比如总盈利金额。


---

除了三个类的定义，本文件也包含有两个在类中得到使用的函数：
#### def formatNumber(n)
格式化数字到字符串，函数的返回值就是该字符串。

#### def optimize()
多进程优化时跑在每个进程中运行的函数，在runParallelOptimization()函数中被使用。

在本文件的末尾，有一个针对ctaDemo的回测案例：

```
 # 以下内容是一段回测脚本的演示，用户可以根据自己的需求修改
    # 建议使用ipython notebook或者spyder来做回测
    # 同样可以在命令模式下进行回测（一行一行输入运行）
    from ctaDe mo import *
    
    # 创建回测引擎
    engine = BacktestingEngine()
    
    # 设置引擎的回测模式为K线
    engine.setBacktestingMode(engine.BAR_MODE)

    # 设置回测用的数据起始日期
    engine.setStartDate('20110101')
    
    # 载入历史数据到引擎中
    engine.setDatabase(MINUTE_DB_NAME, 'IF0000')
    
    # 设置产品相关参数
    engine.setSlippage(0.2)     # 股指1跳
    engine.setRate(0.3/10000)   # 万0.3
    engine.setSize(300)         # 股指合约大小    
    
    # 在引擎中创建策略对象
    engine.initStrategy(DoubleEmaDemo, {})
    
    # 开始跑回测
    engine.runBacktesting()
    
    # 显示回测结果
    # spyder或者ipython notebook中运行时，会弹出盈亏曲线图
    # 直接在cmd中回测则只会打印一些回测数值
    engine.showBacktestingResult()
```

### ctaTemplate.py
本文件包含了CTA引擎中的策略开发用模板，开发策略时需要继承CtaTemplate类,strategyAtrRSi.py文件中的策略AtrRsiStrategy类便继承自CtaTemplate类。接下来我们看看这个文件的详细内容。
#### CtaTemplate类
CTA策略模板类，这个类不能直接使用，直接使用将引起异常。

- 类的基本属性：

属性名称 | 意义| 初始默认值 | 备注
---|---|---|---
className | 策略类名称| 'CtaTemplate'
tickDbName | MongoDB中保存tick数据的数据库名称| TICK_DB_NAME
barDbName | MongoDB数据库的名称，K线数据库默认为1分钟| MINUTE_DB_NAME
name | 策略实例名称| EMPTY_UNICODE
vtSymbol | 交易的合约vt系统代码| EMPTY_STRING
productClass | 产品类型（只有IB接口需要）| EMPTY_STRING
currency | 货币（只有IB接口需要）| EMPTY_STRING
inited | 是否进行了初始化| False
trading | 是否启动交易，由引擎管理| False
pos | 持仓情况| 0 |pos值为正代表持有多仓，pos值为负代表持有空仓。该变量由ctaEngine.py文件中的CtaEngine类维护.
paramList | 参数列表，保存了参数的名称| ['name','className','author','vtSymbol']|列表中的参数将被显示在CTA策略窗口中
varList | 变量列表，保存了变量的名称| ['inited','trading','pos']|列表中的参数将被显示在CTA策略窗口中
- 类的函数：
##### def \__init__(self, ctaEngine, setting)
类的构造函数。实现设置策略的参数，即self.paramList列表中的参数，通过字典setting读取。
##### def onInit(self)
初始化策略（必须由用户继承实现）。函数中：

```
raise NotImplementedError
```

这是为了模拟抽象类，也就是不允许直接使用ctaTemplate类中的方法，用户应当继承之后重新实现。直接使用本类的方法，会引起异常，意为尚未实现的方法。（下同）
##### def onStart(self)
启动策略（必须由用户继承实现）。
##### def onStop(self)
停止策略（必须由用户继承实现）。
##### def onTick(self, tick)
收到行情TICK推送（必须由用户继承实现）。
##### def onOrder(self, order)
收到委托变化推送（必须由用户继承实现）。
##### def onTrade(self, trade)
收到成交推送（必须由用户继承实现）。
##### def onBar(self, bar)
收到Bar推送（必须由用户继承实现）。
##### def buy(self, price, volume, stop=False)
买入开仓函数。函数调用并返回SendOrder函数。参数说明：
- price，买入开仓价格。
- volume，买入开仓数量。
- stop，是否本地停止单，默认为False。

##### def sell(self, price, volume, stop=False)
卖出平仓函数。函数调用并返回SendOrder函数。参数说明：
- price，卖出平仓价格。
- volume，卖出平仓数量。
- stop，是否本地停止单，默认为False。

##### def short(self, price, volume, stop=False)
卖出开仓函数。函数调用并返回SendOrder函数。参数说明：
- price，卖出开仓价格。
- volume，卖出开仓数量。
- stop，是否本地停止单，默认为False。

##### def cover(self, price, volume, stop=False)
买入平仓函数。函数调用并返回SendOrder函数。参数说明：
- price，买入平仓价格。
- volume，买入平仓数量。
- stop，是否本地停止单，默认为False。

##### def sendOrder(self, orderType, price, volume, stop=False)
发送委托。若self.trading为True，也就是允许交易时，本函数才能发单。如果是本地停止单，则调用并返回ctaEngine类中的sendStopOrder()函数，否则调用being返回ctaEngine类中的sendOrder()函数。如果未允许交易，函数将返回vtOrderID，否则返回空字符串。
参数说明：
- orderType，交易方向类型，可使用的有：CTAORDER_BUY，CTAORDER_SELL，CTAORDER_SHORT，CTAORDER_COVER；分别代表：买开，卖平，卖开，买平。具体请查阅ctaBase.py文件。
- price，委托价格
- volume，委托数量
- stop，是否本地停止单


##### def cancelOrder(self, vtOrderID)
撤销委托。如果发单号vtOrderID为空字符串，则不进行后续操作。如果vtOrderID中带有前缀STOPORDERPREFIX，则意味着需要撤销的是本地停止单，该函数将调用ctaEngine类中的cancelStopOrder()函数，否则，将调用ctaEngine类中的cancelOrder()函数进行撤单操作。

##### def insertTick(self, tick)
函数调用ctaEngine类中的insertData()方法实现向数据库中插入tick数据。参数tick为CtaTickData类型。
##### def insertBar(self, bar)
函数调用ctaEngine类中的insertData()方法实现向数据库中插入bar数据。参数bar为CtaBarData类型。

##### def loadTick(self, days)
读取tick数据。函数调用并返回ctaEngine类中的loadTick()函数，参数days为上溯日数。


##### def loadBar(self, days)
读取Bar数据。函数调用并返回ctaEngine类中的loadBar()函数，参数days为上溯日数。
##### def writeCtaLog(self, content)
记录CTA日志。函数调用ctaEngie类中的writeCtaLog()函数，在CTA策略窗口的下方日志区域，输出一条带有策略名称的日志。

##### def putEvent(self)
发出策略状态变化事件。函数调用ctaEngie类中的putStrategyEvent()函数，通常用于界面的更新。

##### getEngineType(self)
查询当前运行的环境。函数返回ctaEngie类中的engineType变量，它表面策略是处于实盘还是回测状态。返回值可能为：ENGINETYPE_BACKTESTING或ENGINETYPE_TRADING。


### ctaEngine.py
本文件中实现了CTA策略引擎，针对CTA类型的策略，抽象简化了部分底层接口的功能。
文件中包含2个类：
- CtaEngine类，即CTA策略引擎。
- PositionBuffer类，用于维护本地的持仓数据。
#### CtaEngine类
##### def \__init__(self, mainEngine, eventEngine)
CtaEngine类的构造函数。在VNPY中，初始化主引擎MainEngine时，即会调用CtaEngine类的构造函数，产生CtaEngine类的实例。
- 参数mainEngine为主引擎类MainEngine的实例。
- 参数eventEngine为事件引擎类EventEngine的实例。

本函数初始化了以下类变量：

变量名称 | 说明
---|---
self.mainEngine | 指向主引擎MainEngine实例。
self.eventEngine | 指向事件引擎eventEngine实例。
self.today | 当前日期
self.strategyDict | 保存策略实例的字典,key为策略名称，value为策略实例，注意策略名称不允许重复。
self.tickStrategyDict | 保存vtSymbol和策略实例映射的字典（用于推送tick数据），key为vtSymbol，value为包含所有相关strategy对象的list。
self.orderStrategyDict | 保存vtOrderID和strategy对象映射的字典（用于推送order和trade数据），key为vtOrderID，value为strategy对象。
self.stopOrderCount | 本地停止单编号计数，初始化为0。
self.stopOrderDict | 所有本地停止单字典，key为stopOrderID，value为stopOrder对象。
self.workingStopOrderDict | 生效中的本地停止单字典，停止单撤销后会从本字典中删除。
 self.posBufferDict | 持仓缓存字典，key为vtSymbol，value为PositionBuffer对象。
 self.engineType | 值为ENGINETYPE_TRADING，引擎类型为实盘。
-  在变量初始化之后，通过调用类自身的self.registerEvent()函数，注册事件监听，详细情况见self.registerEvent()函数介绍。
 
##### def sendOrder(self, vtSymbol, orderType, price, volume, strategy)
发单函数。在ctaTemplate中定义的buy(),sell(),cover(),short()等方法就是通过调用本函数实现下单。

**函数参数说明**：

参数名称 | 说明
---|---
vtSymbol | 合约代码，比如'rb1705'
orderType | CTA委托类型，该类型在ctaBase.py中定义，比如CTAORDER_BUY为买开。
price | 限价单价格。
volume | 委托数量。
strategy | CTA策略对象的实例。在ctaTemplate类中调用函数时，该参数为self，即策略类本身的实例。
**下面看函数的实现**：

本函数中的req为VtOrderReq类型，这个类型在vtGateway.py文件中定义，是专用于发单时传入的对象类。

上期所的平仓严格区分平今和平昨，发送委托需要根据具体的交易所区别对待，因此在发单前需要先通过主引擎获取合约对应的交易所名称。就是下面的语句：

```
contract = self.mainEngine.getContract(vtSymbol)
req.symbol = contract.symbol
req.exchange = contract.exchange
```
symbol为合约的名称，exchange为交易所名称。从参数orderType传入的委托类型经过映射，分解为req.offset和req.direction，对于非上期所的品种，简单的映射即可，但如果是上期所，函数做了下面的工作：首先获取持仓缓存数据（为了知道是否有今仓），如果获取失败，则默认为平昨；如果获取成功，再判断是否有今仓，如果有则使用平今，否则使用平昨。

在req赋值完成之后，本函数调用主引擎中的sendOrder()方法发送委托，并获取到vtOrderID，然后将vrOrderID和策略的映射关系保存在self.orderStrategyDict字典中，这样做之后，收到的委托回报和成交回报就可以正确的提交到对应的策略，不至于乱套。

最后本函数在CTA策略窗口输出发送委托的日志，并返回vtOrderID。

##### def cancelOrder(self, vtOrderID)
撤销委托。ctaTemplate.py文件中的撤单即调用本函数实现。

参数vtOrderID为期望撤销的订单编号。
首先通过主引擎的getOrder()获取报单对象order，它是VtOrderData类型，这个类型在vtGateway.py文件中定义。

如果order不为空，也就是查询到了这个报单，检查是否报单还有效，只有有效时才发出撤单指令，全都已经成交和已经撤销的委托不能再次撤销。

在填充VtCancelOrderReq类型的实例之后，本函数调用主引擎的cancelOrder()方法进行撤单。本函数没有返回值。

##### def sendStopOrder(self, vtSymbol, orderType, price, volume, strategy)
发停止单（本地实现）。ctaTemplate.py文件中的本地停止单即调用本函数实现。

**函数参数说明**：

参数名称 | 说明
---|---
vtSymbol | 合约代码，比如'rb1705'
orderType | CTA委托类型，该类型在ctaBase.py中定义，比如CTAORDER_BUY为买开。
price | 限价单价格。
volume | 委托数量。
strategy | CTA策略对象的实例。在ctaTemplate类中调用函数时，该参数为self，即策略类本身的实例。

**下面看函数的实现**：

本地停止单的委托编号stopOrderID，是一个带前缀的自增型字符串，比如'CtaStopOrder168'。so是一个StopOrder类型的数据，StopOrder类型定义于ctaBase.py文件，保存了发送本地停止单时所需的各个变量。填充完so数据之后，将so和stopOrderID的映射关系保存在self.stopOrderDict和self.workingStopOrderDict这两个字典中，self.stopOrderDict中的信息不会被删除，而self.workingStopOrderDict中的本地停止单在以下三种情况下就会被移除：
1. 本地停止单被撤销。
2. 本地停止单被触发。
3. stopStrategy()方法被调用，也就是策略被停止时，所有该策略发出的本地停止单都会被撤销。

本函数返回本地停止单的委托编号stopOrderID。

##### def cancelStopOrder(self, stopOrderID)
撤销本地停止单。参数stopOrderID为期望被撤销的本地停止单编号。由于是本地实现，所以比较简单，查询self.workingStopOrderDict字典中是否含有stopOrderID对应的停止单，如果有，则置停止单的状态为已撤销，并将其从self.workingStopOrderDict字典中删除。

##### def processStopOrder(self, tick)
收到行情后处理本地停止单（检查是否要立即发出），本函数在processTickEvent()方法中被调用，也就是每当策略绑定的合约有新的tick到来，就检查一次是否触发本地停止单。

参数tick，为VtTickData类，也就是Tick行情数据类，它在vtGateway.py中定义。在获取到tick数据之后，首先检查是否有策略交易该合约，然后遍历等待中的停止单，检查是否会被触发，如果复合触发条件（详情请参阅ctaTemplate.py文件中关于本地停止单的说明），则通过self.sendOrder()方法将委托发出，委托价格为**涨停价**或者**跌停价**。

发送委托时，本地停止单的状态被置为已经触发STOPORDER_TRIGGERED；发出委托后，对应的本地停止单会从self.workingStopOrderDict字典中删除。

##### def processTickEvent(self, event)
处理tick行情推送。该函数被注册绑定为处理EVENT_TICK事件的专用函数，参数event取自事件引擎的推送，它是Event类型数据，该数据类型在eventEngine.py中定义，有两个属性，一个是事件类型type_，另一个是用于保存具体的事件数据的字典dict_。

本函数从evnet的属性dict_中获取到tick数据之后，首先处理本地停止单processStopOrder()方法。随后将tick推送到对应的策略实例进行处理,也就是触发策略中的onTick()方法。在ctaEngine类的属性说明中提到的self.tickStrategyDict字典在此处得到应用。

##### def processOrderEvent(self, event)
处理委托推送。该函数被注册绑定为处理EVENT_ORDER事件的专用函数，参数event取自事件引擎的推送，它是Event类型数据，该数据类型在eventEngine.py中定义，有两个属性，一个是事件类型type_，另一个是用于保存具体的事件数据的字典dict_。

本函数从evnet的属性dict_中获取到order数据之后，将其推送到对应的策略实例中进行处理，也就是触发策略的onOrder()方法。在ctaEngine类的属性说明中提到的self.orderStrategyDict字典在此处得到应用。

##### def processTradeEvent(self, event)
处理成交推送。该函数被注册绑定为处理EVENT_ORDER事件的专用函数，参数event取自事件引擎的推送，它是Event类型数据，该数据类型在eventEngine.py中定义，有两个属性，一个是事件类型type_，另一个是用于保存具体的事件数据的字典dict_。

本函数从evnet的属性dict_中获取到trade数据之后，首先找到与vtOrderID对应的策略，然后根据trade中的交易方向direction和成交数量volume，计算策略持仓pos的值。此后本函数
将trade数据推送到对应的策略实例中进行处理，也就是触发策略的onTrade()方法。在ctaEngine类的属性说明中提到的self.orderStrategyDict字典在此处得到应用。

由于上期所严格区分今仓昨仓，本函数接下来更新了self.posBufferDict字典中今仓和昨仓，该字典在self.sendOrder()方法作为平仓的依据，这样保障平仓时不出错。

##### def processPositionEvent(self, event)
处理持仓推送。该函数被注册绑定为处理EVENT_POSITION事件的专用函数，参数event取自事件引擎的推送，它是Event类型数据，该数据类型在eventEngine.py中定义，有两个属性，一个是事件类型type_，另一个是用于保存具体的事件数据的字典dict_。

本函数从evnet的属性dict_中获取到pos数据之后，即着手更新持仓缓存数据self.posBufferDict。

##### def registerEvent(self)
注册事件监听，所有需要事件引擎处理的事件均需要一个对应的方法来处理该事件，这个对应的过程就是注册事件监听。在ctaEngine的实例初始化时，本方法被调用，共计4个事件被注册：
1. EVENT_TICK事件交由self.processTickEvent()处理
2. EVENT_ORDER事件交由self.processOrderEvent()处理
3. EVENT_TRADE事件交由self.processTradeEvent()处理
4. EVENT_POSITION事件交由self.processPositionEvent()处理。

##### def insertData(self, dbName, collectionName, data)
插入数据到数据库。策略模版ctaTemplate.py文件中的insertTick()和insertBar()方法都是通过调用本方法实现。

**参数说明**：

参数名称 | 说明
---|---
dbName | 数据库名称，比如TICK_DB_NAME，MINUTE_DB_NAME等等
collectionName | 数据库中的合约名称，比如'rb1705'
data | data可以是CtaTickData或者CtaBarData类型。

本函数是通过调用主引擎的dbInsert()函数实现。

##### def loadBar(self, dbName, collectionName, days)
从数据库中读取Bar数据，载入从现在开始，上溯days天的bar数据。策略模版ctaTemplate.py文件中的loadbar()调用本函数实现。

**参数说明**：

参数名称 | 说明
---|---
dbName | 数据库名称，比如MINUTE_DB_NAME
collectionName | 数据库中的合约名称，比如'rb1705'
days | 载入数据上溯的天数。
本函数通过主引擎的dbQuery()方法获取数据之后，遍历这些数据，并将数据保存在一个列表中返回，列表的内容为ctaBardata()类型。

##### def loadTick(self, dbName, collectionName, days)
从数据库中读取tick数据，载入从现在开始，上溯days天的tick数据。策略模版ctaTemplate.py文件中的loadtick()调用本函数实现。

**参数说明**：

参数名称 | 说明
---|---
dbName | 数据库名称，比如TICK_DB_NAME
collectionName | 数据库中的合约名称，比如'rb1705'
days | 载入数据上溯的天数。
本函数通过主引擎的dbQuery()方法获取数据之后，遍历这些数据，并将数据保存在一个列表中返回，列表的内容为CtaTickData()类型。

##### def writeCtaLog(self, content)
发出CTA模块日志事件。vnpy中的日志也是通过事件引擎得以实现。参数content是日志内容。本函数将事件类型EVENT_CTA_LOG和日志内容VtLogData，打包成Event类型，推送到事件引擎。

##### def loadStrategy(self, setting)
载入策略。打开CTA策略窗口之后，如果想要使策略运行，首先要做的就是加载策略，本函数就是实现加载策略的核心方法，在self.laodSetting()方法中会调用本函数。

参数setting是一个字典类型，由self.laodSetting()方法传入，其中保存有策略名称，策略类名称。在获取到这两个名称之后，本函数创建策略类的实例，并将策略实例和tick(vtSymbol)的映射关系保存在self.tickStrategyDict中。

随后通过vtSymbol订阅合约，这个过程是通过调用主引擎的subscribe()方法实现。
##### def initStrategy(self, name)
载入策略之后，就可以初始化策略，也就是本函数。实际上它是调用了策略类中的onInit()方法。参数name为策略名称。
##### def startStrategy(self, name)
这是运行一个策略的第三步（前面分别是载入策略，初始化策略），启动策略。参数name为策略名称。本函数主要完成了两个工作：
1. 置策略的trading变量为True，在发送委托的方法中，如果trading为False，是无法下单的。
2. 调用策略的onStart()方法。

##### def stopStrategy(self, name)
策略启动后，如果想停止策略，就是调用本函数。参数name是策略名称。本函数主要完成了以下工作：
1. 置策略的trading变量为Fasle，不允许发送委托。
2. 调用策略的onStop()方法。
3. 撤销该策略发出的所有限价委托单。
4. 撤销该策略发出的所有本地停止单。

##### def saveSetting(self)
保存策略配置。策略设置会保存到CTA_setting.json文件中。

##### def loadSetting(self)
读取策略配置。本函数不只是读取策略，还会使用self.loadStrategy()方法载入CTA_setting.json中所有的策略。最后通过self.loadPosition()载入数据库中保存的持仓信息。
##### def getStrategyVar(self, name)
获取策略当前的变量字典。参数name是策略名称，在载入策略之后，可以通过本方法获取当前策略的变量字典，也就是策略中的varList列表中的变量名称和赋值，他们将被保存在一个字典中返回给本函数。
##### def getStrategyParam(self, name)
获取策略的参数字典。参数name是策略名称，在载入策略之后，可以通过本方法获取当前策略的参数字典，也就是策略中的paramList列表中的参数名称和赋值，他们将被保存在一个字典中返回给本函数。

##### def putStrategyEvent(self, name)
触发策略状态变化事件（通常用于通知GUI更新）。参数name为策略名称，策略模版ctaTemplate.py中的putevent()方法就是通过调用本函数实现。

##### def callStrategyFunc(self, strategy, func, params=None)
调用策略的函数。在CtaEngine中调用策略的onTick,onOrder,onTrade,onStart等等方法，都是通过本函数实现。

参数说明：
参数名称 | 说明
---|---
strategy | 策略类实例
func | 策略中的函数名称，比如strategy.onStop
params | 参数func所指函数的参数，默认为空
如果调用失败触发异常，策略的状态会被重置，策略的变量trading和inited被赋False，这会导致无法下单。

##### def savePosition(self)
保存所有策略的持仓情况到数据库。更新数据库是通过主引擎的dbUpdate()方法实现。保存的格式为：

```
'name': 策略名称,
'vtSymbol': 合约名称,
'pos': 持仓数量
```
可以看出，这里不区分今昨，只保存持仓总数。


##### def loadPosition(self)
从数据库载入策略的持仓情况。本函数更新的是策略中的pos变量。

#### PositionBuffer类
用于持仓缓存信息（本地维护的持仓数据）的类。由于上期所严格区分今昨，为了尽可能实时的更新持仓，设计了本类。
函数说明：

**def \__init__(self)**

类的构造函数中初始化了多空持仓等变量。


**def updatePositionData(self, pos)**

更新持仓数据。参数pos是事件引擎推送过来的VtPositionData持仓数据类型，这个数据类型在vtGateway.py文件中定义。

本函数根据持仓查询推送过来的VtPositionData持仓数据更新多、空、、今昨等持仓信息，并保存在构造函数初始化的那些变量中。

**def updateTradeData(self, trade)**

更新成交数据。参数trade是事件引擎推送过来的VtTradeData成交回报数据类型，这个数据类型在vtGateway.py文件中定义。

本函数根据成交回报推送过来的VtTradeData成交数据，更新多、空、、今昨等持仓信息，并保存在构造函数初始化的那些变量中。



### ctaDemo.py
策略是交易的核心，文件中包含了两个类：DoubleEmaDemo类和OrderManagementDemo类，他们都继承自CtaTemplate类这个策略模版，实现了两个策略：

策略类名称 | 说明
---|---
DoubleEmaDemo类 | 这是VNPY的默认策略，一个最简单的双指数均线策略。
OrderManagementDemo类| 基于tick级别细粒度撤单追单测试demo。
VNPY中对于一个策略来说，有几个方法是必须的，先按照交易的流程简要说明一下，然后我们再详细的说：

关键方法| 说明
---|---
def onInit(self)| 初始化策略，初始化策略参数，载入历史数据等工作。
def onStart(self)| 启动策略。
def onTick(self, tick) | 处理接收到的tick数据，达到条件时，交易可以发生在此时。
def onBar(self, bar) | 积攒足够的tick之后将会触发新的K线生成，达到条件时，交易可以发生在此时。
def onOrder(self, order) | 发出的委托状态变化时，将触发onOrder方法。
def onTrade(self, trade) | 发出的委托成交时，将触发onTrade方法。
def onStop(self) | 停止策略。
以上就是一个策略的完整流程。下面看看文件中两个类的具体实现：
#### DoubleEmaDemo类
一分钟周期的双指数均线策略Demo。类在构造时，初始化了不少策略参数，比如:

```
fastK = 0.9     # 快速EMA参数
slowK = 0.1     # 慢速EMA参数
initDays = 10   # 初始化数据所用的天数
```
paramList，和varList分别是显示在CTA策略窗口中的参数和变量列表。

**def \__init__(self, ctaEngine, setting)**

类的构造函数。父类CtaTemplate的构造函数中设置了用于显示在CTA窗口上的策略的参数，为了调用父类CtaTemplate的构造函数：

```
super(DoubleEmaDemo, self).__init__(ctaEngine, setting)
```
随后，初始化策略中的可变对象属性：列表self.fastMA和self.slowMA。VNPY建议策略类中的可变对象属性（通常是list和dict等），在策略初始化时重新创建，否则会出现多个策略实例之间数据共享的情况，有可能导致潜在的策略逻辑错误风险，策略类中的这些可变对象属性可以选择不写，全都放在__init__下面，写主要是为了阅读。

**def onInit(self)**

初始化策略。调用父类中的self.loadBar()载入历史k线，然后逐个推送到onBar()方法中，在onBar()方法中将对这些数据进行处理，积攒K线，计算指标这些工作。

**def onStart(self)**

启动策略。CTA策略窗口中点击了启动策略之后，ctaEngine中将触发策略中的本方法，通知策略启动。


**def onStop(self)**

停止策略。CTA策略窗口中点击了停止策略之后，ctaEngine中将触发策略中的本方法，通知策略停止。

**def onTick(self, tick)**

收到行情TICK推送。参数tick是从ctaEngine中传来的CtaTickData类型数据，其内容如下：

```
class CtaTickData(object):
    """Tick数据"""

    #----------------------------------------------------------------------
    def __init__(self):
        """Constructor"""       
        self.vtSymbol = EMPTY_STRING            # vt系统代码
        self.symbol = EMPTY_STRING              # 合约代码
        self.exchange = EMPTY_STRING            # 交易所代码

        # 成交数据
        self.lastPrice = EMPTY_FLOAT            # 最新成交价
        self.volume = EMPTY_INT                 # 最新成交量
        self.openInterest = EMPTY_INT           # 持仓量
        
        self.upperLimit = EMPTY_FLOAT           # 涨停价
        self.lowerLimit = EMPTY_FLOAT           # 跌停价
        
        # tick的时间
        self.date = EMPTY_STRING            # 日期
        self.time = EMPTY_STRING            # 时间
        self.datetime = None                # python的datetime时间对象
        
        # 五档行情
        self.bidPrice1 = EMPTY_FLOAT
        self.bidPrice2 = EMPTY_FLOAT
        self.bidPrice3 = EMPTY_FLOAT
        self.bidPrice4 = EMPTY_FLOAT
        self.bidPrice5 = EMPTY_FLOAT
        
        self.askPrice1 = EMPTY_FLOAT
        self.askPrice2 = EMPTY_FLOAT
        self.askPrice3 = EMPTY_FLOAT
        self.askPrice4 = EMPTY_FLOAT
        self.askPrice5 = EMPTY_FLOAT        
        
        self.bidVolume1 = EMPTY_INT
        self.bidVolume2 = EMPTY_INT
        self.bidVolume3 = EMPTY_INT
        self.bidVolume4 = EMPTY_INT
        self.bidVolume5 = EMPTY_INT
        
        self.askVolume1 = EMPTY_INT
        self.askVolume2 = EMPTY_INT
        self.askVolume3 = EMPTY_INT
        self.askVolume4 = EMPTY_INT
        self.askVolume5 = EMPTY_INT    
```
为了累计K线，需要先获得tick的时间信息中的分钟数，若分钟数不同，则将Bar推送到onBar()方法，意为新的k线产生。对于国内的CTP来说，tick中所带的成交量volume不是此刻交易的数量，而是本交易日起到此刻所有的交易量，生成K线时应注意计算，DoubleEmaDemo作为一个简单演示策略没有考虑这种情况。

**def onBar(self, bar)**
收到Bar推送。收到onTick()推送的K线数据，bar参数为CtaBarData类型，在onTick()中被填充，其内容为：

```
class CtaBarData(object):
    def __init__(self):
        """Constructor"""
        self.vtSymbol = EMPTY_STRING        # vt系统代码
        self.symbol = EMPTY_STRING          # 代码
        self.exchange = EMPTY_STRING        # 交易所
    
        self.open = EMPTY_FLOAT             # OHLC
        self.high = EMPTY_FLOAT
        self.low = EMPTY_FLOAT
        self.close = EMPTY_FLOAT
        
        self.date = EMPTY_STRING            # bar开始的时间，日期
        self.time = EMPTY_STRING            # 时间
        self.datetime = None                # python的datetime时间对象
        
        self.volume = EMPTY_INT             # 成交量
        self.openInterest = EMPTY_INT       # 持仓量
```

收到Bar推送后，DoubleEmaDemo首先计算快慢均线并保存在self.fastMa和self.slowMa这两个列表中，然后判断买卖。如果持仓self.pos为零且满足开仓条件则发出开仓指令。


**def onOrder(self, order)**

收到委托变化推送，本策略没有处理订单回报。参数order为ctaEngine推送过来的VtOrderData类型，其内容为：

```
class VtOrderData(VtBaseData):
    """订单数据类"""

    #----------------------------------------------------------------------
    def __init__(self):
        """Constructor"""
        super(VtOrderData, self).__init__()
        
        # 代码编号相关
        self.symbol = EMPTY_STRING              # 合约代码
        self.exchange = EMPTY_STRING            # 交易所代码
        self.vtSymbol = EMPTY_STRING            # 合约在vt系统中的唯一代码，通常是 合约代码.交易所代码
        
        self.orderID = EMPTY_STRING             # 订单编号
        self.vtOrderID = EMPTY_STRING           # 订单在vt系统中的唯一编号，通常是 Gateway名.订单编号
        
        # 报单相关
        self.direction = EMPTY_UNICODE          # 报单方向
        self.offset = EMPTY_UNICODE             # 报单开平仓
        self.price = EMPTY_FLOAT                # 报单价格
        self.totalVolume = EMPTY_INT            # 报单总数量
        self.tradedVolume = EMPTY_INT           # 报单成交数量
        self.status = EMPTY_UNICODE             # 报单状态
        
        self.orderTime = EMPTY_STRING           # 发单时间
        self.cancelTime = EMPTY_STRING          # 撤单时间
        
        # CTP/LTS相关
        self.frontID = EMPTY_INT                # 前置机编号
        self.sessionID = EMPTY_INT              # 连接编号
```
比如我们想要在收到订单被撤销完成通知时，在日志中输出一些提醒可以这样写：

```
if order.status==STATUS_CANCELLED:
    self.writeCtaLog(order.orderID+u'订单已经撤销！')
```
当然除了发送log也可以直接加入其他条件判断是否开平仓，这里不再累述。

**def onTrade(self, trade)**

收到成交推送，本策略没有处理成交回报。参数trade为ctaEngine推送过来的VtTradeData类型，其内容为：

```
class VtTradeData(VtBaseData):
    """成交数据类"""

    #----------------------------------------------------------------------
    def __init__(self):
        """Constructor"""
        super(VtTradeData, self).__init__()
        
        # 代码编号相关
        self.symbol = EMPTY_STRING              # 合约代码
        self.exchange = EMPTY_STRING            # 交易所代码
        self.vtSymbol = EMPTY_STRING            # 合约在vt系统中的唯一代码，通常是 合约代码.交易所代码
        
        self.tradeID = EMPTY_STRING             # 成交编号
        self.vtTradeID = EMPTY_STRING           # 成交在vt系统中的唯一编号，通常是 Gateway名.成交编号
        
        self.orderID = EMPTY_STRING             # 订单编号
        self.vtOrderID = EMPTY_STRING           # 订单在vt系统中的唯一编号，通常是 Gateway名.订单编号
        
        # 成交相关
        self.direction = EMPTY_UNICODE          # 成交方向
        self.offset = EMPTY_UNICODE             # 成交开平仓
        self.price = EMPTY_FLOAT                # 成交价格
        self.volume = EMPTY_INT                 # 成交数量
        self.tradeTime = EMPTY_STRING           # 成交时间
```
比如我们想要收到开仓的成交回报时，在日志中输出相关信息可以这样写：

```
if trade.offset==OFFSET_OPEN:
    self.writeCtaLog(u'订单已经成交！成交数量：'+str(trade.volume))
```


#### class OrderManagementDemo(CtaTemplate)
该策略是基于tick级别细粒度撤单追单测试demo，和ctaDemo在k线生成时发送开平仓指令不同，本策略在每次收到tick数据，也就是ontick()函数中判断买卖条件，发送开平指令。其他均与ctaDemo相同。

### strategyAtrRsi.py
本文件和ctaDemo.py类似，是AtrRsiStrategy策略的实现，除了策略开平仓条件不同，和ctaDemo策略并无太大区别。在文件的末尾提供了直接运行本文件即可对本策略进行回测的功能，关于回测功能的使用，可以参考ctaBacktesting.py文件中的相关内容。

### uiCtaWidget.py
本文件是CTA策略窗口的界面控制组件相关内容，内分三个类：

类名 | 说明
---|---
CtaValueMonitor | 参数监控组件，用于显示策略中paramList和varList中的参数和变量。
CtaStrategyManager | 策略管理组件，用于初始化策略，启停策略等操作。
CtaEngineManager | CTA引擎管理组件，用于初始化界面、加载策略等操作。
![image](http://p1.bpimg.com/4851/90f24d0362c60a8c.png)
在打开vnTrader之后，想要启动策略，需要执行以下下的操作，点击主界面“算法”菜单--选择“CTA策略”，在弹出的CTA策略窗口中，点击"加载策略"，随后点击"初始化"按钮，点击"启动"按钮，如果一切顺利，策略就启动了。下面介绍一下本文件中三个类：
#### class CtaValueMonitor(QtGui.QTableWidget)
参数监控类。这个类用于在CTA策略窗口显示策略里的paramList和varList中的参数和变量。

**def initUi(self)**

初始化界面，设置了行数，隐藏垂直表头，设定表格的最大高度。


**def updateData(self, data)**

更新将要显示的数据，参数data是一个字典，本文件中，在CtaStrategyManager类中的updateMonitor方法调用本函数，实现刷新策略界面显示数据的功能。

**class CtaStrategyManager(QtGui.QGroupBox)**

策略管理组件，实现初始化界面，更新策略界面，启停策略等功能。

**def __init__(self, ctaEngine, eventEngine, name, parent=None)**

CtaStrategyManager类的构造函数，为了通过事件引擎获取策略参数，本函数中初始化了ctaEngine以及eventEngine。随后，调用self.initUi()初始化界面，self.registerEvent()注册事件监听。

**def initUi(self)**

初始化界面，界面中的按钮，参数监控组件的位置，高度等初始化，关联点击按钮与具体实现的方法。比如：


```
buttonStart = QtGui.QPushButton(u'启动')
buttonStart.clicked.connect(self.start)
```

这两句代码就将点击启动按钮与调用CtaStrategyManager中的start()方法关联起来，而start()方法实现的就是启动策略这一功能。

**def updateMonitor(self, event=None)**

显示策略最新状态。通过ctaEngine获取到策略参数和变量，然后调用ctaValueMonitor对象的updateData()方法更新界面。

**def registerEvent(self)**

注册事件监听，调用事件引擎的register方法之后，收到的所有EVENT_CTA_STRATEGY+self.name事件类型都将交给updateMonitor方法处理。常常有小伙伴问策略中的self.putevent()是什么意思。实际上，它就是将EVENT_CTA_STRATEGY+self.name事件类型推送到事件引擎处理，而该事件就是由updateMonitor方法处理的，也就是putevent()方法只是用于更新界面上显示的参数，即使不更新，也不影响策略的执行。

**def init(self)**

初始化策略，与初始化按钮绑定，调用ctaEngine.initStrategy()方法实现策略初始化，详情可参看ctaEngine.py中的内容。

**def start(self)**

启动策略，与启动按钮绑定，调用ctaEngine.startStrategy()方法实现策略初始化，详情可参看ctaEngine.py中的内容。

**def stop(self)**

停止策略，与停止按钮绑定，调用ctaEngine.stopStrategy()方法实现策略初始化，详情可参看ctaEngine.py中的内容。


#### class CtaEngineManager(QtGui.QWidget)

CTA引擎管理组件，用于初始化界面，载入策略，更新界面窗口显示的日志等工作。

**def \__init__(self, ctaEngine, eventEngine, parent=None)**

构造函数，为了控制策略，本函数初始化了ctaEngine和eventEngine，随后调用self.initUI()初始化界面。

**def initUi(self)**
 
 初始化界面，设置按钮，日志显示模块，以及布局。
 
**def initStrategyManager(self)**
 
 初始化策略管理组件界面，本函数遍历ctaEngine中保存所有策略的strategyDict字典，初始化生成对应界面。
 
**def initAll(self)**
 
 初始化全部策略，通过遍历ctaEngine中保存所有策略的strategyDict字典，初始化所有字典。
 
 **def startAll(self)**
 
 启动全部策略，通过遍历ctaEngine中保存所有策略的strategyDict字典，启动所有字典。
 def stopAll(self)
  停止全部策略，通过遍历ctaEngine中保存所有策略的strategyDict字典，启动所有字典。

**def load(self)**

通过调用ctaEngine.loadSetting()加载策略，加载成功后输出日志。


**def updateCtaLog(self, event)**

更新CTA策略日志。接受来自事件引擎的相关推送，更新CTA窗口中的日志。参数event来自事件引擎。

**def registerEvent(self)**

注册CTA日志事件监听，将EVENT_CTA_LOG事件类型与updateCtaLog()方法绑定。




### datayesClient.py

一个简单的通联数据客户端，主要使用requests开发，比通联官网的python例子更为简洁。文件中只有一个类，DatayesClient。

#### class DatayesClient(object)

##### def \__init__(self)

构造函数，初始化了域名，api版本，授权码等变量，并通过loadStting()方法从datayes.json文件载入了设置。

##### def loadSetting(self)

载入配置。从ctaAlgo目录下的datayes.json文件中读取相关设置：域名，版本信息，授权码。随后函数设置了连接方式为keep_alive。

##### def downloadData(self, path, params)

下载数据，参数path为通联数据提供的api所在的目录，params为目标品种，函数的返回值就是所下载的数据。如果不成功，则返回None。




