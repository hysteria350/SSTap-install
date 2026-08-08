# Windows 平台上 SSTap 安装与使用教程

## **简介**

SSTap 全称 SOCKSTap，是一款利用虚拟网卡技术在网络层实现的代理工具。SSTap 能在网络层拦截所有连接并转发给 HTTP、SOCKS4/5、SHADOWSOCKS(R) 代理，而无需对被代理的应用程序做任何修改或设置。它能同时转发 TCP、UDP 数据包，非常适合于游戏玩家使用。 这是一个免费的工具，仅有应用内常驻非弹出式广告，并不会影响使用体验。（也有第三方去广告版本） 作者声称硬盘损坏，数据丢失，现已停止开发。所以后续不会再有更新了，未来也许会不可用。

## **下载安装**

各历史版本收藏：https://github.com/solikethis/SSTap-backup

若您不清楚如何在 Github 下载软件，可参考下图：

*   **下载单个文件：** 点击想要下载的版本 → 点击右侧的 **Download**

![下载单个版本.jpg](https://i.loli.net/2019/11/21/A2dqpfG9US8Bikl.jpg)

*   **下载所有文件：** 点击绿色的 **Clone or Download** → 选择 **Download ZIP** 即可打包下载所有文件。

![下载全部.jpg](https://i.loli.net/2019/11/21/IaxDXf73VihpvAF.jpg)

**软件官网：** [https://www.sockscap64.com/](https://www.sockscap64.com/)

第一次安装的话会弹出提示安装一个虚拟网卡驱动，这是因为 SSTap 需要使用 OpenVPN 的 TAP 设备驱动来创建虚拟网卡以实现类似 VPN 的效果。点击"安装"即可。

![SSTAP安装虚拟网卡.jpg](https://i.loli.net/2019/11/19/DQW4F9cxRVCYeKa.jpg)

仅推荐 **1.0.9.7 版本** 及 **KYO 去广告版本**，不推荐最新的版本（1.1.0.1），因为限制了网页/浏览器加速功能。

如果使用的是免安装版本，运行时提示没有 TAP 适配器或无法运行，可以直接安装 [Tap-Windows](https://build.openvpn.net/downloads/releases/latest/tap-windows-latest-stable.exe) 适配器。 或者通过安装 [OpenVPN](https://openvpn.net/community-downloads/) 的方式获得该适配器。 也可以直接使用安装版 SSTap。

SSTap 本身使用了版本较旧的 .NET Framework 且使用的代码写法已经过时，因此不支持 TLSv1.0 以上的版本。

## **快速上手**

以 KYO (1.0.9.7) 去广告版本为例。此版本直接双击运行主程序即可。

![免安装版本直接双击运行.jpg](https://i.loli.net/2019/11/19/CQtSvhyK54wuYmH.jpg)

![SSTap主界面.png](https://i.loli.net/2019/11/19/txF9bo21RzTi6Yy.png)

### **添加订阅**

先进行 <a href="https://docs.proxyguide.org/recommen/v2ray_node_recommendations/" target="_blank">订阅购买</a>，获取到订阅链接。订阅链接位于：仪表盘 > 一键订阅 , 然后复制订阅地址。

点击右下角的小齿轮按钮，这个按钮是设置按钮。

![SSTAP小齿轮.jpg](https://i.loli.net/2019/11/19/FB2HDIeMpPyTN3x.jpg)

在弹出的菜单中选择 **"SSR 订阅"** – **"SSR 订阅管理"**

在新的窗口中，将提前复制好的订阅链接粘贴到 **"URL"** 中，然后点击 **"添加"**。

![SSTap添加订阅.jpg](https://i.loli.net/2019/11/19/kR9N6y7tfa8xWFJ.jpg)

添加成功后如图所示：

![SSTap添加订阅2.jpg](https://i.loli.net/2019/11/19/ZBO65lW9Vxhj3Jt.jpg)

"频率"是指节点订阅链接自动更新的频率。视个人喜好设定。

关闭订阅管理窗口。稍等若干秒，等待同步节点信息。

订阅成功后如图所示：

![SSTap订阅成功.jpg](https://i.loli.net/2019/11/19/KgpZHP4C59AzRJx.jpg)

### **选择代理模式**

节点添加完毕后，在 **"代理"** 中选择所需的接入点，然后在 **"模式"** 中选择所需的模式，非游戏用户的话，一般我们选择 **"不代理中国 IP"**，此模式会自动分流（指国内服务不会被代理）。游戏用户请自行选择要加速的游戏。

![SSTap选择模式.jpg](https://i.loli.net/2019/11/19/4kFhRcdEwgpuX91.jpg)

### **启动 SSTap**

选择代理模式之后，点击 **"连接"** 即可通过 SSTap 连接到代理服务器，助力电脑出国留学。连接成功后 SSTap 会自动最小化。

在连接之前可以先点击 **"代理"** 这一栏最右侧的闪电标志来进行延迟测试，以检测节点是否可用。

![SSTap测试延迟.jpg](https://i.loli.net/2019/11/19/ZRo8MvUI5KtpxS9.jpg)

## **更多**

### **怎样确认自己是否连接成功？怎样判断是否分流成功？**

可以访问此网站： [https://ip.skk.moe/](https://ip.skk.moe/)

得到如图所示的结果：

![检查IP.jpg](https://i.loli.net/2019/11/19/LUeyRSZngOT9adx.jpg)

正常情况下，从国内查IP应显示你当前的IP地址。从国外查询应当显示你所连接的节点的出口IP地址。

千万不要再用百度查询IP了，原因就不展开了。

### **代理生效了，但就是进不去游戏？**

可能性大概有三种：

*   节点IP不符合游戏的要求：此时更换节点尝试即可。
*   未开启 UDP 转发：请点击 **"设置"** ，将 **"不转发UDP"** 取消勾选。并取消勾选 **"代理DNS服务器"**。然后手动选择一个国内的 **"预选DNS"**。
*   软件 BUG ：如果是这种情况，建议直接更换客户端，尝试使用 **Netch**： [https://merlinblog.xyz/wiki/netch.html](https://merlinblog.xyz/wiki/netch.html)

### **代理模式种没有我想玩的游戏？**

请参考 Github 项目： [https://github.com/FQrabbit/SSTap-Rule](https://github.com/FQrabbit/SSTap-Rule)

### **Win10 开启代理后 CPU 占用很高**

这是由 Windows 10 的一个网络检测服务所致，SSTap 虚拟网卡创建的连接被误认为是受限网络，从而触发了检测。无需理会，数分钟以后会恢复正常。
