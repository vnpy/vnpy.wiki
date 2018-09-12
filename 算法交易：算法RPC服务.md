**作者：nanoric**

## 算法RPC服务

如果你已经用其他语言写过策略，但是只是缺少一个执行框架，那么你可以考虑vnpy的RPC服务。

## 简介
通过vnpy的算法RPC服务，用户可以使用网络连接（socket）直接调用vnpy的算法交易功能。这样就可以使用其他语言，在其他平台或者机器
上（远程）使用vnpy的算法交易功能了。

> vnpy的算法RPC服务基于ZeroMQ，底层使用cpickle对数据进行封包。  
> 可以通过简单地修改代码使用其他封包方式。

本文介绍如何使用vnpy自带的rpc客户端对vnpy的算法交易模块进行rpc访问。

## 启动算法RPC服务
在服务端打开算法交易界面，点击“启动RPC服务”即可启动RPC服务。vnpy的RPC服务分两个端口通讯，分别为REP端口和PUB端口。其中REP端口负责RPC调用服务，例如执行某个算法；PUB端口负责消息广播，例如服务端产生的各种消息广播。

## 调用RPC服务
RPC服务产生的初衷是提供一个让各种语言都能简单地调用的接口。但是在本文中还是用pyhon做演示吧。

#### 编写RPC客户端类
首先我们要有一个客户端。在vnpy中就自带一个rpc客户端（rpclient)类，只需要继承它并实现callback接口即可。

callback函数会收到两个参数：

 * 第一个参数为topic，指定了产生消息的模块。由算法交易模块产生的消息topic参数都为'algoTrading'。
 * 第二个参数为data，指定了具体的内容，一般为Event实例（如果使用cpickle进行打包）。
 
下面是一个继承callback的代码示例：

```python
class MyRpcClient(RpcClient):
    def __init__(self, reqAddress, subAddress):
        super(MyRpcClient, self).__init__(reqAddress, subAddress)

    # 实现callback
    def callback(self, topic, data):
        if issubclass(data.__class__, Event):
            print('AlgoTrading event({}) : {}'.format(data.type_, data.dict_))
        else:
            print('unknown event from {} : {}'.format(topic, data))
```

#### 初始化rpc客户端
写好客户端类了，我们就要初始化客户端。很简单，提供地址、REP端口和PUB端口即可：

```python
reqAddress = 'tcp://localhost:8899'
subAddress = 'tcp://localhost:9988'

rpc = MyRpcClient(reqAddress, subAddress)
```

> 地址格式是<协议://IP地址:端口>。vnpy默认使用tcp协议。

#### rpc函数调用
如果我们想调用rpc函数，直接从rpc客户端调用该函数即可。算法交易模块一共提供了3个函数供调用，分别是addAlgo(setting), stopAlgo(id)和stopAll()。例如以下代码调用一个addAlgo函数，并在5s后停止它：

```python
setting = {
    'templateName': u'BestLimit 最优限价',
    'vtSymbol': 'rb1810.SHFE',
    'volume': 10,
    'direction': DIRECTION_LONG,
    'offset': OFFSET_OPEN
}
algoId = rpc.addAlgo(setting)
sleep(5)
rpc.stopAlgo(algoId)
```

## 总结
rpc服务方便了其他语言调用vnpy的功能，也让远程控制成为了可能。在python中只需要实现callback接口，便可以像在本地使用vnpy一样通过rpc调用完成所需操作。