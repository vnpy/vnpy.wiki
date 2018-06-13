**作者：雪山**

**目录**
- [安装Ubuntu](#安装Ubuntu)
- [更新软件源](#更新软件源)
- [安装Python](#安装Python)
- [安装依赖项](#安装依赖项)
- [安装和配置MongoDB](#安装和配置MongoDB)
- [准备编译工具](#准备编译工具)
- [安装vn.py](#安装vn.py)
- [运行VnTrader](#运行VnTrader)


## 安装Ubuntu

**全部安装流程：**

![安装流程](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/21flowinstall.png)

推荐的Ubuntu环境：

- 版本：Ubuntu 16.04 LTS
- 语言：简体中文
- 时区：Shanghai
- 硬件：64位，4G内存以上

> 引用官方安装教程：[点击查看](https://www.ubuntu.com/download/desktop/install-ubuntu-desktop)

## 更新软件源

**apt源**

操作步骤如下：

![apt源设置](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/21211flowaptupdatesource.png)

![设置](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/21212setting.png)

![软件和更新](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/21213softandupdate.png)

![其他站点](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/21214othersites.png)

![选择最佳服务器](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/21215bestserver.png)

进行上述操作之后，系统会花几分钟时间进行服务器速度的测试。测试完毕之后，点击『选择服务器』，后面根据提示输入密码和重新载入软件信息即可。

**pip源**

创建pip的配置文件，在终端中执行如下命令创建.pip文件夹

```bash
mkdir ~/.pip/
```

再执行如下命令创建pip.conf文件并编辑

```bash
vim ~/.pip/pip.conf
```

这时候会出现pip.conf的编辑窗口，按字母键a进入到编辑模式，这时候内容为空，并把如下内容输入到编辑框里面

```bash
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
```

![vim编辑pip.config](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/21221vimpipconfig.png)

编辑完后保存并退出vim： **ESC** -> **shift+;** -> **x** -> **Enter**

## 安装Python

下载Anaconda2并安装，在终端中顺序执行下面3行命令

```bash
wget https://repo.continuum.io/archive/Anaconda2-4.0.0-Linux-x86_64.sh
```

```bash
chmod +x Anaconda2-4.0.0-Linux-x86_64.sh
```

```bash
./Anaconda2-4.0.0-Linux-x86_64.sh
```

然后开始进行安装：

![Anaconda 安装中](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/2131anacondainstall.png)

后面根据提示按回车或者输入yes即可，要注意一下在提示是否要在.bashrc文件中更新PATH变量时，一定要输入Yes：

![输入yes](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/2132recommandyes.png)

安装完毕之后执行如下命令让bash的配置文件即时生效

```bash
source ~/.bashrc
```

执行完之后执行python命令进行验证，如果安装成功会出现 Anaconda 4.0.0 的字样：

![Python环境安装成功](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/2133verifyifsuccess.png)

由于vnpy最近对python3的兼容，需要安装future模块，[ImportError: No module named 'Queue'](https://github.com/vnpy/vnpy/issues/639)
```bash
pip install future
```

## 安装依赖项

执行如下两行命令分别安装应用软件和pip的库

```bash
sudo apt-get install mongodb
sudo apt-get install libboost-all-dev
sudo apt-get install cmake
sudo apt-get install git 
sudo apt-get install libsnappy-dev
sudo apt-get install python-snappy
```
最后两个包的原因请看 https://github.com/vnpy/vnpy/issues/639
如果安装的时候报找不到mongodb，就更新一下apt的源文件信息
sudo apt-get update

## 安装和配置MongoDB

安装MongoDB

```bash
sudo apt-get install mongodb
```

经过测试发现在ubuntu16.04 LTS下安装MongoDB后默认就安装为了自启动的系统服务。

如果大家想查看MongoDB的数据文件和日志文件的具体位置，可以用如下命令进行查看：

```bash
head /etc/mongodb.conf
```

会显示如下内容：

```mongodb.conf
# mongodb.conf

# Where to store the data.
dbpath=/var/lib/mongodb

#where to log
logpath=/var/log/mongodb/mongodb.log
```

dbpath 是数据文件存储路径，logpath 是日志文件存储路径。

MongoDB客户端方面推荐使用Robomongo，下载[官方压缩包](https://robomongo.org/)，解压后进入到bin目录，双击robomongo即可。

## 准备编译工具

```bash
    apt-get install build-essential
    apt-get install python-dev
```


## 安装vn.py

下载vn.py的最新发行版：[Releases](https://github.com/vnpy/vnpy/releases)

解压zip后，打开terminal，运行install.sh脚本来安装vn.py：

```bash
bash install.sh
```

* 该脚本会自动安装vn.py的相关依赖库。注意这里有quantopian的package（通过aws）无法下载，请哪位找一个mirror，或者安装人员需要某些特殊服务的帮助(最新版本quantopian也可以自动安装了)

* 可能会碰到的编译问题[EClient.h:350 class auto_ptr](https://github.com/vnpy/vnpy/issues/765)
* 使用虚拟机或者云服务器的开发者请注意，编译过程需要4GB或以上内存，否则可能造成中途退出。

## 云主机上安装时的注意事项
（以天翼云实际情况为例）：
如果是在云主机上安装，由于云主机的镜像一般没有图像界面支持，需要自己安装，因此可能会需要多下面一些步骤：

### 安装PyQt4
http://www.riverbankcomputing.com/software/pyqt/.
http://www.riverbankcomputing.com/software/sip/.
从上面的连接下载：

sip-4.19.tar.gz （PyQt依赖sip）

PyQt4_gpl_x11-4.12.tar.gz

```bash
sudo apt-get install qt4-dev-tools
sudo apt-get install libqwt5-qt4 libqwt5-qt4-dev
sudo tar zxvf sip-4.19.8.tar.gz
sudo cd sip-4.19.8
sudo python configure.py
sudo make install

sudo cd ~
sudo tar xzvf PyQt4_gpl_x11-4.12.tar.gz
sudo cd PyQt4_gpl_x11-4.12
sudo python configure-ng.py
sudo make
sudo make install
```

一般在前面的环节中quantopian的库已经安装好了，如果缺少，可以用下列命令安装
```bash
conda install -c quantopian ta-lib=0.4.9
```
### 安装图形界面和远程桌面连接
```bash
sudo apt-get install xrdp
sudo apt-get install vnc4server
sudo apt-get install xubuntu-desktop
sudo echo "xfce4-session" >~/.xsession
sudo vi /etc/xrdp/startwm.sh
#在. /etc/X11/Xsesion这一行前面加上一行，内容是：xfce4-session
sudo service xrdp restart
```
然后本地windows界面，通过远程桌面连接到云主机
```bash
cd ~/vnpy-1.8/examples/VnTrader
vi CTP_connect.json  #修改用户名密码，如果需要，修改主机IP地址
python run.py
```
如果报错xtpGateway找不到，可以先编辑run.py把第57、58行，相关语句先注释掉。

## 运行VnTrader

完成以上安装步骤后，可以尝试运行VnTrader来检查是否成功安装了所有的环境，进入vnpy/examples/VnTrader，运行：

```python
python run.py
```

出现下图所显示的界面，则说明安装成功：

![成功运行](http://cdn.sinacloud.net/vnpydoc/ubuntuinstall/41successnoctp.png)

## 中文字体安装（如果使用的是英文版ubuntu Linux）
如果系统中没有安装中文字体，图形界面中的中文就会显示为方块。解决方案：

```bash
sudo apt install fonts-wqy-zenhei
```
