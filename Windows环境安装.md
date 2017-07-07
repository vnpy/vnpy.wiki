**作者：William**

# Anaconda安装
Anaconda自带Python环境，用户无需单独安装。
Anaconda包含了pip,ipython,spyder,jupyter等 vnpy所需的第三方库。[下载地址](https://www.continuum.io/downloads#windows) 注意这里必须下载==32位==版本的安装包,默认安装即可。

安装完成后在命令行下运行:
```python
python -V
```
![image](http://note.youdao.com/yws/api/personal/file/WEBd53ed046dcbe06f0d7dba402403ebbc3?method=download&amp;shareKey=766a27e8ce1c0eff74d227b6673e24be)

如上图所示，系统会显示所安装的Python版本号。

执行以下命令：

```python
pip list
```

![image](http://note.youdao.com/yws/api/personal/file/WEBf0aafbbfa847fdc4d083b01a0089e151?method=download&shareKey=561a1520150af2c3ae0dca07bf6fffa0)

可以看到已经安装成功的第三方库。
#### TA-Lib包
在命令行中运行:

```python
pip show TA-Lib
```
如果结果显示:

```python
Name: TA-Lib
Version: 0.4.10
Summary: Python wrapper for TA-Lib
Home-page: http://github.com/mrjbq7/ta-lib
Author: John Benediktsson
Author-email: mrjbq7@gmail.com
License: UNKNOWN
Location: c:\programdata\anaconda2\lib\site-packages
Requires:
```
说明已经安装。如果没有上述提示，则需要手工安装,[下载](http://www.lfd.uci.edu/~gohlke/pythonlibs/#ta-lib)TA_Lib-0.4.10-cp27-cp27m-win32.whl 注意是32位的版本。

然后在命令行下执行：
```python
pip install TA_Lib-0.4.10-cp27-cp27m-win32.whl
```

# MongoDB安装与配置
### MongoDB安装
MongoDB是著名的NoSQL数据库，vnpy的主要数据操作依赖MongoDB。[下载地址](https://www.mongodb.com/download-center#production),按照默认安装。
### MongoDB配置
MongoDB默认安装路径为: 
```python
c:\Program files\MongoDB\Server\3.4\

```
* 在该路径下新建Data文件夹
* 在Data文件下新建db和log文件夹
* 在log文件下新建mongodb.log

### 启动MongoDB
进入MonogDB bin路径，本文档使用默认安装路径

```python
c:\Program files\MongoDB\Server\3.4\bin

```
运行以下命令:
进入MonogDB bin路径，本文档使用默认安装路径,用户可根据实际安装自行替换:

```python
mongod -dbpath "c:\Program files\MongoDB\Server\3.4\Data\db"

```
如看到提示：

```python
...|NETWORK [thread1] waiting for connections on port 27017

```
则表示MongoDB运行正常。

### 注册MongoDB为window服务
为方便以后使用，我们需要将MongoDB启动注册为windows服务。以==管理员==身份运行命令行:

```python
mongod -dbpath "c:\Program files\MongoDB\Server\3.4\Data\db" -logpath "c:\Program files\MongoDB\Server\3.4\Data\log\MongoDB.log" -install -serviceName "MongoDB"

```
然后运行:
```python
net start MongoDB
```
启动MongoDB服务。

如要关闭服务，可以运行:
```python
net stop MongoDB
```

# vcredist安装

Visual C++ Redistributable Packages for VS2013

[下载地址](https://www.microsoft.com/zh-cn/download/confirmation.aspx?id=40784),选择x86和x64版本，并按照默认安装。


# pip安装

### pymongo安装
安装完MongoDB后，还需要安装python的mongodb包。在命令行中执行以下命令:

```python
pip install pymongo

```
### msgpack-python 安装
vnpy可以以服务运行，还需要安装msgpack包,在命令行下执行

```python
pip install msgpack-python

```


# PyQt4安装
以==管理员身份==在命令行中运行: 
```python
conda install pyqt=4
```
安装QDarkStyleSheet（非常漂亮的PyQt黑色主题）
在命令行中运行: 
```python
pip install qdarkstyle
```

# 运行vnpy


从[github上](https://github.com/vnpy/vnpy)获取vnpy选择Download ZIP下载项目代码，并解压到C:\vnpy。进入到源码目录vn.trader下执行，

### 普通模式
```python
python vtMain.py
```
如下图所示，交易客户端运行

![image](http://note.youdao.com/yws/api/personal/file/WEB74fae154ea460c1115c268ae94c0874c?method=download&shareKey=fd07ed02cf216bae1981f997eec02320)

### rpc模式

```python
python vtServer.py
```