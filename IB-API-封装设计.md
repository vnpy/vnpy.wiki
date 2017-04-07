# IB API 封装设计

**作者：吴咸樾**

关于为什么要封装API以及封装后API的工作流程在类CTP交易API的Python封装设计介绍中已经有阐述，这里就不再重复。

## Python API的结构设计
```cpp
class VnIbApi
{
private:
	IbWrapper *wrapper;
	EReaderOSSignal signal;
	EReader *reader;

	thread *worker;

public:
	EClientSocket *client;

	VnIbApi()
	{
		this->signal = EReaderOSSignal(2000);
		this->wrapper = new IbWrapper(this);
		this->client = new EClientSocket(this->wrapper, &this->signal);
	};

	~VnIbApi()
	{
		delete this->client;
		delete this->wrapper;
	};

	//-------------------------------------------------------------------------------------
	//负责调用checkMessages的线程工作函数
	//-------------------------------------------------------------------------------------
	void run();

	//-------------------------------------------------------------------------------------
	//回调函数
	//-------------------------------------------------------------------------------------
	virtual void tickPrice(TickerId tickerId, TickType field, double price, int canAutoExecute){};
	...
	//-------------------------------------------------------------------------------------
	//主动函数
	//-------------------------------------------------------------------------------------
	void reqMktData(TickerId id, const Contract& contract,
	const std::string& genericTicks, bool snapshot, const TagValueListSPtr& mktDataOptions);
	...
```
	
### 封装中的类和函数

* 封装后的Python API取名为VnIbApi，另外将原生API中的EWrapper类封装成IbWrapper，里面包含所有回调函数的封装；
* 由于原生API的EWrapper类中并没有给出回调函数的实现，所以所有的回调函数都需要用户实现，当前版本的vnpy只实现了部分功能；
* IB API封装后的主动和回调函数名称与原生函数名一致；

### VnIbApi的成员变量
* wrapper：IbWarpper对象，回调函数类；
* signal：EReaderOSSignal类对象，回调函数管理线程需要监听该信号量，当socket收到数据后该信号量会被触发；
* reader：EReader类对象，负责从底层的缓冲区读取数据并推送给用户；
* client：EClientSoket类对象，用于调用原生主动函数；
* worker：一个boost线程指针，用于实现任务线程的工作；

### 工作步骤
下面以请求市场行情数据为例，简单介绍Python API工作流程：
1. 用户在Python中调用reqMktData函数，传入参数为包含TickerId，合约对象等信息，该函数自动调用原生API的主动函数并进行参数传递；
2. 回调函数管理线程的socket收到数据后，信号被触发，调用reader的processMsgs函数，激发wrapper中对应的回调函数；
3. 封装后的回调函数被触发，它负责将原生回调函数中的数据做一层包装处理，然后再推送到Python环境中；
4. 具体对数据的操作需要用户在Python环境中实现；

## Python API的函数实现

下面仍然以行情获取为例，说明Python API的函数实现。

### 构造、析构函数

``` cpp


VnIbApi()
{
	this->signal = EReaderOSSignal(2000);
	this->wrapper = new IbWrapper(this);
	this->client = new EClientSocket(this->wrapper, &this->signal);
};

~VnIbApi()
{
	delete this->client;
	delete this->wrapper;
};

```
构造函数中会创建创建EWrapper对象wrapper，EReaderSignal对象signal，EClientSocket对象client，传入wrapper和client的对象指针作为构造参数。而在析构函数中会删除client和wrapper两个变量。

### TWS连接
```cpp
bool VnIbApi::eConnect(string host, int port, int clientId, bool extraAuth)
{
	bool r = this->client->eConnect(host.c_str(), port, clientId, extraAuth);

	if (r)
	{
		this->reader = new EReader(this->client, &this->signal);
		this->reader->start();

		function0<void> f = boost::bind(&VnIbApi::run, this);
		thread t(f);
		this->worker = &t;
	};

	return r;
};
```
当API客户端完成与TWS的连接后，将会创建EReader对象，以及一个任务处理函数run的工作线程，并将该线程的指针绑定到worker上。

### 任务处理函数

```cpp
void VnIbApi::run()
{
	while (this->client->isConnected())
	{
		this->reader->checkClient();
		signal.waitForSignal();
		this->reader->processMsgs();
	}
};
```
在任务处理函数run中，启动reader中的socket端口数据监听线程，然后调用signal的waitForSignal等待信号的触发，当socket收到数据后，信号被触发，调用reader的processMsgs函数，激发wrapper中对应的回调函数。processMsg负责从socket层的缓冲区读取数据，并调用EDecoder执行解码，然后根据解码的结果，再调用EWrapper的回调函数。

### 主动函数

```cpp
void VnIbApi::reqMktData(TickerId id, const Contract& contract, const std::string& genericTicks, bool snapshot, const TagValueListSPtr& mktDataOptions)
{
	this->client->reqMktData(id, contract, genericTicks, snapshot, mktDataOptions);
};
```
用户在Python环境中调用VnIbApi类的reqMkData函数，该函数会直接调用原生API的reqMktData函数，并传递参数给原始API函数。由于参数很好的兼容，不需要做格式转换。

