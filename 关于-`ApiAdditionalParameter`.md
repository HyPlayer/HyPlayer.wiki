为了应对已经出现以及后续可能出现的风控情况, 现在允许用户手动调整 API 中的部分请求信息参数.

你可以在未登录(或已登录)的情况下设置. 你可以在 `设置` - `关于`, 点击任意开发者头像 15 次进入调试页面, 在下方你可以看到可以让你填写的地方.

填写完成后, 点击 `Save` 按钮后重启即可使用你的覆盖内容进行所有请求

## 中心思想

现在允许对以下点位进行修改:

* 请求 Header => `Headers`
* 请求 Cookie => `Cookies`
* eapi 的请求头 => `EApiHeaders`

注意, 你所设置的内容将会以覆盖的形式覆盖原有字段, 如果你的字段的值为 null, 将会移除该字段. (前期版本空字符串也会被移除)

## 如何获取到如下值?

你可以在官方客户端成功登录后进行抓包

方法一 (推荐):

我们利用 [mitmproxy](https://mitmproxy.org/) 对官方客户端进行代理

可以使用提供的脚本: https://github.com/HyPlayer/HyPlayer/blob/develop/DevelopDoc/api-additional-capture.py

通过运行

```
mitmproxy -s api-additional-capture.py
```

开启代理监听 (默认为 127.0.0.1:8080), 之后在官方客户端中填入代理信息, 重启后即可看到 `capture.json`

如果出现 requestId 解析问题，在 json 中删去那一项即可。

方法二:

手动抓包, 将部分无关字段给替换掉. 将其转换为 JSON 格式. 最后的效果可能为:

![image](https://github.com/user-attachments/assets/46ad133b-ff2e-4a54-949d-0624607cf715)


