该小部件可能会显示如下授权错误：

<div class="screenshot white-bg">
    <div class="title">缺少域名配置</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="缺少域名配置" />
</div>

此错误表示页面的域名不在您的 FastComments 账户允许的域名列表中。

请在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)上添加您的 Wagtail 网站所使用的域名。如果项目在 `Settings` → `Sites` 下有多个站点，或者有单独的预发布（staging）域名，请添加每个需要加载评论的域名。

该小部件在 `localhost` 上无需添加域名即可正常工作。