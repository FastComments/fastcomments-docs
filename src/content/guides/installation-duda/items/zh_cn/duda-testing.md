Duda 的自定义代码指南建议在添加自定义代码之前先备份网站，并先在单独的测试页面上测试代码。

Duda 的预览通过 HTTPS 运行。FastComments 代码通过 HTTPS 加载其脚本，因此与预览和编辑器兼容。

要在编辑器的 iframe 之外预览页面，请将编辑器链接更改为以下形式，其中 `xxxxx` 是您编辑器链接中的站点标识符：

[inline-code-attrs-start title = 'Duda 预览 URL'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

评论线程由页面 URL 标识。从预览 URL 创建的线程与已发布页面上的线程是分开的，因此请在已发布的网站上查看最终结果。

Duda 支持团队不负责排查自定义代码问题。如遇评论小部件的问题，请联系 FastComments 支持。