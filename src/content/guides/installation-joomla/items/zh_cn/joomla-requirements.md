- Joomla 4.4 或更高版本，包括 Joomla 5 和 6
- 在 Joomla 4.4 上需要 PHP 7.4 或更高版本，在 Joomla 5 和 6 上需要 PHP 8.1 或更高版本，与 Joomla 本身的要求一致
- 一个 [FastComments](https://fastcomments.com) 账户。安全 SSO、页面同步和作者邮箱功能还需要您的 API Secret。

对于 Joomla 3.9 和 3.10，请改用 [Joomla 3 软件包](#joomla-3-and-k2)。

该扩展仅依赖 Joomla 核心。脚本通过 Joomla 的 Web Asset Manager 加载，没有内联脚本，因此该组件可以在严格的 Content Security Policy 下正常工作。

`<noscript>` 回退机制会向未启用 JavaScript 的访问者和爬虫显示服务器渲染的评论。