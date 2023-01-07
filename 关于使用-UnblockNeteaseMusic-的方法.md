HyPlayer 不内置 UnblockNeteaseMusic ，但是你可以通过手动运行并让 HyPlayer 的代理达到目的。

1. 请前往 https://github.com/UnblockNeteaseMusic/server 下载程序并运行, 你会看到

![看到此提示表示成功运行](https://user-images.githubusercontent.com/59819050/211143997-cc5761f8-3013-4577-905f-66b538d38d44.png)

2. (以 Windows 11 为例) 进入 `系统设置` - `网络和 Internet` - `代理`
3. 编辑 `使用设置脚本`, 将其启用并在地址填入 `http://127.0.0.1:8080/proxy.pac` (请将 `8080` 换成你所指定的端口)
4. 打开 Powershell / CMD, 运行以下代码来解除网络环回 (Loopback)

```powershell
CheckNetIsolation LoopbackExempt -a -n="48848aaaaaaccd.hyplayer_fkcggvf9kbkw0"
```

5.0 接下来你有两种模式可选择: HTTP模式和HTTPS模式 (推荐HTTPS模式)

5.HTTPS模式.1. 请跟随此[教程](https://github.com/UnblockNeteaseMusic/server/discussions/426) 安装UnblockNeteaseMusic根证书

5.HTTPS模式.2. 打开 HyPlayer, 在 `设置` - `实验室` - `代理服务器` 中填入你的代理服务器及端口 (例如 `http://127.0.0.1:8080`)

5.HTTP模式.1. 打开 HyPlayer, 在 `设置` - `实验室` - `代理服务器` 中填入你的代理服务器及端口 (例如 `http://127.0.0.1:8080`)

5.HTTP模式.2. 将 `设置` - `实验室` - `代理服务器` 下方的 `降级HTTPS为HTTP` 启用

6. 重启 HyPlayer
7. 在 UnblockNeteaseMusic 的控制台将会输出请求同时您的歌曲也将解除灰色


下方是部分配置截图, 可能由于设备差异有所不同

![0LX}C@L3H](https://user-images.githubusercontent.com/30862240/166619973-5807b160-1abb-4d69-92af-7644bea995e1.png)


![MB06_(7BTI`GH@V7QAB$KOO](https://user-images.githubusercontent.com/30862240/166619931-93af2a45-0399-4002-9b54-9f37576a351d.png)

![YZUJ7S}$L07(BCGD EVF4P6](https://user-images.githubusercontent.com/30862240/166620016-1606441b-767f-49f7-8cfb-49c9a43afad1.png)


## 关于 Clash 代理

如果使用Clash系统代理，为避免代理冲突，步骤2、3可以替换为：
- 打开Clash设置->系统代理->PAC内容，将内容修改为 ：
```
function FindProxyForURL(url, host) {
  if (host == 'music.163.com' || host == 'interface.music.163.com' || host == 'interface3.music.163.com' || host == 'apm.music.163.com' || host == 'apm3.music.163.com' || host == 'musicupload.netease.com') {
		return 'PROXY 127.0.0.1:8080'
	}
  return "PROXY 127.0.0.1:%mixed-port%; SOCKS5 127.0.0.1:%mixed-port%; DIRECT;"
}
```
其中`127.0.0.1:8080`为UnblockNeteaseMusic服务地址，修改后保存，Clash托盘右键勾选系统代理即可