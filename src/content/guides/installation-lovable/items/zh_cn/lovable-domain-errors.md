该小部件可能会显示如下授权错误：

<div class="screenshot white-bg">
    <div class="title">缺少域名配置</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="缺少域名配置" />
</div>

此错误表示页面的域名不在您的 FastComments 账户允许的域名列表中。

在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)上添加每个应加载评论的域名：

- 已发布地址，其形式为 `your-app.lovable.app`。Business 和 Enterprise 套餐的工作区可以使用形式为 `app-name.workspace-subdomain.lovable.app` 的地址。
- 您的自定义域名（如果应用有）。Lovable 在付费套餐上提供自定义域名。当自定义域名被设置为主域名时，`lovable.app` 地址和应用的其他域名会重定向到它。
- 预览（如果小部件也应在那里加载）。预览有自己的地址。在新标签页中打开预览，并从浏览器地址栏复制主机名。

添加完整的主机名，包括 `lovable.app` 之前的部分。不要单独添加 `lovable.app`，因为其他 Lovable 用户的应用也发布在同一域名上。

如果您在 Lovable 项目设置中更改 URL 子域名，已发布的应用会移动到新的 `lovable.app` 地址。请将新地址添加到您的 FastComments 账户。