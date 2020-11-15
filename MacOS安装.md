最新High Sierra系统，不运行ctp接口的版本

# 安装项目
## Homebrew
* 确保XCode已经安装，若没有安装，可以去App Store里搜索下载
* ```$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"``` 
* 运行```$ brew doctor```测试是否正确安装

## pyenv
鉴于项目处于2.7版本，鉴于很多项目已经3.x，所以可以通过安装pyenv来管理项目环境
```$ brew install pyenv```

关键命令：
* 安装版本：```$ pyenv install 2.7.13```
* 设置当前项目的环境为2.7.13版本：```$ pyenv local 2.7.13```
* 设置全局项目的环境为2.7.13版本：```$ pyenv global 2.7.13```

常见问题：

### 1. zlib 扩展包缺失
```
$ Build failed: "ERROR: The Python zlib extension was not compiled. Missing the zlib?"
```
可尝试使用临时CFLAGS环境变量引导查询zlib headers，如下：
```
$ CFLAGS="-I$(xcrun --show-sdk-path)/usr/include" pyenv install -v 2.7.13
```

详情可以移步项目：https://github.com/pyenv/pyenv

## 安装项目依赖
```
$ brew install mongodb
$ brew install git
$ brew install cartr/qt4/pyqt # 因为项目要求pyqt4，当前homebrew会安装pyqt5
$ brew install snappy
$ brew install cmake
$ brew install ta-lib
$ brew install postgresql 
```

## 安装Anaconda 4.0.0版本
```
$ pyenv install anaconda2-4.0.0
$ pyenv local anaconda2-4.0.0 #项目下运行
```

## 安装pip和项目依赖
```
$ pip install vnpy
$ pip install -r requirements.txt
```
## 运行项目
先把```examples/VnTrader/run_simple.py```文件下的```from vnpy.trader.gateway import ctpGateway```和```me.addGateway(ctpGateway)```注释，然后运行```python run_simple.py```


## 如果出现“zsh: command not found: brew”运行下列命令
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"

序列号选择中科大（1）Refer:https://blog.csdn.net/wangyun71/article/details/108560873
