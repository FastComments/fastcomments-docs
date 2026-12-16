Neocities 会在每个页面发送 `Content-Security-Policy` 响应头。该响应头限制了页面可以加载和访问哪些外部资源。

在 2026 年 10 月 31 日之前，免费账户的策略会阻止脚本向其他网站请求数据，并阻止表单向其他网站提交。依赖这两种行为的评论组件在免费账户上无法正常工作。

自该日期起，免费账户使用更宽松的策略：

[inline-code-attrs-start title = '免费账户的 Neocities Content-Security-Policy'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastComments 代码会从 `cdn.fastcomments.com` 加载一个脚本，并在由 `fastcomments.com` 提供的 iframe 中渲染评论区。该策略允许这两者。无需 Supporter 套餐，也无需对网站进行任何更改。

如果评论区没有显示，请在该页面打开浏览器开发者控制台，并检查是否有提及 `Content-Security-Policy` 的消息。