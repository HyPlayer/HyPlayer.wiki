## 使用 `UnblockNeteaseMusic` (解灰)

HyPlayer 不内置 `UnblockNeteaseMusic` ，但是你可以通过手动运行 `UnblockNeteaseMusic` 并让 HyPlayer 的代理达到目的。

请前往 [https://github.com/UnblockNeteaseMusic/server](https://github.com/UnblockNeteaseMusic/server) 下载 UnblockNeteaseMusic 客户端

>  你可以在 [Releases](https://github.com/UnblockNeteaseMusic/server/releases) 中下载对应版本, 也可以在安装好 Node.js 环境后运行 `npx -p @unblockneteasemusic/server unblockneteasemusic`

运行成功后, 你会看到这样的输出

![image-20240211134759092](https://s2.loli.net/2024/02/11/ai83J2w6AznSVhY.png)



之后我们需要开启系统级代理

以 Windows 11 为例, 进入 `系统设置` - `网络和 Internet` - `代理`

编辑 `使用设置脚本`, 将其启用并在地址填入 `http://127.0.0.1:8080/proxy.pac` (请将 `8080` 换成 UnblockNeteaseMusic 的提示的 HTTP 的端口)



打开 Powershell / CMD, 运行以下代码来解除网络环回 (Loopback)

```powershell
CheckNetIsolation.exe LoopbackExempt -a -n="48848aaaaaaccd.HyPlayer_jdagbttk64fq4"
```
打开 HyPlayer, 在 `设置` - `实验室` 中勾选

* 启用系统代理
* 请求时降级 HTTPS 为 HTTP
* 获取歌曲时降级 HTTPS 为 HTTP

勾选后您需要重启 HyPlayer

之后再次查看你所需要的歌曲, 播放时在 `UnblockNeteaseMusic` 的控制台将会输出请求同时您的歌曲也将解除灰色



由于限制, 您的所有网络流量都会由 `UnblockNeteaseMusic` 转发, 不过别担心, `UnblockNeteaseMusic` 是开源项目, 同时也只会转发网易云音乐相关的服务, 不会检测或处理其他流量信息. 

当您在不正确关闭 `UnblockNeteaseMusic`和相关解灰配置时会出现网络无法连接的情况, 建议您在不需要使用解灰或者关闭 HyPlayer 后, 请按照以下顺序关闭.

打开 HyPlayer, 在 `设置` - `实验室` 中取消勾选

* 启用系统代理
* 请求时降级 HTTPS 为 HTTP
* 获取歌曲时降级 HTTPS 为 HTTP

之后关闭 HyPlayer

进入 `系统设置` - `网络和 Internet` - `代理`, 编辑 `使用设置脚本`, 将其禁用

关闭 `UnblockNeteaseMusic`



注意, 此代理和梯子的代理冲突, 如果需要和梯子共存, 请参考下文:

### 修改 Clash 配置

> By: [@fordes123](https://github.com/fordes123)

你不应当开启系统级代理, 将在 `系统设置` - `网络和 Internet` - `代理` 中的更改撤销

打开 `Clash设置` -> `系统代理` -> `PAC内容` ，将内容修改为:

```javascript
function FindProxyForURL(url, host) {
  if (host == 'music.163.com' || host == 'interface.music.163.com' || host == 'interface3.music.163.com' || host == 'apm.music.163.com' || host == 'apm3.music.163.com' || host == 'musicupload.netease.com') {
		return 'PROXY 127.0.0.1:8080' // 此处的 8080 换成 UnblockNeteaseMusic 返回的 HTTP 端口
	}
  return "PROXY 127.0.0.1:%mixed-port%; SOCKS5 127.0.0.1:%mixed-port%; DIRECT;"
}
```

### 利用 Proxifier 转发

> By:  [@havfu](https://github.com/havfu)

> 请注意, Proxifier 是一个收费软件, 我们不鼓励在互联网上寻求破解方法

Proxifier 是一个高级的代理转发工具, 他可以使特定流量走特定代理, 以此可以实现解灰和其余代理共存

你不应当开启系统级代理, 将在 `系统设置` - `网络和 Internet` - `代理` 中的更改撤销

我们先创建一个代理, 打开 `Proxifier` -> `Profile` -> `Proxy Servers`

点击 `Add`

* `Address` 填入 `127.0.0.1`
* `Port` 填入 UnblockNeteaseMusic 返回的 HTTP 端口 (8080)
* `Protocol` 选择 `HTTPS`

点击 `OK` 保存, 再点击 `OK` 完成添加

> 如果中途弹窗询问是否 `Set Default`, 我们选择 `否`

关闭对话框后, 我们在 `Proxifier` 主窗口上选择 `Profile` -> `Proxification Rules`

点击 `Add`

* 勾选 `Enable`
* `Name` 自定义 (`UnblockNeteaseMusic`)
* `Applications` 输入 `hyplayer.exe`
* `Target Hosts` 改为

```
music.163.com;interface.music.163.com;interface3.music.163.com;apm.music.163.com;apm3.music.163.com;musicupload.netease.com
```

* `Action` 改为 `Proxy HTTPS 127.0.0.1`

大概效果如图

![image-20240211142646435](https://s2.loli.net/2024/02/11/BJb53u8oVxlFHjw.png)

点击 `OK`, 再点击 `OK` 关闭对话框

之后重启 HyPlayer, 如果你发现 Proxifier 弹窗说发现 `Infinite Loop`

![image-20240211141631867](C:/Users/yushi/AppData/Roaming/Typora/typora-user-images/image-20240211141631867.png)

我们点击 `OK`, 使 `UnblockNeteaseMusic` 不走代理, 之后再次重启 HyPlayer, 即可使用解灰

这样, 只有网易云音乐的流量会走解灰, 其余流量将会走系统原本的流量发送方式


