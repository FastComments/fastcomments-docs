小组件可能会显示如下所示的授权错误：

<div class="screenshot white-bg">
    <div class="title">缺少域名配置</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="缺少域名配置" />
</div>

此错误表示页面的域名不在您的 FastComments 账户允许的域名列表中。

请在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)上添加该域名。在 Pantheon 上，如果站点在 Dev、Test、Live 和 Multidev 环境中被访问，这还包括 `Environments and Domains` 中描述的 `pantheonsite.io` 平台域名。