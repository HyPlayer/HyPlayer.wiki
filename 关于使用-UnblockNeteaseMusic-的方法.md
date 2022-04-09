HyPlayer 不内置 UnblockNeteaseMusic ，但是你可以通过手动运行并让 HyPlayer 的代理达到目的。

1. 请前往 https://github.com/nondanee/UnblockNeteaseMusic 下载程序并运行, 你会看到
![看到此提示表示成功运行](https://user-images.githubusercontent.com/30862240/158030619-832604da-72f5-449a-b749-03c7e4246053.png)
2. (以 Windows 11 为例) 进入 `系统设置` - `网络和 Internet` - `代理`
3. 编辑 `使用设置脚本`, 将其启用并在地址填入 `http://127.0.0.1:8080/proxy.pac` (请将 `8080` 换成你所指定的端口)
4. 打开 Powershell / CMD, 运行以下代码来解除网络环回 (Loopback)
```powershell
CheckNetIsolation LoopbackExempt -a -n="48848aaaaaaccd.hyplayer_fkcggvf9kbkw0"
```
5. 打开 HyPlayer, 在 `设置` - `实验室` 中填入任意字符
6. 重启 HyPlayer
7. 在 UnblockNeteaseMusic 的控制台将会输出请求同时您的歌曲也将解除灰色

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