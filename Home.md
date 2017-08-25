最近在更新文档，该目录暂时有些不适用，请直接使用右侧的目录。


---

* [安装配置](https://github.com/vnpy/vnpy/wiki/Windows%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85)
    * [Windows](https://github.com/vnpy/vnpy/wiki/Windows%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85)
        * [Python环境：Anaconda安装](https://github.com/vnpy/vnpy/wiki/Windows%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#Anaconda安装)
        * [VS2013运行时：vcredist x86](https://github.com/vnpy/vnpy/wiki/Windows%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#vcredist安装)
        * [数据库：MongoDB、RoboMongo](https://github.com/vnpy/vnpy/wiki/Windows%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#MongoDB安装与配置)
        * [Python库：pip安装](https://github.com/vnpy/vnpy/wiki/Windows%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#pymongo安装)
        * [成功运行](https://github.com/vnpy/vnpy/wiki/Windows%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#运行vnpy)

    * [Ubuntu](https://github.com/vnpy/vnpy/wiki/Ubuntu%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#2-%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85)
        * [环境安装](https://github.com/vnpy/vnpy/wiki/Ubuntu%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#2-%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85)
        * [API编译](https://github.com/vnpy/vnpy/wiki/Ubuntu%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#3-api%E7%BC%96%E8%AF%91)
        * [成功运行](https://github.com/vnpy/vnpy/wiki/Ubuntu%E7%8E%AF%E5%A2%83%E5%AE%89%E8%A3%85#4-%E6%88%90%E5%8A%9F%E8%BF%90%E8%A1%8C)

---

* [基本使用](https://github.com/vnpy/vnpy/wiki/%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8)

    * [配置接口的账号、密码、服务器地址等，并测试连接](https://github.com/vnpy/vnpy/wiki/%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8#1.登记账号)
    * [日志信息、合约列表查询、行情订阅](https://github.com/vnpy/vnpy/wiki/%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8)
    * [手动下单、撤单，成交和委托的数据监控](https://github.com/vnpy/vnpy/wiki/%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8)
    * [错误、持仓、资金的数据监控](https://github.com/vnpy/vnpy/wiki/%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8)
    * [其他贴士：窗口拖动、还原，一键测试功能](https://github.com/vnpy/vnpy/wiki/%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8)

---

* [CTA策略](https://github.com/vnpy/vnpy/wiki/CTA%E6%A8%A1%E5%9D%97%E6%96%87%E4%BB%B6%E4%BB%8B%E7%BB%8D)

    * [模块文件介绍](https://github.com/vnpy/vnpy/wiki/CTA%E6%A8%A1%E5%9D%97%E6%96%87%E4%BB%B6%E4%BB%8B%E7%BB%8D)
        * [每个文件的功能说明](https://github.com/vnpy/vnpy/wiki/CTA%E6%A8%A1%E5%9D%97%E6%96%87%E4%BB%B6%E4%BB%8B%E7%BB%8D#各文件功能说明)
        * [文件内模块的关系图](https://github.com/vnpy/vnpy/wiki/CTA%E6%A8%A1%E5%9D%97%E6%96%87%E4%BB%B6%E4%BB%8B%E7%BB%8D)

    * [策略回测](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B)
        * [回测引擎API的使用](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B#回测引擎API的使用)
        * [读懂回测报告](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B#读懂回测报告)
        * [参数优化(普通模式)](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B#参数优化(普通模式))
        * [多进程优化](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%9B%9E%E6%B5%8B#多进程优化)

    * [策略实盘](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%AE%9E%E7%9B%98)
        * [载入策略到CTA引擎](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%AE%9E%E7%9B%98#载入策略到CTA引擎)
        * [编写策略实例的json配置文件](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%AE%9E%E7%9B%98#编写策略实例的json配置文件)
        * [使用CTA监控组件来管理策略的生命周期](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%AE%9E%E7%9B%98#使用CTA监控组件来管理策略的生命周期)
        * [策略实盘过程中的运维细节](https://github.com/vnpy/vnpy/wiki/%E7%AD%96%E7%95%A5%E5%AE%9E%E7%9B%98#策略实盘过程中的运维细节)

    * [策略开发](https://github.com/vnpy/vnpy/wiki/CTA%E7%AD%96%E7%95%A5%E4%B9%8B%E7%AD%96%E7%95%A5%E5%BC%80%E5%8F%91)
        * [策略模板CtaTemplate介绍](https://github.com/vnpy/vnpy/wiki/CTA%E7%AD%96%E7%95%A5%E4%B9%8B%E7%AD%96%E7%95%A5%E5%BC%80%E5%8F%91#一、策略模板CtaTemplate介绍)
        * [委托类型](https://github.com/vnpy/vnpy/wiki/CTA%E7%AD%96%E7%95%A5%E4%B9%8B%E7%AD%96%E7%95%A5%E5%BC%80%E5%8F%91#二、委托类型)
        * [时间序列数据结构](https://github.com/vnpy/vnpy/wiki/CTA%E7%AD%96%E7%95%A5%E4%B9%8B%E7%AD%96%E7%95%A5%E5%BC%80%E5%8F%91#三、时间序列数据结构)
        * [使用talib中的技术指标](https://github.com/vnpy/vnpy/wiki/CTA%E7%AD%96%E7%95%A5%E4%B9%8B%E7%AD%96%E7%95%A5%E5%BC%80%E5%8F%91#四、使用talib中的技术指标)

---

* 事前风控
    * 使用风控模块RiskManager
    * 风控规则配置
    * 添加自定义规则

---

* [行情解决方案](https://github.com/vnpy/vnpy/wiki/%E8%A1%8C%E6%83%85%E8%A7%A3%E5%86%B3%E6%96%B9%E6%A1%88)
    * [使用行情记录模块DataRecorder](#使用行情记录模块DataRecorder)
    * [配置行情记录的规则](#配置行情记录的规则)
    * [历史数据下载功能ctaHistory.py](#历史数据下载功能ctaHistoryData)

---

* [事件引擎](https://github.com/vnpy/vnpy/wiki/%E4%BA%8B%E4%BB%B6%E5%BC%95%E6%93%8E)
    * [事件引擎的结构](https://github.com/vnpy/vnpy/wiki/%E4%BA%8B%E4%BB%B6%E5%BC%95%E6%93%8E#事件引擎的结构)
    * [事件引擎的启动和停止](https://github.com/vnpy/vnpy/wiki/%E4%BA%8B%E4%BB%B6%E5%BC%95%E6%93%8E#事件引擎的启动和停止)
    * [事件引擎的工作流程](https://github.com/vnpy/vnpy/wiki/%E4%BA%8B%E4%BB%B6%E5%BC%95%E6%93%8E#事件引擎的工作流程)
    * [事件处理函数](https://github.com/vnpy/vnpy/wiki/%E4%BA%8B%E4%BB%B6%E5%BC%95%E6%93%8E#事件处理函数和事件)
    * [定时器事件](https://github.com/vnpy/vnpy/wiki/%E4%BA%8B%E4%BB%B6%E5%BC%95%E6%93%8E#定时器事件)
    * [使用中需要注意的细节](https://github.com/vnpy/vnpy/wiki/%E4%BA%8B%E4%BB%B6%E5%BC%95%E6%93%8E#使用中需要注意的细节)

---

* 应用开发
    * 应用模块的设计思路
        * 监听事件(事件引擎)
        * 调用功能(主引擎)
    * 使用合理的数据结构来解决问题
        * 列表list、字典dict、集合set
        * 特殊结构collections
        * 矩阵numpy、时间序列pandas
    * 设计应用的算法逻辑
    * [开发应用的GUI界面](https://github.com/vnpy/vnpy/wiki/%E5%BC%80%E5%8F%91%E5%BA%94%E7%94%A8%E7%9A%84GUI%E7%95%8C%E9%9D%A2)
        * [使用表格TableWidget](https://github.com/vnpy/vnpy/wiki/%E5%BC%80%E5%8F%91%E5%BA%94%E7%94%A8%E7%9A%84GUI%E7%95%8C%E9%9D%A2#使用表格TableWidget)
        * [调整显示方式GroupBox、TabWidget](https://github.com/vnpy/vnpy/wiki/%E5%BC%80%E5%8F%91%E5%BA%94%E7%94%A8%E7%9A%84GUI%E7%95%8C%E9%9D%A2#调整显示方式GroupBox、TabWidget)
        * [数据选择工具ComboBox，SpinBox](https://github.com/vnpy/vnpy/wiki/%E5%BC%80%E5%8F%91%E5%BA%94%E7%94%A8%E7%9A%84GUI%E7%95%8C%E9%9D%A2#数据选择工具ComboBox，SpinBox)
        * [使用按钮调用功能](https://github.com/vnpy/vnpy/wiki/%E5%BC%80%E5%8F%91%E5%BA%94%E7%94%A8%E7%9A%84GUI%E7%95%8C%E9%9D%A2#使用按钮调用功能)
    * 将模块加载到vn.trader中

---

* [RPC](https://github.com/vnpy/vnpy/wiki/RPC)
    * [什么时候应该使用vn.rpc模块](https://github.com/vnpy/vnpy/wiki/RPC#什么时候应该使用vn.rpc模块)
    * [vn.rpc模块的工作原理](https://github.com/vnpy/vnpy/wiki/RPC#工作原理)
    * [服务器端RpcServer和客户端RpcClient的介绍](https://github.com/vnpy/vnpy/wiki/RPC#服务端RpcServer)
    * [服务器端的开发](https://github.com/vnpy/vnpy/wiki/RPC#服务端的开发)
    * [客户端的开发](https://github.com/vnpy/vnpy/wiki/RPC#客户端的开发)
    * [使用中需要注意的细节：线程安全、心跳](https://github.com/vnpy/vnpy/wiki/RPC#用中需要注意的细节)

---

* 接口封装
    * 各种API的介绍和对比
    * API类模块的编译和使用(vn.ctp、vn.lts等)
    * 类CTP交易API
        * 工作原理
        * 封装设计
    * [Interactive Brokers(IB)的API](https://github.com/vnpy/vnpy/wiki/Interactive-Brokers-(IB)-API-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86)
        * [工作原理](https://github.com/vnpy/vnpy/wiki/Interactive-Brokers-(IB)-API-%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86#API的工作原理)
        * [封装设计](https://github.com/vnpy/vnpy/wiki/IB-API-%E5%B0%81%E8%A3%85%E8%AE%BE%E8%AE%A1#封装设计)
    * 其他API
        * oanda
        * wind
        * shzd
        * okcoin