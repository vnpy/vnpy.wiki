**作者：William**

**目录**

- [安装Anaconda](#安装Anaconda)
- [安装vcredist](#安装vcredist)
- [安装MongoDB](#安装MongoDB)
- [安装vn.py](#安装vn.py)

## 安装Anaconda

Anaconda是一套针对科学计算打包的Python发行版，其中包含了一系列量化交易领域的常用包，如Numpy、Pandas、IPython、Jupyter Notebook、Spyder等，也是vn.py项目在开发时所使用的Python发行版。

请注意，项目的运行环境必须为Python 2.7 32位版本（Python 3版本或者64位版本均无法使用），推荐的Anaconda版本为4.0.0，下载地址：[Anaconda2-4.0.0-Windows-x86](https://repo.continuum.io/archive/.winzip/Anaconda2-4.0.0-Windows-x86.zip)。

安装Anaconda时，除了选择自定义安装目录外，不建议进行任何其他的特别设置。若在安装过程中出现一些异常情况（如提示Menu创建失败、某个py文件最后无法写入等），请安装vcredist 2008和2010版本后再次尝试（32位和64位版本一起安装）。


## 安装vcredist

Visual C++ Redistributable Packages for VS2013，简称vcredist，是使用VS2013开发的C++程序运行时所需的基础库环境。

vn.py项目的底层API接口封装开发时使用的编译环境为VS2013，因此需要安装vcredist 2013 x86版本，下载地址：[Visual C++ Redistributable Packages for VS2013](https://www.microsoft.com/zh-cn/download/details.aspx?id=40784)。

下载时请选择**vcredist_x86.exe**，并按照默认安装即可。


## 安装MongoDB

MongoDB是一套基于分布式文件储存的NoSQL数据库系统，在Python中使用十分方便，也是vn.py项目所使用的主要数据库，下载的地址：[MongoDB](https://www.mongodb.com/download-center#community)。

下载时请选择**Windows Server 2008 R2 64-bit and later, with SSL support x64**，**注意，必须是3.4版本，3.6版本安装时会卡死**，安装时同样除了选择自定义安装目录外，不要修改任何其他的配置。MongoDB默认安装路径为C:\Program Files\MongoDB\Server\3.4\，以下操作基于该默认路径。

创建保存数据用的数据库目录：

1. 在C:\创建data目录
2. 在C:\data\目录下创建db和log目录

然后在C:\Program Files\MongoDB\Server\3.4\目录下创建数据库配置文件mongod.cfg，并输入以下内容后保存：

    systemLog:
        destination: file
        path: c:\data\log\mongod.log
    storage:
        dbPath: c:\data\db

最后我们需要将MongoDB启动注册为Windows服务。打开cmd（命令提示符），请在cmd图标上点击鼠标右键，选择以管理员身份运行（尤其是Windows 10！）。

在cmd中运行以下内容，安装Windows服务：

    "C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe" --config "C:\Program Files\MongoDB\Server\3.4\mongod.cfg" --install

然后启动服务：

    net start MongoDB

如果看到“MongoDB服务已经启动成功”，则说明已经成功安装。

## windows 2012 的安装步骤
 创建目录同上面的1.2 步骤

3.    注册为windows服务

打开win + r，打开cmd命令，输入以下内容
mongod -install -serviceName MongoDB -serviceDisplayName MongoDB -logpath C:\MongoDB\data\log\mongod.log -dbpath C:\MongoDB\data\db -directoryperdb

这里的目录要与数据库配置文件mongod.cfg内的信息保持一致。（cd进入.\MongoDB\Server\3.4\bin目录运行命令或者是在bin目录下shift右键管理员模式运行的cmd，不在bin目录下会报错。）

这样win+R， 输入services.msc中就可以看到MongoDB服务了，可以在这里打开或停止服务。 也可以选择cmd命令行使用net start MongoDB和net stop MongoDB。
 
**重点**：如果注册服务时有任何路径上的错误，就会报错，出现“服务没有响应控制功能”错误



## 安装vn.py

首先更新pip的安装源, 改为清华源. 方法参考: https://www.jianshu.com/p/d31f4d293791

从[Github上的Release页面](https://github.com/vnpy/vnpy/releases)下载最新的发行版，解压后双击install.bat自动执行安装。安装过程中会询问是否要通过conda安装talib，请输入y并回车即可。若出现http访问失败等报错，可能是因为境外网络访问的原因，建议翻墙后重试。

![image](http://note.youdao.com/yws/api/personal/file/WEB74fae154ea460c1115c268ae94c0874c?method=download&shareKey=fd07ed02cf216bae1981f997eec02320)

安装好后，进入之前解压文件夹下的examples/VnTrader，双击VnTrader.bat，即可启动如上图中显示的VnTrader交易系统。

如果在安装过程中，明明已经安装了pyqt，但是还是出现"ImportError: No module named PyQt"模块不存在之类的错误，可能的一个解决方案是：*打开anaconda命令行窗口（windows启动栏--所有程序--anaconda2--anaconda2 prompt），在这个anaconda命令行环境下，重新运行vnpy的安装程序。安装好之后，在这个环境下启动示例程序。
另外，安装好wingide环境之后，如果直接双击图标，和在anaconda中起到wingide，path变量是不一样的。



## 阿里云服务器win2012安装vnpy

   1. 下载vnpy发行版，同上。
   2. 解压，vnpy-1.7.2文件夹放置在根目录下；
   3. 打开anaconda prompt，进入vnpy目录， 运行install.bat
   4. 完毕，进入C:\vnpy-1.7.2\examples\VnTrader目录，python run.py,按照报错提示安装缺少的模块，（pip install future;pip install snappy;等等）；
   5. python run.py, 成功看到界面。
   