### 回调函数

```cpp
void IbWrapper::tickPrice(TickerId tickerId, TickType field, double price, int canAutoExecute)
{
	PyLock lock;
	this->api->tickPrice(tickerId, field, price, canAutoExecute);
};
```
当IbWrapper的回调函数被触发时，它会把返回的参数推送到Python环境中，并调用Python环境中的回调函数。并在回调函数中加入GIL全局锁，防止Python崩溃。

## ibGateway.py介绍
这里简要介绍一下vnpy中的ibGateway.py文件。该文件主要分为三部分内容：
1. 一些VT类型和CTP类型的映射字典；
2. IbGateway类，该类继承VtGateway，主要将IB API做更上一层的封装，提供接口给vnpy主程序；
3. IbWrapper类，IB回调函数的具体实现；

下面以行情订阅为例简单介绍ibGateway.py的功能：

```cpp
class IbGateway(VtGateway):
    """IB接口"""
...
    def subscribe(self, subscribeReq):
        """订阅行情"""
        # 如果尚未连接行情，则将订阅请求缓存下来后直接返回
        if not self.connected:
            self.subscribeReqDict[subscribeReq.symbol] = subscribeReq
            return
        
        contract = Contract()
        contract.localSymbol = str(subscribeReq.symbol)
        contract.exchange = exchangeMap.get(subscribeReq.exchange, '')
        contract.secType = productClassMap.get(subscribeReq.productClass, '')
        contract.currency = currencyMap.get(subscribeReq.currency, '')
        contract.expiry = subscribeReq.expiry
        contract.strike = subscribeReq.strikePrice
        contract.right = optionTypeMap.get(subscribeReq.optionType, '')

        # 获取合约详细信息
        self.tickerId += 1
        self.api.reqContractDetails(self.tickerId, contract)        
        
        # 创建合约对象并保存到字典中
        ct = VtContractData()
        ct.gatewayName = self.gatewayName
        ct.symbol = str(subscribeReq.symbol)
        ct.exchange = subscribeReq.exchange
        ct.vtSymbol = '.'.join([ct.symbol, ct.exchange])
        ct.productClass = subscribeReq.productClass
        self.contractDict[ct.vtSymbol] = ct
        
        # 订阅行情
        self.tickerId += 1   
        self.api.reqMktData(self.tickerId, contract, '', False, TagValueList())
        
        # 创建Tick对象并保存到字典中
        tick = VtTickData()
        tick.symbol = subscribeReq.symbol
        tick.exchange = subscribeReq.exchange
        tick.vtSymbol = '.'.join([tick.symbol, tick.exchange])
        tick.gatewayName = self.gatewayName
        self.tickDict[self.tickerId] = tick   
        self.tickProductDict[self.tickerId] = subscribeReq.productClass
...

class IbWrapper(IbApi):
    """IB回调接口的实现"""
...
   def tickPrice(self, tickerId, field, price, canAutoExecute):
        """行情价格相关推送"""
        if field in tickFieldMap:
            # 对于股票、期货等行情，有新价格推送时仅更新tick缓存
            # 只有当发生成交后，tickString更新最新成交价时才推送新的tick
            # 即bid/ask的价格变动并不会触发新的tick推送
            tick = self.tickDict[tickerId]
            key = tickFieldMap[field]
            tick.__setattr__(key, price)
            
            # IB的外汇行情没有成交价和时间，通过本地计算生成，同时立即推送
            if self.tickProductDict[tickerId] == PRODUCT_FOREX:
                tick.lastPrice = (tick.bidPrice1 + tick.askPrice1) / 2
                dt = datetime.now()
                tick.time = dt.strftime('%H:%M:%S.%f')
                tick.date = dt.strftime('%Y%m%d')
            
                # 行情数据更新
                newtick = copy(tick)
                self.gateway.onTick(newtick)
        else:
            print field
            
    def contractDetails(self, reqId, contractDetails):
        """合约查询回报"""
        symbol = contractDetails.summary.localSymbol
        exchange = exchangeMapReverse.get(contractDetails.summary.exchange, EXCHANGE_UNKNOWN)
        vtSymbol = '.'.join([symbol, exchange])
        ct = self.contractDict.get(vtSymbol, None)
        
        if not ct:
            return
        
        ct.name = contractDetails.longName.decode('UTF-8')
        ct.priceTick = contractDetails.minTick        

        # 推送
        self.gateway.onContract(ct)
...
```
IbGateway类里定义了subscribe函数，用于合约行情的订阅。该函数需要传入参数subscribeReq字典，里面包含要订阅行情合约的所有信息。在subscribe中会实例化一个合约对象，并将合约参数传给该对象对应的字段。接着调用IB API 函数reqContractDetails函数，获取合约的详细信息，该主动函数会触发回调函数contractDetails，在回调函数中保存收到的合约信息，并以EVENT_CONTRACT类型推送到事件引擎中实现合约的更新。然后调用IB API函数reqMktData，该函数会触发回调函数tickPrice，在回调函数中会保存收到的价格信息，然后以EVENT_TICK推送给事件引擎。