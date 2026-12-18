将 FastComments 添加到 Framer 的最简单方法是使用 FastComments 代码组件。它无需编写任何代码，并且会自动调整大小以适应评论线程，因此无需管理固定高度。

1. 打开 [Framer Marketplace 上的 FastComments](https://www.framer.com/marketplace/components/fastcomments/) 并将其添加到您的项目中。
2. 将组件拖放到页面上。要让每篇博客文章或其他 CMS 项目拥有自己的评论线程，请将其拖放到 CMS 集合页面模板上。
3. 选中该组件后，在右侧的属性面板中设置 **Tenant ID**。您可以在 [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret) 找到您的 Tenant ID。
4. [将您网站的域名添加到您的 FastComments 账户](https://fastcomments.com/auth/my-account/configure-domains)，如果您使用 `framer.website` 或 `framer.app` 域名，也请一并添加，然后发布您的网站。

<div class="screenshot white-bg">
    <div class="title">FastComments 组件属性</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastComments 组件属性" />
</div>

Framer 画布会显示该组件的占位符。实际的评论小部件会在预览模式和您已发布的网站上运行。

如果您更愿意手动将组件源码粘贴到新的代码文件中，可以在 [GitHub](https://github.com/FastComments/fastcomments-framer) 上找到它。