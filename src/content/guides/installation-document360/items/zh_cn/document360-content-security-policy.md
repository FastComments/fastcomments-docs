Document360 有一个可选的内容安全策略（CSP）设置，用于限制知识库站点可以加载哪些外部资源。如果已启用该设置，请将 FastComments 域名添加到策略中。如果未启用，则无需进行任何更改。

1. 在知识库门户中，前往 `Settings` > `Knowledge base site` > `Security`。
2. 将 `https://cdn.fastcomments.com` 添加到 `Script source` 字段。
3. 将 `https://fastcomments.com` 添加到 `Frame source` 字段。
4. 点击 `Save`。

在同一字段中，多个域名之间请用逗号分隔。

对于位于欧盟地区的 FastComments 账户，请改用 `https://cdn-eu.fastcomments.com` 和 `https://eu.fastcomments.com`。

如果小部件未显示，请在文章页面打开浏览器开发者控制台，并检查是否有提及 `Content-Security-Policy` 的消息。