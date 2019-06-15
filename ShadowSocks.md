# ShadowSocks说明
ShadowSocks是一款跨平台的网络代理工具，使得使用者能够安全，稳定，自由地访问互联网  

## 缺点
最近GFW对ShadowSocks的封锁较为严重，从年初的GFW2.0开始，GFW引入了机器学习，而SS流量即是最严重的受灾区。2019.5开始，华为事件爆发，举国愤怒，GFW更加大了网络审查力度，SS流量被封锁得越来越快，所以2019.5开始的几个月内，SS不是个很好的选择

## 购买流程
1. 日卡购买链接：[点击进入]()、月卡购买链接：[点击进入]()、季卡购买链接：[点击进入]()、年卡购买链接：[点击进入]()
2. 您购买后取得的信息示例：`MTI3LjAuMC4xOjIwMDE= ss://YWVzLTI1Ni1jZmI6UGJDeWdjJnFkKXlaQDEyNy4wLjAuMToyMDAx`
3. 此信息的格式为：`账单编号 SS链接`，例子中的`MTI3LjAuMC4xOjIwMDE=`为账单编号，而例子中的`ss://YWVzLTI1Ni1jZmI6UGJDeWdjJnFkKXlaQDEyNy4wLjAuMToyMDAx`为SS链接
4. 其中您需要重点关注的是SS链接，它指示了服务器的重要信息，仔细记下它即可

## 使用流程
您获得了SS链接之后就可以进行使用了，此教程分平台讲解

### Windows平台
1. 下载ShadowSocks Windows客户端。[点击下载](https://github.com/shadowsocks/shadowsocks-windows/releases/download/4.1.6/Shadowsocks-4.1.6.zip)  
2. 压缩包内只有一个程序，但它运行后会生成很多文件，您需要将它解压到一个文件夹内  
3. 无需以管理员权限运行，它可以运行在低权限模式下  
4. 打开界面如图所示：  
![1560589879179](https://github.com/fakaserver/README/blob/master/assets/1560589879179.png)  
5. 您无需输入什么，直接点击确定即可  
6. 此时在您的任务栏的托盘图标处能找到它，是一个白色的小飞机图标。  
7. （重要！）复制您的SS链接。  
8. 右击托盘图标（如果没有请点击右下角的小三角显示隐藏的图标），点击服务器-从剪贴板导入URL  
9. 导入成功后它会弹出窗口，点击确定即可  
10. （可选）右击小飞机图标-PAC-从GFWList更新本地PAC  
11. 右击小飞机图标-系统代理-PAC模式或全局代理  
> 注意：  
> PAC模式是一种绕过中国地址实现访问的方式，具体指的是未被墙的地址不使用代理，被墙的地址才使用代理  

### Android平台
1. 下载ShadowSocks Windows客户端。[点击下载](https://github.com/shadowsocks/shadowsocks-android/releases/download/v4.8.0/shadowsocks--universal-4.8.0.apk)  
2. （重要！）复制您的SS链接。  
2. 安装后有个默认的配置，不用管它，我们点击右上角的+号图标  
3. 点击从剪贴板导入
4. 导入之后即可点击您已导入的配置文件，之后点击下方中间的小飞机连接即可
5. 首次连接会提示是否允许创建VPN链接，点允许即可