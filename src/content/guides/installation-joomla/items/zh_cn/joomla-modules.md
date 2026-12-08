该软件包安装了四种模块类型。在您手动操作之前，Joomla 不会将它们放置到任何页面上。

| 模块 | 描述 |
|---|---|
| **FastComments - Widget** | 在任何页面上显示评论、实时聊天、协作聊天或图片聊天。 |
| **FastComments - Recent Comments** | 整个站点的最新评论。 |
| **FastComments - Recent Discussions** | 最新讨论活动所在的页面。 |
| **FastComments - Top Pages** | 评论最多的页面。 |

## 添加模块

1. 前往 `Content > Site Modules` 并点击 `New`。
2. 选择一个 `FastComments - ...` 模块。
3. 选择模板位置，例如侧边栏。
4. 使用 **Menu Assignment** 和 **Access** 来选择它显示在哪些页面上以及谁可以看到它。
5. 保存。

这些模块使用插件的 Tenant ID、区域和 SSO 设置。Recent Comments、Recent Discussions 和 Top Pages 可以设置自己的 Tenant ID，并且 Recent Comments 和 Recent Discussions 可以设置显示的条目数量（1 到 50）。Advanced 选项卡包含核心模块的 Layout、Module Class 和 Caching 选项。

<div class="screenshot white-bg">
    <div class="title">侧边栏中的最近评论</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="侧边栏中的最近评论" />
</div>

## Widget 模块

<div class="screenshot white-bg">
    <div class="title">设置为全站实时聊天的 Widget 模块</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="设置为全站实时聊天的 Widget 模块" />
</div>

| 设置 | 描述 |
|---|---|
| **Widget** | 评论、实时聊天、协作聊天、协作聊天 + 评论，或图片聊天。 |
| **Thread Identifier** | 留空时，每个页面都有自己的线程：文章页面使用文章的线程，其他页面使用其 URL。设置一个值会使模块显示的每个页面共享该线程，例如使用 `site-chat` 实现全站实时聊天。 |
| **Content Selector** | 对于协作聊天和图片聊天，用于指定要附加到的元素的 CSS 选择器。 |

Widget 模块将 FastComments 放置在插件未覆盖的页面上，例如联系页面、分类页面和第三方组件。在文章页面上，它可以为文章的线程添加一个不同的 widget，例如在插件的评论旁边显示实时聊天。它不会重复页面上已经为同一线程显示的 widget，因此在插件已显示评论的文章上，Comments 模块不会渲染任何内容。