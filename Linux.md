# Linux
## ubuntu16.04安装Anaconda
* sept1：安装较为简单，这里参考官方文档：https://docs.continuum.io/anaconda/install/linux.html
在文件目录下执行：
> bash Anaconda3-4.2.0-Linux-x86_64.sh
###### 根据提示输入回车
###### 这里需要查看注册信息，回车浏览完信息即可
###### 阅读完注册信息后，这里输入‘yes’
###### 回车即可进行安装
###### 这里输入‘yes’选择加入环境变量
* sept2：检查是否安装成功
###### 上面安装过程执行完成后关闭终端，重新打开一个，在终端输入‘python’。如果出现python版本信息，但是后面带anaconda的标识，安装成功，退出python环境：
> exit（）
###### 输入
> conda list
###### 会显示一大堆可用的packages，说明我们的安装是没问题的
## ubuntu16.04安装visual-studio-code
* 先安装一般的umake
> sudo add-apt-repository ppa:ubuntu-desktop/ubuntu-make
> sudo apt-get update
> sudo apt-get install ubuntu-make
##### 但是执行
> umake web visual-studio-code
就会报错
###### usage：umake web[-h]{firefox-dev,phantomjs}...umake web:error:argument framework:invalid choice:'visual-studio-code'(choose from 'firefox-dev','phantomjs')
这是因为visual-studio-code不在web选项里。应该在ide中。故正确应该如下
> sudo umake ide visual-studio-code
###### 国内有时候网比较差可能会出现连接不上的情况，可以多试几次也可以挂VPN下。

## linux下安装qt
[安装教程](https://www.cnblogs.com/findumars/p/6283448.html)
###### 本机安装的是方法3
> 1. sudo apt-get install build-essential。
> 2. sudo apt-get install qt4-dev-tools qt4-doc qt4-qtconfig qt4-demos qt4-designer qtcreator  
###### 这样安装能一次性完成，但不是最新版本。



### 一些常用操作命令
* cd：切换目录
###### “cd ~”可以回到个人的主文件夹
* pwd：显示当前目录
* mkdir: 新建一个新的目录
###### mkdir -p test1/test2/test3可以创建多层目录
* rmdir:删除一个新的目录
### 文件与目录管理
* ls：查看文件与目录


