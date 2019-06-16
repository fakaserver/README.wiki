# V2Ray说明
V2Ray是新兴的一款代理工具，特点是速度快，伪装性能好，可自定义性强。伪装类型极多，您也可以自由选择伪装

## 缺点
因为V2Ray多是UDP传输，所以ISP封锁有时会很严重，这并非被墙，只是需要换个时间再试，通常五分钟之后即可。

## 购买流程
1. 从官网购买
2. 购买后您获得的信息应该是以下格式的
3. `Vmess://链接 服务器信息`例如：
```
VMESS://JTdCJTIydiUyMiUzQSUyMCUyMjIlMjIlMkMlMjAlMjJwcyUyMiUzQSUyMCUyMiUyMiUyQyUyMCUyMmFkZCUyMiUzQSUyMCUyMjEyNy4wLjAuMSUyMiUyQyUyMCUyMnBvcnQlMjIlM0ElMjAyMDAwJTJDJTIwJTIyYWlkJTIyJTNBJTIwMTYlMkMlMjAlMjJ0eXBlJTIyJTNBJTIwJTIyd2VjaGF0LXZpZGVvJTIyJTJDJTIwJTIybmV0JTIyJTNBJTIwJTIycXVpYyUyMiUyQyUyMCUyMnBhdGglMjIlM0ElMjAlMjJqaEdEQzhpTyUyMiUyQyUyMCUyMmhvc3QlMjIlM0ElMjAlMjJhZXMtMTI4LWdjbSUyMiUyQyUyMCUyMmlkJTIyJTNBJTIwJTIyYzc5YWJjNjYtOGE2MC0xMWU5LTljOGUtMDAxOTBlYTc4YWNiJTIyJTJDJTIwJTIydGxzJTIyJTNBJTIwJTIybm9uZSUyMiU3RA==
IP:127.0.0.1|PORT:2000|GUID:c79abc66-8a60-11e9-9c8e-00190ea78acb|AID:16|NET:QUIC|TYPE:wechat-video|PWDTYPE:aes-128-gcm|PWD:jhGDC8iO|TLS:NONE
```
4. 其中，服务器信息和VMESS链接都是您需要仔细记下的信息

## 使用方法

### Windows
1. 从Github下载[V2RayW](https://github.com/Cenmrev/V2RayW/releases/download/v1.0.0-beta2/V2RayW.zip)，下载完成之后解压到一个文件夹中，它有许多文件
2. 双击打开它会自动下载V2Ray核心，等待一会它提示下载完成后，查看任务栏
3. 任务栏中出现了一个绿色的W的图标，右击它点击配置
4. 将您得到的服务器信息填入，因为V2RayW不支持直接导入VMESS链接，所以需要辛苦一下
5. （重要）点击左侧的VMess服务器下面的增加按钮
6. 填写右侧信息
7. 地址为购买所得信息的IP，冒号后填入PORT后的内容
8. 用户ID填入GUID后的内容，额外ID填入AID后的内容
9. 等级不用填，默认为0
10. 加密方式默认AUTO不用修改
11. 标签随意
12. 网络类型选择NET后的内容
13. （看情况）如果信息中有TYPE，那么要点击传输设置，（此处以QUIC为例），点击QUIC选项卡
14. （看情况）加密方式选择PWDTYPE后的内容，密钥填入PWD后的内容
15. （看情况）数据头部类型填入TYPE后的内容
16. 点击保存，保存
17. 右击V2RayW的托盘图标，选择加载V2Ray
18. 右击V2RayW的托盘图标，选择服务器-您刚刚添加的服务器
19. 至此配置完成，您已经可以畅游网络了

### Android
1. 下载[BifrostV]()
2. 复制您的VMESS链接
2. 点击右上角的加号，点击导入-从剪贴板导入
3. 选中您导入的配置，点击右下角的启动按钮即可
4. 首次启动会询问您是否创建VPN链接，点击允许即可

### 其他平台
待续